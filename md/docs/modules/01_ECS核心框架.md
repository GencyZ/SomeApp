# ECS 核心框架

## 模块位置

```
Assets/Scripts/Core/
├── Entity/           - Entity 基类、接口、System 注册
├── Fiber/            - 协程/帧调度系统
├── World/            - World 容器、Singleton 管理、EventSystem
├── Network/          - 网络底层（KCP/TCP）
├── Object/           - 对象池
└── Serialize/        - 序列化工具
```

---

## 功能概述

项目基于自研 ECS 框架（参考 ET 框架），所有游戏逻辑以 Entity-Component-System 方式组织。全游戏约 1191 个 `*System.cs` 文件运行在该框架之上。ECS 框架承担以下职责：

- **Entity 生命周期管理**：创建、初始化、销毁、对象池回收
- **Component 挂载**：在 Entity 上动态增删组件
- **System 路由**：将 Entity 状态变化路由到对应 System 的处理函数
- **帧更新调度**：Update / LateUpdate 队列化执行
- **事件发布/订阅**：解耦系统间通信
- **异步任务**：ETTask 替代 Unity 协程

---

## 一、Entity — 实体基类

**文件**：`Core/Entity/Entity.cs`  
**类型**：`abstract partial class Entity : DisposeObject, IPool`

### 核心字段

| 字段 | 类型 | 说明 |
|------|------|------|
| `InstanceId` | long | 运行时唯一实例 ID（销毁后置 0） |
| `Id` | long | Entity ID（子节点寻址用） |
| `IScene` | IScene | 所属 Scene/Domain 引用，不可为 null |
| `Parent` | Entity | 父节点引用 |
| `Children` | SortedDictionary<long, Entity> | 子 Entity 集合（懒初始化，对象池管理） |
| `Components` | SortedDictionary<long, Entity> | 已挂载的 Component 集合 |
| `status` | EntityStatus | 5 位标志位（IsFromPool/IsRegister/IsComponent/IsCreated/IsNew） |

### EntityStatus 枚举

```csharp
[Flags]
enum EntityStatus
{
    None        = 0,
    IsFromPool  = 1,       // 来自对象池，销毁时回收
    IsRegister  = 1 << 1,  // 已注册到 EntitySystem（会参与帧更新）
    IsComponent = 1 << 2,  // 作为 Component 挂载（非独立子节点）
    IsCreated   = 1 << 3,  // 已完成创建（用于区分反序列化场景）
    IsNew       = 1 << 4,  // 本次运行新建（非反序列化恢复）
}
```

### Component 管理方法

```csharp
// 创建并挂载 Component（最多支持 3 个初始化参数）
K AddComponent<K>() where K : Entity, IAwake
K AddComponent<K, P1>(P1 p1)
K AddComponent<K, P1, P2>(P1, P2)
K AddComponent<K, P1, P2, P3>(P1, P2, P3)
K AddComponentWithId<K>(long id)          // 指定 ID
Entity AddComponent(Type type, bool isFromPool = false)   // 反射版本
object AddComponentByString(string className)              // 字符串反射

// 获取 Component
K GetComponent<K>() where K : Entity
Entity GetComponent(Type type)

// 移除 Component
void RemoveComponent<K>()
void RemoveComponent(Type type)
```

### 子 Entity 管理方法

```csharp
T AddChild<T>() where T : Entity, IAwake
T AddChild<T, A>(A a)
T AddChild<T, A, B>(A, B)
T AddChild<T, A, B, C>(A, B, C)
T AddChildWithId<T>(long id)

K GetChild<K>(long id) where K : Entity
void RemoveChild(long id)
```

### Dispose 流程

```
entity.Dispose()
  → IsRegister = false（从帧更新队列中注销）
  → InstanceId = 0
  → 递归 Dispose 所有 Children
  → 递归 Dispose 所有 Components
  → 触发 IDestroySystem.Run()（若实现了 IDestroy）
  → 从 Parent 移除自身
  → 若 IsFromPool == true → 归还对象池
```

### IScene 设置时的初始化链

当一个 Entity 首次获得 `IScene` 引用时（通常是被加入 Scene 树时）：

```
IScene 赋值
  → 生成新 InstanceId（IdGenerater 分配）
  → IsRegister = true → RegisterSystem()（加入帧更新队列）
  → 若有 childrenDB/componentsDB（反序列化）→ 重建父子关系
  → 递归为所有 Children/Components 设置 IScene
  → 若 !IsCreated → EntitySystemSingleton.Instance.Deserialize(this)
```

---

