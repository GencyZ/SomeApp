# Buff 系统（Buff & Debuff System）

## 模块位置

| 文件 | 路径 |
|------|------|
| Buff 核心 System | `HotfixView/Client/Game/Game/Component/Skill/Buff/BuffComponentSystem.cs` |
| Buff 图标 UI | `HotfixView/.../BindPrefab/GameObject/BuffIconComponent/BuffIconComponentSystem.cs` |
| 护盾条 UI | `HotfixView/.../BindPrefab/GameObject/ShieldBarComponent/ShieldBarComponentSystem.cs` |
| 敌人血条 UI | `HotfixView/.../BindPrefab/GameObject/EnemyBarComponent/EnemyBarComponentSystem.cs` |
| Buff 配置 | `Model/Share/Gen/`（Luban 自动生成） |
| BuffOpportunity 枚举 | `Model/Share/Gen/BuffOpportunity.cs` |

---

## 功能概述

管理战斗中所有 Buff 和 Debuff 的施加、叠加、持续、消除及效果应用。Buff 以 ECS Entity 形式存在，挂载在目标角色 Entity 下，通过 BuffOpportunity 时机触发对应任务逻辑，数值变化通过 NumericComponent 管理并支持完整回滚。

---

## BuffComponent 数据结构

```csharp
public class BuffComponent : Entity
{
    public int    BuffId;              // Buff 配置 ID（对应 Luban TbBuffConfigs）
    public int    BuffLayer;           // 当前叠加层数（MaxLayer=0 表示不叠加）
    public int    RemainRound;         // 剩余生效回合数
    public long   SourceCharacterId;   // Buff 施加者的角色 ID（反伤/条件判断用）
    public List<int> Paras;            // 配置参数列表（伤害值/比率/目标数等）
    public int    OneRoundTouchTimes;  // 本回合已触发次数（防重复触发保护）
    
    // 通过 NumericComponent 记录属性修改（可精确回滚）
    // NumericComponent 挂载在同一 Entity 上
}
```

---

## Buff 生命周期

### 初始化（SetCfg）

```csharp
SetCfg(buffObj, sourceChar, buffId, paraList, remainRound)
  → 保存基础配置（BuffId, Paras, SourceCharacterId）
  → 设置 RemainRound（Buff 持续回合数）
  → 若配置 MaxLayer > 0：初始化 BuffLayer = 1
  → 异步加载 Buff 图标 Sprite + 特效 Prefab（YooAsset）
  → 调用 PlayBuffPfx() 播放入场特效（粒子/动画）
```

### 施加属性修改

```csharp
// Buff 激活时立即修改角色属性
ApplyAttribute(characterId, attributeId, value, layer)
  → 调用 NumericComponent.Set(attributeId, currentValue + value)
  → 记录到属性修改列表（用于后续回滚）
```

### 触发机制（TouchOffBuff）

```csharp
TouchOffBuff(BuffOpportunity opportunity, int triggerParam)
  → 检查当前时机是否与 Buff 配置的触发时机匹配
  → 条件过滤：
    1. 伤害来源类型过滤（技能/普攻/棋子消除）
    2. Match 项目数量判断（三消匹配数 >= N 时触发）
    3. OneRoundTouchTimes 限制（防同回合多次触发）
  → 通过 MissionComponentSystem.Execute(missionId) 执行任务
  → OneRoundTouchTimes++
```

### 层数管理

```csharp
// 增加层数（异步，因为需要等待特效加载）
async ETTask AddBuffLayer()
  → BuffLayer = Math.Min(BuffLayer + 1, MaxLayer)
  → 重新计算该层的属性修改值
  → 播放叠层特效

// 减少层数（同步）
RemoveBuffLayer(int layer)
  → 回滚对应层的属性修改：
    RecordedModifications.Where(m => m.Layer >= layer)
    → 逐一还原 NumericComponent 中的属性值
  → BuffLayer -= layer
```

### 到期与移除

```csharp
// 回合结束时 RemainRound--
// RemainRound == 0 时：

ExecuteEndMission()
  → 执行配置的 EndMissionId（结束时技能任务，如爆炸/最终伤害）
  → ClearAddAttribute()：还原所有属性修改（遍历记录列表逐一还原）
  → 播放消散特效

ExecuteRemoveMission()
  → 执行配置的 RemoveMissionId（强制移除时的技能任务）
  → 用于被驱散类技能触发的额外效果
```

### 属性修改回滚（ClearAddAttribute）

```csharp
ClearAddAttribute()
  → 遍历 RecordedAttributeModifications 列表
  → 每项：NumericComponent.Set(attributeId, originalValue)
  → 保证 Buff 移除后数值完全回退，无数值残留
  → 护盾特殊处理：Math.Max(0, currentShield)（护盾不能为负）
```

---

## BuffOpportunity — 31 种触发时机

定义于 `Model/Share/Gen/BuffOpportunity.cs`（Luban 自动生成）。