## 二、System 接口 — 生命周期契约

### 标记接口（Entity 实现，无方法）

| 接口 | 说明 |
|------|------|
| `IAwake` | 支持无参初始化 |
| `IAwake<A>` / `<A,B>` / `<A,B,C>` / `<A,B,C,D>` | 带参数初始化 |
| `IUpdate` | 支持每帧更新 |
| `ILateUpdate` | 支持每帧后期更新 |
| `IDestroy` | 支持销毁时回调 |
| `ISerialize` / `IDeserialize` | 序列化/反序列化钩子 |
| `IGetComponentSys` | 懒加载 Component 时触发 |

### System 接口（处理逻辑，与 Entity 解耦）

```csharp
interface ISystemType
{
    Type Type();              // 目标 Component 类型
    Type SystemType();        // System 本身类型
    int GetInstanceQueueIndex(); // 帧更新队列索引（None/Update/LateUpdate）
}

interface IAwakeSystem  { void Run(Entity o); }
interface IUpdateSystem { void Run(Entity o); }
interface IDestroySystem { void Run(Entity o); }
// 以及 ILateUpdate, ISerialize, IDeserialize, IGetComponentSys 同构
```

### 抽象基类（用户继承）

```csharp
// 无参初始化 System
abstract class AwakeSystem<T> : IAwakeSystem where T : Entity
// 带参数
abstract class AwakeSystem<T, A>
abstract class AwakeSystem<T, A, B>
// 帧更新
abstract class UpdateSystem<T>     // 返回 InstanceQueueIndex.Update
abstract class LateUpdateSystem<T> // 返回 InstanceQueueIndex.LateUpdate
abstract class DestroySystem<T>
abstract class SerializeSystem<T>
abstract class DeserializeSystem<T>
```

---

## 三、EntitySystemSingleton — System 注册与路由

**文件**：`Core/Entity/EntitySystemSingleton.cs`  
**类型**：`EntitySystemSingleton : Singleton<EntitySystemSingleton>, ISingletonAwake`

### 初始化（Awake）

```
1. 创建 TypeSystems(InstanceQueueIndex.Max)
2. 扫描所有带 [EntitySystem] 属性的类型（via CodeTypes.Instance）
3. 对每个 System：
   - 获取目标 Component 类型（ISystemType.Type()）
   - 注册到 TypeSystems.Map[componentType][systemType]
   - 若 GetInstanceQueueIndex() != None，标记到 QueueFlag[]
```

### 核心方法

```csharp
// 所有方法都通过 TypeSystems 查找对应 System 列表并遍历执行
void Awake(Entity component)
void Awake<P1>(Entity component, P1 p1)
void Awake<P1, P2>(Entity component, P1 p1, P2 p2)
void Awake<P1, P2, P3>(Entity component, P1 p1, P2 p2, P3 p3)
void Destroy(Entity component)
void Serialize(Entity component)     // 检查 ISerialize 接口
void Deserialize(Entity component)   // 检查 IDeserialize 接口
void GetComponentSys(Entity entity, Type type)
```

### 执行模式

```csharp
List<SystemObject> systems = TypeSystems.GetSystems(entity.Type, systemType);
foreach (SystemObject system in systems)
{
    try { ((ISystem)system).Run(entity, ...params...); }
    catch (Exception e) { Log.Error(e); }  // 异常隔离，不中断其他 System
}
```

---

## 四、EntitySystem — 帧更新队列

**文件**：`Core/Fiber/EntitySystem.cs`

### 队列索引

```csharp
enum InstanceQueueIndex
{
    None       = 0,  // 不参与帧更新
    Update     = 1,  // 每帧调用
    LateUpdate = 2,  // 每帧后期调用
    Max        = 3,  // 队列数组大小
}
```

### 注册流程（RegisterSystem）

```
component 首次进入 IScene 树时：
  → TypeSystems.GetSystems(type) 检查每个队列索引
  → 若 QueueFlag[i] == true → 加入 queues[i]
  → 下帧起参与 Update / LateUpdate 调用
```

### Update 调用

```csharp
void Update()
{
    Queue<EntityRef<Entity>> queue = queues[InstanceQueueIndex.Update];
    int count = queue.Count;  // 固定本次调用数量（防止无限循环）
    while (count-- > 0)
    {
        EntityRef<Entity> entityRef = queue.Dequeue();
        Entity entity = entityRef.Entity;
        if (entity == null || entity.IsDisposed) continue;
        if (!entity.IsImplementing<IUpdate>()) continue;
        
        queue.Enqueue(entityRef);  // 重新入队，下帧继续
        EntitySystemSingleton.Instance.Update(entity);
    }
}
```

---

## 五、Fiber — 异步任务与帧调度单元

**文件**：`Core/Fiber/Fiber.cs`  
**类型**：`class Fiber : IDisposable`

### 关键属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `Instance` | static Fiber | 线程局部的当前 Fiber |
| `Id` | int | Fiber 标识符 |
| `Zone` | int | 区域/进程组 |
| `Root` | Scene | 该 Fiber 的根 Scene |
| `EntitySystem` | EntitySystem | 帧更新队列协调器 |
| `Mailboxes` | Mailboxes | Actor 消息路由 |
| `ThreadSynchronizationContext` | ThreadSynchronizationContext | async 延续调度器 |

### 构造

```csharp
Fiber(int id, int zone, SceneType sceneType, string name)
{
    EntitySystem = new EntitySystem();
    Mailboxes = new Mailboxes();
    ThreadSynchronizationContext = new ThreadSynchronizationContext();
    Root = new Scene(this, id, 1, sceneType, name);
}
```

### 每帧调用

```csharp
void Update()
{
    ThreadSynchronizationContext.Update();  // 执行所有 async 延续
    EntitySystem.Update();                  // 帧更新队列
}

void LateUpdate()
{
    EntitySystem.LateUpdate();              // 后期更新队列
    FrameFinishUpdate();                    // 完成帧末等待的 ETTask
}

async ETTask WaitFrameFinish()             // 等待当前帧结束
void FrameFinishUpdate()                   // 推进所有 WaitFrameFinish 等待者
```

---

## 六、EventSystem — 发布/订阅 + Invoke

**文件**：`Core/World/Module/EventSystem/EventSystem.cs`

### 内部结构

```csharp
// 事件订阅表
Dictionary<Type, List<EventInfo>> allEvents;
// EventInfo = { IEvent handler, SceneType sceneType }

// Invoke 函数替换表
Dictionary<Type, Dictionary<long, object>> allInvokers;
```

### 初始化（Awake）

```
1. 扫描带 [Event] 属性的类型 → 注册到 allEvents（按事件消息类型）
2. 扫描带 [Invoke] 属性的类型 → 注册到 allInvokers（按调用类型 ID）
```

### 发布事件（Publish）

```csharp
// 异步发布（并行等待所有处理器完成）
async ETTask PublishAsync<S, T>(S scene, T a) where T : struct
{
    List<EventInfo> handlers = allEvents[typeof(T)];
    // 过滤：sceneType.HasSameFlag(scene.SceneType)
    await ETTaskHelper.WaitAll(tasks);
}

// 同步发布（不等待）
void Publish<S, T>(S scene, T a)
{
    // 同 PublishAsync，但 .Coroutine()（fire-and-forget）
}
```

### Invoke（函数替换，必须有实现）

```csharp
void Invoke<A>(long type, A args)      // 同步调用（无实现则抛异常）
T Invoke<A, T>(long type, A args)      // 同步调用并返回结果
```

**Event vs Invoke 的区别**：
- Event：解耦广播，可以没有订阅者
- Invoke：函数替换，必须有实现，缺失抛异常

---

## 七、Attribute 体系 — 自动注册

| Attribute | 作用范围 | 说明 |
|-----------|---------|------|
| `[EntitySystem]` | 类或方法 | 标记 System 实现，自动注册到 EntitySystemSingleton |
| `[EntitySystemOf(typeof(T))]` | 类 | 声明静态 System 类对应的 Component 类型 |
| `[FriendOf(typeof(T))]` | 类 | 允许访问目标类型的 private 字段（代码组织，非破坏封装） |
| `[Event(SceneType)]` | 类 | 标记事件处理器，指定生效的 SceneType |
| `[Invoke(long)]` | 类 | 标记 Invoke 处理器，绑定调用类型 ID |
| `[MessageHandler(SceneType)]` | 类 | 标记网络消息处理器 |
| `[ConfigAttribute]` | 类 | 标记 Luban 配置类，自动加载 |

### 示例 — 标准 System 写法

```csharp
[FriendOf(typeof(MyComponent))]
[EntitySystemOf(typeof(MyComponent))]
public static partial class MyComponentSystem
{
    [EntitySystem]
    private static void Awake(this MyComponent self)
    {
        // 初始化逻辑
    }

    [EntitySystem]
    private static void Update(this MyComponent self)
    {
        // 每帧逻辑
    }

    [EntitySystem]
    private static void OnDestroy(this MyComponent self)
    {
        // 清理逻辑
    }

    // [Invoke(TimerInvokeType.XxxTimer)]
    // public class XxxTimerHandler : ATimer<MyComponent>
    // {
    //     protected override void Run(MyComponent self) { ... }
    // }
}
```