| 枚举值 | 数字 | 触发时机 |
|--------|------|---------|
| NONE | 0 | 无触发（占位） |
| ONSUCCESSADDBUFF | 1 | Buff 成功施加时 |
| ONSELFROUNDEND | 2 | 自身回合结束时 |
| ONBEFOREBEHARM | 3 | 受到伤害之前 |
| ONSTRIKBACK | 4 | 反击时 |
| ONDIE | 5 | 死亡时 |
| ONDAMAGED | 6 | 造成伤害后 |
| ONMPFULL | 7 | MP 充满时（技能就绪） |
| ONGETCURE | 8 | 接受治疗时 |
| ONBEHARMED | 9 | 受到伤害后 |
| ONDODGE | 10 | 闪避时 |
| ONUSESKILL | 11 | 使用技能后 |
| ONGETEEXTRAMP | 12 | 获得额外 MP 时 |
| ONBEADDBUFF | 13 | 被施加状态时 |
| ONBUFFSTATECHANGED | 14 | Buff 状态改变时 |
| ONSHOWDAMAGE | 15 | 伤害数字飘出时 |
| ONHEALTHLOW20 | 16 | 血量降到 20% 以下时 |
| ONHEALTHUP20 | 17 | 血量回到 20% 以上时 |
| ONSKILLDAMAGED | 18 | 技能伤害后 |
| ONFINALWAVE | 19 | 进入最终回合时 |
| ONROUNDSTART | 20 | 回合开始时 |
| ONGAMESTART | 21 | 战斗开始时 |
| ONFIVEROUNDEND | 22 | 每 5 回合结束时 |
| ONOPPOSITEGAINBUFF | 23 | 敌方获得正面 Buff 时 |
| ONBEFOREUSESKILL | 24 | 使用技能之前 |
| ONMATCHITEM | 25 | 三消每匹配 N 个时 |
| ONAFTERCURE | 26 | 治疗后 |
| ONADDHENCHAMN | 27 | 获得随从时 |
| ONCLEARHENCHAMN | 28 | 失去所有随从时 |
| ONHENCHAMNDEAD | 29 | 随从死亡时 |
| ONCRITICALDAMAGE | 30 | 造成暴击伤害后 |

---

## Buff 类型判断

```csharp
// 增益 Buff（正面效果）
bool IsBuff()   → BuffType > 0

// 减益 Debuff（负面效果）
bool IsDebuff() → BuffType < 0
```

用途：
- UI 图标颜色区分（绿色/红色）
- "免疫负面效果"类 Buff 的过滤
- 驱散类技能（仅驱散负面/正面效果）

---

## 场景专用 Buff System

不同战斗场景使用各自专属的 Buff System，继承通用逻辑并添加场景特有规则：

| System 文件 | 适用场景 | 特殊行为 |
|-------------|---------|---------|
| `BuffComponentSystem.cs` | 通用战斗（所有关卡） | 标准 Buff 生命周期 |
| `BuffSystem.cs` | Buff 调度核心 | 管理所有 Buff Entity 的 Update 队列 |
| `GameSceneBuffComponentSystem.cs` | 战斗场景环境 Buff | 关卡环境规则（如全体+ATK%） |
| `SceneBuffComponentSystem.cs` | 关卡场景 Buff | 特定关卡的持久场景效果 |
| `MythInvaderBuffComponentSystem.cs` | 神话入侵 | Boss 阶段专属 Buff 逻辑 |
| `RogueLikeBuffComponentSystem.cs` | 肉鸽副本 | 随机卡牌效果 Buff |
| `SaqqaraRunisBuffComponentSystem.cs` | 赛格拉遗迹 | 联盟副本专属增益 |
| `SeasonalEventBoosterBuffComponentSystem.cs` | 季节活动 | 节日活动增益 Buff |
| `PrerogativeBuffComponentSystem.cs` | 特权权益 | 攻击/防御类特权 Buff |

---

## UI 组件

### ShieldBarComponentSystem — 护盾条（32 行）

```csharp
Refresh()
  → shield = CurrentShield（当前护盾值）
  → maxHp  = MaxHP（最大血量，作为基准）
  → ratio  = shield / maxHp
  → 若 shield <= 0：SetActive(false) 隐藏护盾条
  → 若 shield > 0：SetActive(true)，Shield.localScale.x = ratio
  
护盾条叠加在 HP 条上方，宽度比例 = 护盾值 / 最大HP
```

### EnemyBarComponentSystem — 敌人血条（94 行）

```csharp
// 组件包含：HP条、护盾条、MP条、元素图标、回合数文本

OnLoad()
  → 获取角色组件，配置精灵和文本，刷新元素图标

SetCfg()
  → 分别为 HP、护盾、MP 三条设置配置数据

RefreshHpBar()
  → 同时更新护盾条宽度 + HP条宽度
  → 完成新手引导后显示 HP 数值文本（"当前HP / 最大HP"）

RefreshMpBar()
  → 更新 MP/能量条进度（MP满时触发技能判断）

RefreshElementIcon()
  → 根据敌人元素类型（火/水/草/光/暗）切换对应颜色图标

RefreshShowEnemyRound()
  → 显示敌人本回合行动倒计时文本

NextAttackAnimation()
  → 播放"下回合即将攻击"预告动画（单位闪烁/图标出现）

ReleaseAttackAnimation()
  → 播放技能释放动画（与伤害判定帧同步）
```

### BuffIconComponentSystem — Buff 图标

```csharp
// 战斗界面角色头像下方显示所有激活的 Buff 图标
Refresh(unit)
  → 遍历 unit 的所有 BuffComponent
  → 按 BuffType 排序（正面在前 / 负面在后）
  → 为每个 Buff 显示：图标 Sprite + 剩余回合数文本
  → 超出显示数量时显示 "+N" 省略文本
```

---

## 技术栈

| 技术 | 用途 |
|------|------|
| ECS Entity + Component | 每个 Buff 是一个独立 Entity，挂在目标角色下 |
| NumericComponent | 属性数值管理与精确回滚 |
| Luban 配置 | Buff ID/触发时机/效果参数/MissionId 全数据驱动 |
| ETTask async/await | 特效 Prefab 异步加载、层数操作 |
| ObjectDataComponent | 技能任务执行中的临时数据存储 |
| BuffOpportunity 枚举 | 31 种时机覆盖战斗全流程的触发点 |
| MissionComponentSystem | Buff 效果通过 Mission 任务系统执行，实现逻辑复用 |