---

## 八、World & Singleton — 全局容器

**文件**：`Core/World/World.cs`

### World 职责

- 管理所有 Singleton 的生命周期
- 保证 Singleton 按注册逆序销毁（通过 `ISingletonReverseDispose` 标记）

### 关键方法

```csharp
T AddSingleton<T>() where T : ASingleton, ISingletonAwake, new()
{
    T singleton = new();
    singleton.Awake();     // 调用 ISingletonAwake.Awake()
    AddSingleton(singleton);
    return singleton;
}

// 带参数重载支持 1-3 参数
T AddSingleton<T, A>(A a)
T AddSingleton<T, A, B>(A a, B b)

void Dispose()
{
    // 先逆序销毁 ISingletonReverseDispose 标记的 Singleton
    while (stack.Count > 0)
    {
        Type t = stack.Pop();
        singletons.Remove(t, out ASingleton s);
        s.Dispose();
    }
    // 再销毁其余 Singleton
    foreach (var kv in singletons) kv.Value.Dispose();
}
```

---

## 九、CodeTypes — 类型发现与注册

**文件**：`Core/World/Module/Code/CodeTypes.cs`

### 功能

运行时扫描所有程序集，建立 `Attribute类型 → 实现类型` 映射，供 `EntitySystemSingleton`、`EventSystem` 等查询。

### 初始化（多程序集并行扫描）

```csharp
// Unity 模式（async，并行扫描 4 个程序集）
public async Task LoadAssemblies()
{
    var tasks = assemblies.Select(a => Task.Run(() =>
    {
        foreach (Type type in a.GetTypes())
        {
            allTypes[type.FullName] = type;
            if (!type.IsAbstract)
            {
                foreach (BaseAttribute attr in type.GetCustomAttributes(typeof(BaseAttribute), true))
                    types.Add(attr.GetType(), type);  // Attribute类型 → 实现类型
            }
        }
    }));
    await Task.WhenAll(tasks);
}
```

### 查询方法

```csharp
HashSet<Type> GetTypes(Type attributeType)  // 获取所有带该 Attribute 的类型
Type GetType(string typeName)               // 按全名获取类型
```

---

## 十、完整启动流程

```
Unity MonoBehaviour.Start()
  ↓
CodeLoader.Instance.DownloadAsync()
  → 从 AssetBundle 下载 *.dll.bytes 资产

CodeLoader.Instance.Start()
  → Assembly.Load(modelAssBytes, pdbBytes)
  → Assembly.Load(modelViewAssBytes, pdbBytes)
  → Assembly.Load(hotfixAssBytes, pdbBytes)
  → Assembly.Load(hotfixViewAssBytes, pdbBytes)
  → World.Instance.AddSingleton<CodeTypes>(assemblies[])
  → await CodeTypes.Instance.LoadAssemblies()（并行扫描4个程序集）

ET.Entry.Start()（通过反射调用）
  → World.Instance.AddSingleton<ObjectPool>()
  → World.Instance.AddSingleton<OpcodeType>()      // 消息类型注册
  → World.Instance.AddSingleton<EventSystem>()      // 事件系统
  → World.Instance.AddSingleton<EntitySystemSingleton>()  // System 路由
  → World.Instance.AddSingleton<ConfigLoader>()
  → ConfigLoader.Instance.LoadAsync()               // 加载 Luban 配置
  → new Fiber(1, 0, SceneType.Main, "Main")         // 创建主 Fiber

游戏主循环
  → 每帧：mainFiber.Update()  → EntitySystem.Update()
  → 每帧：mainFiber.LateUpdate() → EntitySystem.LateUpdate() + FrameFinish
```

---

## 技术要点

| 设计 | 说明 |
|------|------|
| 属性驱动注册 | 所有 System/Event/Handler 通过 Attribute 自动发现，无需手动注册 |
| 异常隔离 | 每个 System 执行独立 try-catch，一个 System 崩溃不影响其他 |
| 线程安全 | CodeTypes 用 ConcurrentDictionary；对象池用 ConcurrentQueue + Interlocked |
| 热更新友好 | 4 个程序集独立加载，Hotfix/HotfixView 可运行时替换 |
| 帧稳定性 | Update 循环固定本次 count，新注册的 Entity 下帧才参与更新 |
