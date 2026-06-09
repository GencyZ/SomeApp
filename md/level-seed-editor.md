# 关卡种子编辑器 — 逻辑流程文档

> 整理自 `SolitaireLevelEditor/` 目录及相关运行时代码，供开发参考。

---

## 一、整体架构概览

关卡种子系统由三层组成：

```
[编辑器层]  LevelEditorWindow（Unity EditorWindow）
                ↓ 编辑 & 导出 CSV / 生成 .bytes 种子文件
[数据层]    Assets/DebugConfig/Levels.csv
            Assets/Res/Seed/NewSeeds/Seed_{id}.bytes（编辑器格式，BSON）
                ↓ Luban 生成配置表
            TbSeedConfigs（cfg.cfg.SeedConfig，Luban 格式）
[运行时层]  LevelGenerateHelper（从 TbSeedConfigs 读种子 → 还原关卡牌局）
```

---

## 二、核心数据结构

### 2.1 EditorLevelData — 关卡编辑数据

编辑器内存中的关卡模型，不直接序列化到运行时。

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | string | 关卡 ID |
| `MovesLimit` | int | 最大步数，-1 为不限 |
| `CategoriesList` | List\<string\> | 启用的类目 ID 列表（如 "1","2","3"） |
| `StockList` | List\<string\> | 牌堆中的卡牌顺序 |
| `ColumnsList` | List\<ColumnData\> | 各列配置，每列含 `Cards`（已指定牌）和 `ColumnsCounts`（该列总牌数） |
| `IsRandom` | bool | 是否随机洗牌模式（不使用种子） |
| `SeedsList` | List\<int\> | 布局种子 ID 列表 |
| `SequenceSeedsList` | List\<int\> | 序列种子 ID 列表 |

**验证规则**：
- `MovesLimit > 场面牌数 + StockList.Count × 2`
- `ColumnsCounts >= 该列已配置牌数`（空位留给随机填充）

---

### 2.2 两套 SeedConfig（重要区分）

代码里有两种名字相近但格式和用途完全不同的 SeedConfig：

| | 编辑器格式 | 运行时格式（Luban） |
|---|---|---|
| **类名** | `SeedConfig`（`SeedConfig.cs`） | `cfg.cfg.SeedConfig`（Luban 自动生成） |
| **序列化** | MongoDB BSON（`MongoHelper`） | Luban ByteBuf 二进制 |
| **存储位置** | `Assets/Res/Seed/NewSeeds/Seed_{id}.bytes` | Luban 配置表 `TbSeedConfigs` |
| **读取方式** | `MongoHelper.Deserialize<SeedConfig>(bytes)` | `TbSeedConfigs.Get(group, seedId)` |
| **核心字段** | `SpecificStockIndices`、`SpecificColumnsIndices`、`StockIndices`、`ColumnsIndices` | `DeckOrder`（List\<SeedItem\>）、`TableauOrder`（List\<SeedItem\>）、`ColumnsCounts`、`SeedType` |
| **用途** | 编辑器内预览 / 生成流程中间态 | 游戏运行时还原牌局 |

两套格式对"定位一张牌"的字段是等价的：

```
编辑器:  SeedCardItemData { CategoryIndex, WordListIndex }
Luban:   SeedItem         { GroupIndex,    WordIndex      }
// GroupIndex == CategoryIndex，WordIndex == WordListIndex
```

**SeedCardItemData 定义**（编辑器格式）：

```csharp
public class SeedCardItemData
{
    public int CategoryIndex;   // 在 CategoriesList 中的位置（0-based）
    public int WordListIndex;   // 该分类 WordsList 中的单词位置（0-based）
    public bool IsFixed;        // 序列种子中是否固定（Shuffle 时保留位置）
}
```

`CategoryIndex + WordListIndex` 组合唯一确定一张卡牌，与具体的 WordId 字符串解耦，配置表改词不影响种子。

---

### 2.3 布局种子 vs 序列种子

| 维度 | 布局种子（SeedType.Random） | 序列种子（SeedType.Array） |
|---|---|---|
| **控制目标** | 牌的初始物理位置（哪张牌在哪列哪行）| 只定义各列容量，牌的分布纯随机 |
| **编辑器文件** | `Assets/Res/Seed/NewSeeds/Seed_{id}.bytes` | `Assets/Res/Seed/SequenceSeeds/SequenceSeed_{id}.bytes` |
| **Luban 字段** | `TableauOrder` + `DeckOrder` 精确还原每张牌 | 只用 `ColumnsCounts` + seedId 随机洗牌 |
| **应用时机** | 初始化局面时 | 初始化局面时（翻牌顺序由另一套序列种子系统控制）|

---

### 2.4 SeedId 的三重身份

`seedId` 在系统里身兼三职：

1. **文件名**：编辑器保存 `Seed_{seedId}.bytes`，文件系统层去重
2. **Luban 主键**：`TbSeedConfigs.Get(group, seedId)` 中的 `Id` 字段
3. **随机填充种子**：`new RandomUtil(seedConfig.Id)` — 保证每次用同一个整数洗牌，剩余牌的随机顺序是确定性的

因此同一个 `seedId` 在任意设备、任意时机运行，得到的牌局布局完全一致。

---

## 三、编辑器 UI 流程

**入口**：菜单 `Tools/关卡编辑器` → 打开 `LevelEditorWindow`

### 3.1 OnGUI 布局

```
┌─── 左侧面板 (480px) ──────────────────┐  ┌─── 右侧面板 ────────────────────────────────┐
│  数据源选择: 配置表 / CSV              │  │  DrawLevelEditor()                          │
│  玩法选择: 普通关卡 / 每日关卡         │  │  ├─ DrawLevelInfo()                         │
│  搜索框                               │  │  │   ├─ AB 分组选择（4个：地图/关卡/分类/单词）│
│  [新建关卡]                           │  │  │   ├─ 关卡基本信息（ID、步数、槽位数）     │
│  关卡网格（5列，按 id 排序）           │  │  │   ├─ 种子列表（布局种子）                │
│                                       │  │  │   └─ 序列种子列表                        │
│                                       │  │  └─ DrawLayoutArea()                        │
│                                       │  │      ├─ Stock 牌堆配置                      │
│                                       │  │      └─ Column 列配置（横向滚动）           │
└───────────────────────────────────────┘  └─────────────────────────────────────────────┘
```

### 3.2 AB 分组

编辑器内可选择 4 个 AB 分组维度，用于在不同实验组下预览/生成种子：

| 字段 | 对应配置表 |
|---|---|
| `LevelMapUserGroup` | 关卡顺序表（TbLevelMapConfig） |
| `LevelUserGroup` | 关卡表（TbLevelConfig） |
| `WordGroupUserGroup` | 分类表（TbWordGroupConfig） |
| `WordUserGroup` | 单词表（TbWordConfig） |

运行时查询均遵循 `Get(userGroup, id)` 失败后回退 `Get(0, id)` 的逻辑。

---

## 四、布局种子：生成流程详解

### 4.1 第一步：建立单词总表和两个索引

`GenerateSeed()` 首先把当前关卡所有类目的单词合并成一张大表：

```
对 CategoriesList 里每个类目，顺序拼接各自的 WordsList：
    allWordsList = [cat0.word0, cat0.word1, ..., cat1.word0, cat1.word1, ...]

同时建两个映射表：
    wordIndexMap:         wordId → 在 allWordsList 里的整数下标
    wordCategoryIndexMap: wordId → SeedCardItemData { CategoryIndex=X, WordListIndex=Y }
```

`CategoryIndex` 是该词属于第几个类目（0-based），`WordListIndex` 是它在该类目 `WordsList` 里的下标。

**`CategoryWordLengthList`**：还会记录此时每个类目的 `WordsList.Count`，用于日后检测词表增删。

### 4.2 第二步：把编辑器布局转成整数索引

```
Stock 区域（长度 = 总牌数 - 所有列 ColumnsCounts 之和）：
    StockIndices[i] =
        已指定牌 → wordId 在 allWordsList 的整数下标
        未指定位置 → -1（待随机填充）

Column 区域（每列一个子列表）：
    ColumnsIndices[col] =
        col.Cards[i] 有值 → wordId 对应的整数下标
        超出 col.Cards.Count 的位置 → 不写入（只记录已指定的）
```

### 4.3 第三步：确定 SeedId

- 手动输入了 ID → 直接用（可覆盖已有种子，弹窗确认）
- 没有输入 → `System.Random.Next(1, int.MaxValue)` 随机生成，扫描文件系统确保不重复（最多重试 100 次）

```csharp
seedConfig.SeedId = seedId;
seedConfig.RandomSeedId = seedId;  // 同一个 ID 既作为文件名，也作为后续随机填充的种子
```

### 4.4 第四步：调用 ApplySeedConfigToColumns 完成洗牌

备份当前编辑器关卡数据，然后调用 `ApplySeedConfigToColumns(seedConfig)`（详见 §4.6），把所有 `-1` 位置用剩余牌随机填满，使关卡布局完整。

### 4.5 第五步：从填好的布局中提取 Specific 格式

遍历填好后的 `StockList` 和 `ColumnsList`，把每个位置的 `wordId` 查 `wordCategoryIndexMap` 转成 `SeedCardItemData`：

```
"w_cat"   → SeedCardItemData { CategoryIndex=0, WordListIndex=2 }
"w_apple" → SeedCardItemData { CategoryIndex=1, WordListIndex=0 }
...
```

存进 `SpecificStockIndices`（Stock 每个位置）和 `SpecificColumnsIndices`（每列每个位置）。

### 4.6 ApplySeedConfigToColumns 的洗牌逻辑（核心）

这是生成和预览共用的核心方法，把"种子数据 → 完整的编辑器布局"：

**① 还原已知牌**

优先读 `SpecificStockIndices` / `SpecificColumnsIndices`（新格式）：

```
SeedCardItemData { CategoryIndex=X, WordListIndex=Y }
    → categoryWordsList[X][Y]
    → wordId（可能为 null，代表该词已被从配置表删除）
```

没有 Specific 数据时回退读 `StockIndices` / `ColumnsIndices`（旧格式，整数下标查 allWordsList）。

**② 修复 null（词被删除的情况）**

Stock 里有 null：
```
→ 向后查找同一 CategoryIndex 的牌，交换过来
→ 找不到同类 → 直接删除这个位置
```

Column 里有 null：
```
→ 从 Stock 里找同类第一张（PopFirstStockByCategory）
→ Stock 里也没同类 → 取 Stock 底部任意一张（PopStockBottom）
```

**③ 处理新增词（CategoryWordLengthList 检测到长度增加）**

```
把 oldLength ~ newLength 之间的新词
→ 找到 Stock 里该类目最后一张的位置，插入到它后面
→ Stock 里没有该类目 → 追加到 Stock 末尾
```

注意：`GenerateLevelDataWithSeedConfig`（运行时）里这段逻辑被注释掉了，目前运行时不处理新增词。

**④ 收集剩余牌并洗牌填空**

```
remainingCards = allWordsList 里所有还没被使用的词

用 RandomSeedId 创建 RandomUtil → Sweep（Fisher-Yates 洗牌）

按列顺序填满空位（col.Cards.Count → col.ColumnsCounts）
Stock 剩余空位补满，多余的追加到 Stock 末尾
```

**⑤ 写回 Specific 索引**

把填好的完整布局再次转成 `SeedCardItemData` 写回 `SpecificStockIndices` / `SpecificColumnsIndices`，记录本次洗牌的最终结果。

### 4.7 第六步：保存并恢复

```csharp
SaveSeedConfig(seedConfig);    // MongoHelper 序列化 → Seed_{seedId}.bytes
RestoreBackupLevel(backupLevel); // 恢复编辑器界面到洗牌前的状态
_currentEditorLevel.SeedsList.Add(seedId); // 关卡记录该种子 ID
```

显示统计弹窗：固定牌数 / 随机牌数 / 总牌数。

### 4.8 预览布局种子（PreviewSeed）

```
加载 Seed_{seedId}.bytes → MongoHelper.Deserialize<SeedConfig>
        ↓
备份当前 EditorLevelData → _backupEditorLevel
        ↓
ApplySeedConfigToColumns(seedConfig)  // 同上，把种子应用到编辑器视图
        ↓
_isPreviewMode = true（界面显示"取消预览"红按钮）
        ↓
用户点"取消预览" → RestoreBackupLevel() → _isPreviewMode = false
```

**安全保证**：预览不修改任何持久化数据，备份始终存在。

---

## 五、序列种子流程

### 5.1 生成序列种子（GenerateSequenceSeeds）

```
循环 generateCount 次：
  ① 随机生成唯一 SeedId（避免与已有文件冲突）
  ② BuildSequenceWordList()：按 CategoriesList 顺序合并所有单词
  ③ 用 SeedId 洗牌 → 生成随机排列
  ④ 前 columnTotalCount 张 → Column 区域
     剩余 → Stock 区域
  ⑤ 序列化 SequenceSeedConfig → SequenceSeed_{seedId}.bytes
```

### 5.2 预览并编辑序列种子

```
加载 SequenceSeed_{seedId}.bytes
        ↓
_isSequencePreviewMode = true
        ↓
DrawSequencePreview() 显示可编辑表格：
  ┌─────────┬──────┬──────┬──────────┬──────┬──────┐
  │ 序号    │ 分类 │ 索引 │ 单词 ID  │ 单词 │ 固定 │
  ├─────────┼──────┼──────┼──────────┼──────┼──────┤
  │ 0       │  1   │  3   │  w_001   │ cat  │ □    │
  │ ...     │      │      │          │      │      │
  └─────────┴──────┴──────┴──────────┴──────┴──────┘
        ↓
操作选项：
  [保存修改]     → SaveSequencePreviewChanges() → 覆盖 .bytes 文件
  [随机序列]     → ShuffleNonFixedSequence()：仅打乱 IsFixed=false 的项
  [↑↓ 交换位置] → AutoBalanceAfterMove()：移动后自动平衡 Column/Stock 分配
```

**`IsFixed` 的作用**：勾选后该牌在"随机序列"操作时保持原位，适合固定某些关键牌的出牌时机。

---

### 5.3 序列种子函数详解

#### 5.3.1 `BuildSequenceWordList(out List<int> categoryWordLengthList)` — 构建基础词表

序列种子生成的基础步骤，把当前关卡所有类目的单词展开成一张平铺列表。

```csharp
private List<SeedCardItemData> BuildSequenceWordList(out List<int> categoryWordLengthList)
// 重载：private List<SeedCardItemData> BuildSequenceWordList()  忽略输出参数
```

**参数**：
- `categoryWordLengthList`（out）：每个类目的词数，`[i]` = 第 i 个类目有几个词，用于日后检测词表增删

**执行逻辑**：

```
遍历 _currentEditorLevel.CategoriesList（每个类目 ID）：
  获取 cardGroupCfg（GetWordGroupConfigWithGroupFallback）
  记录 categoryWordLengthList[i] = cardGroupCfg.WordsList.Count（无效时记 0）
  遍历该类目每个词（wordListIndex 0-based）：
    跳过空词
    追加 SeedCardItemData { CategoryIndex=i, WordListIndex=wordListIndex }

返回完整平铺列表（所有类目按 CategoriesList 顺序拼接）
```

**输出示例**（2 个类目，各 3 个词）：

```
categoryWordLengthList = [3, 3]
list = [
  {cat:0,idx:0}, {cat:0,idx:1}, {cat:0,idx:2},   // 类目 0 的 3 个词
  {cat:1,idx:0}, {cat:1,idx:1}, {cat:1,idx:2}    // 类目 1 的 3 个词
]
```

此时 `IsFixed` 均为 `false`，固定标记只在编辑预览时由编辑者手动勾选。

---

#### 5.3.2 `BuildSequenceSeedList(int seedId)` — 洗牌得到序列

```csharp
private List<SeedCardItemData> BuildSequenceSeedList(int seedId)
```

**参数**：
- `seedId`：用于初始化 `RandomUtil` 的整数种子，保证同一 seedId 永远产生同一洗牌结果

**执行逻辑**：

```
① list = BuildSequenceWordList()         // 先得到平铺词表（原始顺序）
② seedId > 0 → SweepCards(list, new RandomUtil(seedId))
               // 用 seedId 做确定性 Sweep 洗牌
               // seedId == 0 时不洗牌，直接返回原始顺序
③ 返回洗牌后的 list
```

`SweepCards` 使用 `RandomUtil(seedId)` 驱动，与运行时 `LevelGenerateHelper.Sweep` 算法完全镜像，保证编辑器和游戏内行为一致（同一 seedId 得到相同牌序）。

---

#### 5.3.3 `GenerateSequenceSeeds()` — 批量生成序列种子（UI 入口）

点击 UI 上"生成序列种子"按钮时触发。

**完整执行流程**：

```
① 读 sequenceSeedGenerateCount（UI 输入框）→ generateCount（默认 1）

② BuildSequenceWordList(out categoryWordLengthList)：构建基础词表
   词表为空 → 弹窗提示，终止

③ 循环 generateCount 次：

   a. 生成唯一 seedId：
      System.Random.Next(1, int.MaxValue) 随机取整数
      如果 SequenceSeed_{seedId}.bytes 已存在
      或 _currentEditorLevel.SequenceSeedsList.Contains(seedId) → 重新取
      最多重试 100 次，超过 → 弹窗报错，终止本轮

   b. BuildSequenceSeedList(seedId)：
      BuildSequenceWordList() → SweepCards(list, new RandomUtil(seedId))
      → 得到洗牌后的完整牌序 list

   c. 计算 Column 总牌数：
      columnTotalCount = sum(_currentEditorLevel.ColumnsList[i].ColumnsCounts)

   d. 分割牌序：
      columnList = list[0 .. columnTotalCount-1]   // 前段给场面各列
      stockList  = list[columnTotalCount .. end]   // 后段给牌堆
      （columnTotalCount >= list.Count 时 stockList 为空）

   e. 构建 SequenceSeedConfig 并赋值：
      SeedId / LevelMapId / LevelMapUserGroup / LevelUserGroup
      WordGroupUserGroup / WordUserGroup / CategoryWordLengthList
      ColumnSequenceList = columnList
      StockSequenceList  = stockList

   f. SaveSequenceSeedConfig(config)       // 写 .bytes + .json
   g. _currentEditorLevel.SequenceSeedsList.Add(seedId)

④ 弹窗"已生成 N 个序列种子文件"
```

**与布局种子的核心区别**：布局种子记录每张牌的精确位置（哪列哪行），序列种子只记录牌的出现顺序，运行时按 `ColumnsCounts` 依次分配列容量（顺序即位置）。

---

#### 5.3.4 `SaveSequenceSeedConfig(SequenceSeedConfig config)` — 持久化序列种子

```csharp
public static void SaveSequenceSeedConfig(SequenceSeedConfig config)
```

双写设计：同时写 BSON 主文件和 JSON 预览文件。

```
① 主文件（BSON）：
   路径：Assets/Res/Seed/SequenceSeeds/SequenceSeed_{seedId}.bytes
   MongoHelper.Serialize(config) → File.WriteAllBytes(path, data)

② 预览文件（JSON，人可读）：
   路径：Assets/Res/Seed/SequenceSeedsPreView/SequenceSeed_{seedId}.json
   JsonUtility.ToJson(config, true) → File.WriteAllText(path, json)

③ AssetDatabase.Refresh()
```

`.json` 是 `.bytes` 的明文快照，便于 git diff 和人工检查，**运行时不读取**。

---

#### 5.3.5 `DeleteSequenceSeedConfig(int seedId)` — 删除序列种子

```csharp
private static bool DeleteSequenceSeedConfig(int seedId)
```

同时删除 `.bytes` 和 `.json` 两个文件，返回是否至少删掉了一个。UI 入口 `DeleteSequenceSeed()` 还会从 `_currentEditorLevel.SequenceSeedsList` 移除该 ID。

---

#### 5.3.6 `PreviewSequenceSeed()` — 进入序列预览/编辑模式

```csharp
private void PreviewSequenceSeed()
```

**执行流程**：

```
① 读 UI 输入的 sequencePreviewSeedId，验证是有效正整数

② LoadSequenceSeedConfig(seedId)：
   从 Assets/Res/Seed/SequenceSeeds/SequenceSeed_{seedId}.bytes 读 BSON
   → MongoHelper.Deserialize<SequenceSeedConfig>(bytes)
   文件不存在 → 返回 null → 弹窗"未找到该序列种子"，终止

③ _sequencePreviewConfig    = 加载到的配置
   _sequencePreviewColumnList = config.ColumnSequenceList 的副本（可独立编辑）
   _sequencePreviewStockList  = config.StockSequenceList  的副本

④ _isSequencePreviewMode = true
   → OnGUI 切换到 DrawSequencePreview() 渲染
```

**注意**：这里读的是编辑器 BSON 文件（`SequenceSeedConfig`），而非 Luban TbSeedConfigs，与运行时 `SequenceSeedConfigHelper.LoadSequenceSeedConfig()`（转发到 Luban）完全不同，不要混淆。

---

#### 5.3.7 `LoadSequenceSeedConfig(int seedId)`（私有，编辑器内部） — 读 BSON 文件

```csharp
private SequenceSeedConfig LoadSequenceSeedConfig(int seedId)
```

```
path = Assets/Res/Seed/SequenceSeeds/SequenceSeed_{seedId}.bytes
文件不存在 → 返回 null
文件存在   → bytes = File.ReadAllBytes(path)
           → MongoHelper.Deserialize<SequenceSeedConfig>(bytes)
```

**与运行时同名方法的区别**（易混淆点）：

| | 编辑器私有方法 `LevelEditorWindow.LoadSequenceSeedConfig` | 运行时公有方法 `SequenceSeedConfigHelper.LoadSequenceSeedConfig` |
|---|---|---|
| 返回类型 | `SequenceSeedConfig`（编辑器 BSON 格式） | `cfg.cfg.SeedConfig`（Luban 格式） |
| 读取来源 | `SequenceSeeds/SequenceSeed_{id}.bytes`（BSON） | `TbSeedConfigs.Get(group, seedId)`（Luban 二进制） |
| 用途 | 编辑器预览与编辑 | 游戏运行时还原牌局 |

---

#### 5.3.8 `DrawSequencePreview()` — 渲染序列种子编辑界面

```csharp
private void DrawSequencePreview()
```

`_isSequencePreviewMode == true` 时替换常规面板，渲染两栏可编辑表格。

**界面结构**：

```
┌──── 顶部操作栏 ─────────────────────────────────────────────────┐
│ [另存为序列种子]  [保存修改]  [随机序列]  [退出预览]            │
│ 另存为 ID 输入框: _________                                     │
│ diff 指示：Column 牌数 != expectedColumnCount → 标红提示        │
└─────────────────────────────────────────────────────────────────┘

左栏（Column 区域，areaType=0）    右栏（Stock 区域，areaType=1）
DrawSequenceList(                  DrawSequenceList(
  _sequencePreviewColumnList)        _sequencePreviewStockList)
```

**expectedColumnCount**：= 所有列的 `ColumnsCounts` 之和。`_sequencePreviewColumnList.Count != expectedColumnCount` 时界面标红提示不平衡，用户须手动操作或点"随机序列"自动平衡。

---

#### 5.3.9 `DrawSequenceList(List<SeedCardItemData>, ref Vector2, int areaType)` — 渲染单栏列表

```csharp
private void DrawSequenceList(
    List<SeedCardItemData> list,   // 要渲染的卡牌序列（Column 或 Stock）
    ref Vector2 scrollPos,         // GUI 滚动位置（由 EditorGUILayout.ScrollViewScope 维护）
    int areaType                   // 0 = Column 区域，1 = Stock 区域
)
```

每行渲染以下字段：

| 字段 | 类型 | 说明 |
|---|---|---|
| 序号 | 标签 | 当前行在列表中的下标（0-based） |
| 分类 (CategoryIndex) | 标签 | 所属类目索引 |
| 索引 (WordListIndex) | 标签 | 在该类目词表中的位置 |
| 单词 ID | 可编辑文本框 | 用户输入新 wordId 后按回车 → `TrySwapByWordId()` |
| 单词名 | 标签 | 通过 wordId 查配置表获取的名称 |
| 是否固定 (IsFixed) | Toggle | 勾选后该牌在 ShuffleNonFixedSequence 时不移动 |
| ↑ / ↓ | 按钮 | 与相邻项交换，完成后调用 `AutoBalanceAfterMove()` |

---

#### 5.3.10 `TrySwapByWordId(List<SeedCardItemData>, int, string, int)` — 按 WordId 交换牌位置

```csharp
private void TrySwapByWordId(
    List<SeedCardItemData> currentList,  // 当前行所在列表（Column 或 Stock）
    int currentIndex,                    // 当前行下标
    string targetWordId,                 // 用户输入的目标 wordId
    int currentAreaType                  // 0=Column，1=Stock
)
```

**执行流程**：

```
① 把 targetWordId → SeedCardItemData：
   在 categoryWordsList 中搜索对应的 { CategoryIndex, WordListIndex }
   找不到 → 弹窗提示，终止

② 搜索 targetWordId 在序列中的位置：
   先搜 Column 列表（areaType=0）
   未找到 → 再搜 Stock 列表（areaType=1）
   均未找到 → 弹窗提示"目标单词不在序列中"，终止

③ 执行交换：
   同列表：currentList[currentIndex] ↔ targetList[targetIndex]（简单 swap）
   跨列表：交换数据后调用 AutoBalanceAfterMove()（维持 Column/Stock 数量平衡）

④ GUI.FocusControl(null)   // 取消输入框焦点，防止残留
```

跨列表交换（Column ↔ Stock）后 Column 数量可能偏离 `expectedColumnCount`，因此必须触发平衡。

---

#### 5.3.11 `AutoBalanceAfterMove()` — 移动后自动平衡 Column/Stock 分配

```csharp
private void AutoBalanceAfterMove()
```

保证 `_sequencePreviewColumnList.Count == expectedColumnCount`。

**执行流程**：

```
expectedColumnCount = sum(col.ColumnsCounts for col in _currentEditorLevel.ColumnsList)

Column 数 > expectedColumnCount（Column 多了）：
  → 循环把 _sequencePreviewColumnList 末尾的牌移到 _sequencePreviewStockList 末尾
  → 直到 Column.Count == expectedColumnCount

Column 数 < expectedColumnCount（Column 少了）：
  → 循环把 _sequencePreviewStockList 末尾的牌移到 _sequencePreviewColumnList 末尾
  → Stock 为空时停止（不强制补齐）
```

任何修改序列的操作（↑↓ 移动、跨列表交换、ShuffleNonFixedSequence）完成后都会调用此函数，统一维持分配合法。

---

#### 5.3.12 `ShuffleNonFixedSequence()` — 随机打乱非固定项

```csharp
private void ShuffleNonFixedSequence()
```

对 Column 和 Stock 中 `IsFixed == false` 的项做 Fisher-Yates 洗牌，`IsFixed == true` 的项留在原位。

**执行流程**：

```
① 收集所有非固定项及其原始位置（list 类型 + 下标）：
   遍历 Column 列表：IsFixed=false → 记录 (listIndex=0, itemIndex=i, value)
   遍历 Stock 列表： IsFixed=false → 记录 (listIndex=1, itemIndex=i, value)

② 提取非固定项的值到 nonFixedItems

③ Fisher-Yates 打乱 nonFixedItems：
   System.Random（无种子，每次结果不同）
   for i = end → 0：swap(nonFixedItems[i], nonFixedItems[Random.Next(i+1)])

④ 按收集顺序（Column 的 indices 在前，Stock 的 indices 在后）
   把打乱后的值依次写回原始位置

⑤ AutoBalanceAfterMove()：重新平衡 Column/Stock 分配
```

**与生成时 SweepCards 的区别**：

| | SweepCards（生成阶段） | ShuffleNonFixedSequence（编辑阶段） |
|---|---|---|
| 随机性 | 确定性（传入 seedId 的 RandomUtil） | 真随机（无种子，每次不同） |
| 固定项 | 不支持（全量洗牌） | 支持（跳过 IsFixed=true 项） |
| 用途 | 首次生成序列种子 | 编辑器内手动重排 |

---

#### 5.3.13 `SaveSequencePreviewChanges()` — 保存预览修改

```csharp
private void SaveSequencePreviewChanges()
```

把当前编辑状态写回原文件，覆盖 `.bytes` 和 `.json`。

```
① _sequencePreviewConfig.ColumnSequenceList = _sequencePreviewColumnList
   _sequencePreviewConfig.StockSequenceList  = _sequencePreviewStockList
② SaveSequenceSeedConfig(_sequencePreviewConfig)
```

---

#### 5.3.14 `SaveAsSequenceSeed()` — 另存为新种子 ID

```csharp
private void SaveAsSequenceSeed()
```

把当前预览状态保存为全新的种子 ID，不覆盖原文件。

```
① 读 UI 输入框 saveAsSequenceSeedId，验证是有效正整数
② LoadSequenceSeedConfig(newId) != null → 弹窗确认是否覆盖
③ 创建新 SequenceSeedConfig，SeedId = 新 ID，
   复制 _sequencePreviewColumnList / _sequencePreviewStockList
④ SaveSequenceSeedConfig(newConfig)
⑤ _currentEditorLevel.SequenceSeedsList.Add(newId)
```

---

#### 5.3.15 `SweepCards<T>(List<T>, RandomUtil)` — 编辑器版洗牌（镜像运行时 Sweep）

```csharp
private void SweepCards<T>(List<T> list, RandomUtil random = null)
```

与运行时 `LevelGenerateHelper.Sweep` 完全相同的算法，保证编辑器和游戏内行为一致：

```
for i in 0..list.Count-1：
  ran = random.GetRandom(0, list.Count)   // [0, Count) 全范围随机
  swap(list[ran], list[i])
```

传入 `new RandomUtil(seedId)` → 确定性（同 seedId 同结果）；传 `null` → 内部新建无种子 RandomUtil，每次不同。

---

## 六、LevelGenerateHelper 完整逻辑（运行时）

`LevelGenerateHelper` 是关卡牌局生成的唯一入口，负责把配置表数据 + 种子 → 一局完整的牌面。所有函数均为静态方法。

### 6.0 输出结构：LevelStruct

```csharp
public class LevelStruct
{
    public List<BaseCard> DealCards;         // 牌堆（Stock），[0] 是第一张被翻出的牌
    public List<CardStack> TileCards;        // 场面各列，TileCards[i] 是第 i 列，[i][0] 是顶部可见牌
    public List<string> Catogeries;          // 本局主类目 ID 列表（界面顶部展示用）
    public List<string> DeckCategoryIdOrder; // 主类目 + 干扰类目的完整顺序（与种子 CategoryIndex 对齐）
    public int Seed;                         // 本局实际使用的布局种子 ID（0 = 无种子，纯随机）
    public int SequenceSeed;                 // 本局实际使用的序列种子 ID（0 = 无序列种子）
}
```

**DealCards 和 TileCards 的顺序约定**：内部生成时从底向上堆叠，最后统一 `Reverse()`，所以 `[0]` 永远是最先被操作到的牌。

---

### 6.1 函数调用关系总览

```
GenerateLevelData(LevelConfig, restartCount, LevelData)        ← 游戏主入口
  ├─ 有 SeedsPoolId → GenerateLevelDataWithSeedPool()          ← 种子池选种
  │    ├─ seed > 0 → GenerateLevelDataWithSeedConfig()         ← 精确还原
  │    │    ├─ [SeedType.Array] GenerateLevelData(categoriesList, ColumnsCounts, seedId)
  │    │    └─ [SeedType.Random] 精确还原 + Sweep(remainingCards, RandomUtil(seedId))
  │    └─ seed == 0 → GenerateLevelData(categoriesList, columnsCounts, 0)
  └─ 无 SeedsPoolId → GenerateLevelData(categoriesList, columnsCounts, 0)

  后处理（叠加特殊元素，非每日挑战时）：
  ├─ AddWildCard()           WildCard 元素
  ├─ HandleFrozenLevelData() 冰冻槽位元素
  ├─ HandleMagnetLevelData() 磁铁槽位元素
  └─ HandleCoinData()        金币元素（仅首次进入）

GenerateEndlessLevelData()                                      ← 无尽模式入口
  └─ GenerateLevelData(categoriesList, columnsCounts, seed)

GenerateLevelDataFromEditor()  [Editor only]                   ← 编辑器预览入口
  ├─ GenerateLevelDataWithSeedConfig()
  └─ GenerateLevelData()
```

---

### 6.2 `GenerateLevelData(LevelConfig, int, LevelData)` — 游戏主入口

```csharp
public static LevelStruct GenerateLevelData(
    LevelConfig levelConfig,   // Luban 关卡配置，含类目列表、列牌数、种子池 ID 等全部信息
    int restartCount,          // 玩家重开次数（0=首次进入，1=第一次重开，以此类推）
    LevelData levelData        // 当前关卡存档，用于读写种子池状态、特殊玩法数据
)
```

**执行流程**：

```
① 判断是否有种子池（levelConfig.SeedsPoolId > 0）
   ├─ 有 → GenerateLevelDataWithSeedPool(levelConfig, restartCount, levelData)
   └─ 无 → GenerateLevelData(levelConfig.CategoriesList, levelConfig.ColumnsCounts, 0)

② 生成完基础牌局后，读取特殊玩法配置（LevelElementHandler.GetLevelElementRuleConfig()）
   条件：featureCfg != null && !GameManager.Instance.IsDailyChallenge（非每日挑战）
   ├─ ElementType == WildCard            → AddWildCard()         在指定位置插入 Joker
   ├─ ElementType == FoundationBlock_Card → HandleFrozenLevelData()  初始化冰冻槽位
   ├─ ElementType == MagnetSlot          → HandleMagnetLevelData()   标记磁铁槽位
   └─ ElementType == Coins_Small         → HandleCoinData()
      （仅当 restartCount == 0，重开不重置金币位置）

③ 返回 LevelStruct
```

---

### 6.3 `GenerateEndlessLevelData(int, int)` — 无尽模式入口

```csharp
public static LevelStruct GenerateEndlessLevelData(
    int levelId,    // 无尽关卡 ID，对应 TbEndlessLevelConfig
    int seedIndex   // 使用该配置里第几个种子（超出范围则 seed=0，纯随机）
)
```

**执行流程**：

```
① 读 TbEndlessLevelConfig.Get(levelId)
   取 SeedsList[seedIndex] 作为 seed（越界则 seed=0）

② var random = seed > 0 ? new RandomUtil(seed) : new RandomUtil()
   用此随机器从候选池中选类目

③ 遍历 endlessLvCfg.CategoriesList（每项是一个"分类组"）：
   每个分类组有 CategoriesCount（要选几个）和 CategoriesIdList（候选类目池）
   用随机数从候选池里不重复地选出 CategoriesCount 个类目 ID，拼成 categoriesList

④ 调用 GenerateLevelData(categoriesList, endlessLvCfg.ColumnsCounts, seed)
```

---

### 6.4 `GenerateLevelDataWithSeedPool(LevelConfig, int, LevelData)` — 种子池选种（私有）

```csharp
private static LevelStruct GenerateLevelDataWithSeedPool(
    LevelConfig levelConfig,  // 含 SeedsPoolId，用于查 TbSeedPoolConfig
    int seedIndex,            // 重开次数（0=首次进，>0=重开）
    LevelData levelData       // 存档，持久化种子池队列状态
)
```

**第一步：AB 推权检测**

```
save_group = PlayerPrefs.GetInt("group_level_seedpooltable")
cur_group  = LevelSeedPoolHandler.GetLevelSeedPool()

两者不同（说明 AB 推权了，或首次进这一关）：
    → 清空 levelData.SeedPoolLayoutOrderList（重置随机队列，让新分组从头开始）
    → PlayerPrefs 更新为新分组值
```

**第二步：读取种子池配置**

```
seedPoolConfig = TbSeedPoolConfig.Get(cur_group, SeedsPoolId)
                 ?? TbSeedPoolConfig.Get(0, SeedsPoolId)  // fallback
```

**第三步：首次进关（seedIndex == 0）的种子选取**

*序列种子（sequenceSeed）：*
```
有 SequenceSeedsFirst → new RandomUtil() 随机取其中一个
没有 First            → 取 SeedPoolSequenceOrderList[0] 并出队
                        （队列为空时先从 SequenceSeedsOthers 洗牌初始化）
```

*布局种子（seed）：*
```
有 LayoutSeedsFirst → new RandomUtil() 随机取其中一个
没有 First          → 取 SeedPoolLayoutOrderList[0] 并出队，再把这个 seed 追加到队尾
                      （循环复用，队列为空时从 LayoutSeedsOthers 洗牌初始化）

特殊：DataManager.Instance.GetLanguageCh() && DataManager.Instance.GetSeed() != 0
    → 直接沿用存档里上次的 seed（保证切换语言后牌局不变）
```

**第四步：重开（seedIndex > 0）的种子选取**

```
othersIndex = seedIndex - 1

布局种子：
    SeedPoolLayoutOrderList 为空 → 重新从 LayoutSeedsOthers 洗牌初始化
    seed = SeedPoolLayoutOrderList[othersIndex % count]  // 循环取，不出队

序列种子：
    SeedPoolSequenceOrderList 为空 → 重新从 SequenceSeedsOthers 洗牌初始化
    othersIndex >= count → sequenceSeed = 0（不用序列种子）
    否则 sequenceSeed = SeedPoolSequenceOrderList[othersIndex]
```

**第五步：根据 seed 分路**

```
seed > 0  → GenerateLevelDataWithSeedConfig(categoriesList, seed)
seed == 0 → GenerateLevelData(categoriesList, columnsCounts, 0)

levelStruct.SequenceSeed = sequenceSeed  // 写入序列种子，供翻牌系统使用
```

---

### 6.5 `GenerateLevelDataWithSeedConfig(List<string>, int, EditorLevelData, int)` — 精确还原（核心）

```csharp
public static LevelStruct GenerateLevelDataWithSeedConfig(
    List<string> categoriesList,       // 本局类目 ID 列表，顺序必须与生成种子时完全一致
    int seedId,                        // 种子 ID：查 Luban TbSeedConfigs 的主键，同时作随机填充的种子
    EditorLevelData editorLevelData,   // 编辑器专用传值，运行时传 null（决定配置表读取方式）
    int wordGroup                      // AB 分组：-1 走 Handler 自动取，回放时传具体值
)
```

**第一步：读取种子配置（走 Luban）**

```csharp
var seedConfig = SequenceSeedConfigHelper.LoadSequenceSeedConfig(seedId);
// → SeedConfigHandler.GetSeedConfig(seedId)
// → TbSeedConfigs.Get(ABTestMgr 实验分组, seedId)
// → 取不到 fallback TbSeedConfigs.Get(0, seedId)
```

**第二步：SeedType 分支**

```csharp
if (seedConfig.SeedType == SeedType.Array)
{
    // 序列种子路径：不读 TableauOrder/DeckOrder
    // seedId 直接作为 RandomUtil 的随机种子，决定全部牌的洗牌顺序
    return GenerateLevelData(categoriesList, seedConfig.ColumnsCounts, seedId, wordGroup);
}
// 以下只走 SeedType.Random（布局种子）
```

**第三步：构建单词总表和卡牌字典**

```
allWordsList：按 categoriesList 顺序，把每个类目的 WordsList 依次拼接
    → [动物词0, 动物词1, ..., 食物词0, 食物词1, ...]

allCards：Dictionary<wordId, BaseCard>
    → 每个词生成一张 BaseCard（CardId=wordId，CardGroupId=类目ID）
    → editorLevelData == null → 走 Handler 读配置；否则直接查配置表（编辑器模式）

categoryWordsList：List<List<string>>
    → categoryWordsList[i] = 第 i 个类目的完整 WordsList
    → 用于后续通过 (GroupIndex, WordIndex) 反查 wordId
```

**第四步：从 DeckOrder / TableauOrder 还原牌位置**

读 `seedConfig.DeckOrder`（Stock 区域）：
```
foreach SeedItem { GroupIndex, WordIndex } in DeckOrder:
    wordId = categoryWordsList[GroupIndex][WordIndex]
    GroupIndex 或 WordIndex 越界 → wordId = null（该词已被删除）
    → 加入 stockWords 列表，记录 catIndex = GroupIndex（越界则 -1）
```

读 `seedConfig.TableauOrder`（场面各列），按 `ColumnsCounts` 顺序切分：
```
第 0 列 → TableauOrder[0 .. ColumnsCounts[0]-1]
第 1 列 → TableauOrder[ColumnsCounts[0] .. ColumnsCounts[0]+ColumnsCounts[1]-1]
...（index 全局递增）
每个 SeedItem 同样转为 wordId，存入 columnWordsList[col] + columnCategoryList[col]
```

**第五步：修复 null（词被删除的情况）**

Stock 里的 null：
```
有 catIndex → 从当前位置后面找同一 catIndex 的非 null 牌，交换过来
             → 找不到 → 删除这个位置（列表缩短，i--）
无 catIndex → 直接删除
```

Column 里的 null（`PopFirstStockByCategory` / `PopStockBottom`）：
```
有 catIndex → 从 stockWords 找同类第一张，取出放到这个位置
             → Stock 里没有同类 → 取 Stock 末尾任意一张非 null 牌
无 catIndex → 直接取 Stock 末尾
```

注意：新增词的插入逻辑在运行时**被注释掉**，词表新增词不会自动进入已有种子的牌局。

**第六步：写入 LevelStruct 已还原的牌**

```
for col i in columnWordsList：
    foreach wordId in columnWordsList[i]：
        wordId 为 null 或已在 usedCards 中 → 跳过
        card = allCards[wordId]
        card.TileIndex = i
        levelData.TileCards[i].PushCard(card, false)
        usedCards.Add(wordId)

foreach wordId in stockWords：
    有效且未使用 → levelData.DealCards.Add(allCards[wordId])
```

**第七步：随机填充剩余空位**

```
remainingCards = allCards 里所有不在 usedCards 中的牌

var random = new RandomUtil(seedConfig.Id)
// seedConfig.Id 就是 seedId，保证每次填充顺序一致（确定性）

Sweep(remainingCards, random)  // 洗牌

按列顺序填满空位：
    for col i：当前牌数 < ColumnsCounts[i] → 依次取 remainingCards[cardIndex++]

剩余未放列的牌 → 全部追加到 DealCards
```

**第八步：最终反转**

```csharp
levelData.DealCards.Reverse();
// 生成时从底向上堆，Reverse 后 [0] = 第一张被翻出的牌

foreach (var tileCard in levelData.TileCards)
    tileCard.Cards.Reverse();
// Reverse 后 [0] = 该列顶部可见的牌

levelData.Seed = random.Seed;        // 记录实际使用的随机种子值
levelData.Catogeries = categoriesList;
```

---

### 6.6 `GenerateLevelData(List<string>, List<int>, int, int)` — 纯随机生成

```csharp
public static LevelStruct GenerateLevelData(
    List<string> categoriesList,   // 类目 ID 列表，决定生成哪些牌
    List<int> columnsCounts,       // 各列容量，columnsCounts[i] = 第 i 列放多少张
    int seed,                      // 随机种子：0 = 每次不同，非 0 = 确定性复现
    int cattableGroup              // AB 分组：-1 走 Handler 自动取，回放传具体值
)
```

**执行流程**：

```
① 生成所有牌
   foreach 类目 in categoriesList：
       读 WordGroupConfig（按 cattableGroup 或 Handler）
       foreach word in WordGroupConfig.WordsList：
           allCards[wordId] = new BaseCard(wordId, 类目ID)

② 创建空列结构
   for i in columnsCounts.Count：
       levelData.TileCards.Add(new CardStack())

③ 洗牌
   var random = seed != 0 ? new RandomUtil(seed) : new RandomUtil()
   // seed=0 → 用时间戳初始化，每次结果不同
   // seed≠0 → 用该整数，每次结果相同（可复现）
   cards = allCards.Values.ToList()
   Sweep(cards, random)

④ 按列填入
   for col i：for j = 0 → columnsCounts[i]：
       cards[cardIndex].TileIndex = i
       TileCards[i].PushCard(cards[cardIndex++])

⑤ 剩余牌入 DealCards
   for i = cardIndex → cards.Count：DealCards.Add(cards[i])

⑥ 反转 + 写回 Seed
   DealCards.Reverse() / TileCards[i].Reverse()
   levelData.Seed = random.Seed
```

---

### 6.7 `Sweep<T>(List<T>, RandomUtil)` — 洗牌工具

```csharp
public static void Sweep<T>(
    List<T> list,          // 要洗牌的列表，原地修改
    RandomUtil random      // 随机数生成器（null 时内部新建无种子的）
)
```

**算法**：遍历每个位置 `i`，从 `[0, list.Count)` 随机选位置 `ran`，交换 `list[i]` 和 `list[ran]`。

与标准 Fisher-Yates 的区别：标准是从 `[i, Count)` 选，Sweep 是从全范围 `[0, Count)` 选，理论上某些排列概率略有偏差，实际影响极小。

---

### 6.8 `ShuffleList<T>(List<T>)` — 种子池队列初始化用（私有）

```csharp
private static void ShuffleList<T>(List<T> list)
```

标准 Fisher-Yates：从末尾向前遍历，每次从 `[0, i]` 随机选 `j` 与 `i` 交换。使用无种子的 `new RandomUtil()`（时间戳），每次结果不同。仅用于 `SeedPool` 的 Others 列表初始化，与牌局生成无关。

**与 Sweep 的区别**：ShuffleList 用于队列初始化（需要真随机）；Sweep 用于牌局生成（需要可复现，外部传入 RandomUtil）。

---

### 6.9 特殊元素处理函数

**`AddWildCard(List<CardStack>, Vector2Int, LevelData)`**

```csharp
private static void AddWildCard(
    List<CardStack> tiles,   // 当前场面各列
    Vector2Int position,     // x=列索引，y=列内行索引；< 0 或越界时随机选
    LevelData levelData      // 记录 Joker 的 FeatureInfo 位置（用于打点）
)
```
在目标位置 `Insert` 一张 `Card_Joker`（JokerId = "Card_Joker"），同时在 `levelData.FeatureInfo` 记录 `{列, 行}` 坐标。

---

**`HandleFrozenLevelData(LevelData, FeatureRuleConfig)`**

```csharp
private static void HandleFrozenLevelData(
    LevelData levelData,
    FeatureRuleConfig featureCfg  // ElementPara[1]-1 = 冰冻槽位索引；[2] = 解冻所需收牌数
)
```
初始化 `levelData.CollectZoneData`，把指定槽位标记为冰冻，并设置解冻条件。

---

**`HandleMagnetLevelData(LevelData, FeatureRuleConfig, LevelStruct)`**

```csharp
private static void HandleMagnetLevelData(
    LevelData levelData,
    FeatureRuleConfig featureCfg,  // ElementPara[0] = 目标列（对总列数取模，防越界）
    LevelStruct levelStruct        // 取列数做取模运算
)
```
把指定收集槽位的 `IsMagnetCollect` 设为 true。

---

**`HandleCoinData(LevelData, FeatureRuleConfig, LevelStruct)`**

```csharp
private static void HandleCoinData(
    LevelData levelData,           // 写入 BigCoinIndex（大金币在收集区的目标位置）
    FeatureRuleConfig featureCfg,  // ElementPara[0]-1 = 大金币索引；[1..n] = 哪些牌有小金币
    LevelStruct levelStruct        // 按列序×行序遍历，数到第 ElementPara[j] 张时打 HasCoin 标记
)
```
按场面遍历顺序（列序 × 行序）给指定序号的牌打上 `HasCoin = true`。仅在 `restartCount == 0` 时调用，重开不重置金币位置。

---

### 6.10 `GenerateLevelDataFromEditor(EditorLevelData)` — 编辑器预览（Editor Only）

```csharp
// #if UNITY_EDITOR 包裹，不进真机包
public static LevelStruct GenerateLevelDataFromEditor(EditorLevelData editorLevelData)
```

给编辑器"预览"按钮调用。种子选取优先级：
1. `editorLevelData.PreviewSeedConfig.RandomSeedId`（当前正在预览的种子）
2. `editorLevelData.SeedsList[0]`（关卡配置的第一个种子）
3. `0`（纯随机）

内部走与运行时完全相同的路径。

---

## 七、CSV 数据格式

**文件路径**：`Assets/DebugConfig/Levels.csv`

| 列名 | 格式 | 示例 |
|---|---|---|
| `group` | int | `0` |
| `id` | int | `1001` |
| `MovesLimit` | int | `60` |
| `CategoriesList` | 逗号分隔 | `1,2,3` |
| `StockList` | 竖线分隔 | `w001\|w002\|w003` |
| `ColumnsList` | 列用`;`分隔，列内牌用`\|`分隔 | `w001\|w002;w003\|w004` |
| `ColumnsCounts` | 各列总牌数竖线分隔 | `3\|3\|2` |
| `SeedsList` | ID 竖线分隔 | `10001\|10002` |
| `SequenceSeedsList` | ID 竖线分隔 | `20001\|20002` |

**多 GroupId 合并策略**：导出时先读取现有 CSV，保留其他 Group 的行，只替换当前编辑的 Group 数据。

> **重要：Levels.csv 是编辑器专用，运行时完全不读取它。**
>
> 游戏运行时只读取 Luban 生成的 `.bytes` 二进制配置表（`TbLevelConfig`、`TbSeedPoolConfig`、`TbWordGroupConfig`、`TbWordConfig`、`TbSeedConfigs` 等）。CSV 的作用仅限于：
> 1. 编辑器内 **"CSV 数据源"** 模式下查看/搜索关卡
> 2. 作为向 Luban 导入的中间格式（导出 CSV → Luban 工具读 CSV → 生成 .bytes）
>
> 所以在关卡加载代码中找不到任何读 CSV 的调用是正常的。

---

## 八、数据链路全图

```
编辑器编辑关卡布局
  ├─→ ExportToCSV() → Assets/DebugConfig/Levels.csv
  │       └─→ Luban 生成 → cfg_tblevelconfig.bytes / cfg_tbseedpoolconfig.bytes
  │
  └─→ GenerateSeed() → Seed_{id}.bytes（编辑器 BSON 格式）
          └─→ Luban 源表（手动/工具导入）→ TbSeedConfigs（Luban 二进制）
                └─→ 运行时 TbSeedConfigs.Get(group, seedId)
                      └─→ LevelGenerateHelper.GenerateLevelDataWithSeedConfig()
                            └─→ LevelStruct → GameManager 初始化局面
```

**注意**：运行时读的是 Luban `TbSeedConfigs`（cfg.cfg.SeedConfig），不是编辑器生成的 `.bytes` BSON 文件。两套格式需要保持同步。

---

## 九、文件存储结构

```
Assets/
├─ DebugConfig/
│  └─ Levels.csv                                      # 关卡数据（编辑器导出）
├─ Res/
│  ├─ Config/
│  │  ├─ cfg_tblevelconfig.bytes                      # Luban 关卡表（运行时）
│  │  ├─ cfg_tbwordgroupconfig.bytes                  # Luban 分类表
│  │  ├─ cfg_tbwordconfig.bytes                       # Luban 单词表
│  │  ├─ cfg_tbseedpoolconfig.bytes                   # Luban 种子池表
│  │  └─ cfg_tbseedconfigs.bytes                      # Luban 种子表（运行时读）
│  └─ Seed/
│     ├─ NewSeeds/Seed_{id}.bytes                     # 布局种子（编辑器 BSON，供编辑器预览）
│     ├─ SequenceSeeds/SequenceSeed_{id}.bytes        # 序列种子（编辑器 BSON）
│     ├─ SeedsPreview/Seed_{id}.json                  # 布局种子预览 JSON（编辑器用）
│     └─ SequenceSeedsPreView/SequenceSeed_{id}.json  # 序列种子预览 JSON（编辑器用）
Scripts/
└─ SolitaireLevelEditor/
   ├─ LevelEditorWindow.cs        # 编辑器主入口 & UI
   ├─ EditorLevelData.cs          # 关卡编辑数据模型
   ├─ SeedConfig.cs               # 布局种子数据类（编辑器格式）
   ├─ SequenceSeedConfigHelper.cs # 运行时种子加载入口（转发到 SeedConfigHandler）
   ├─ LevelCSVHelper.cs           # CSV 导入导出
   └─ EditorInputDialog.cs        # 简单输入对话框
```

---

## 十、常见注意事项

1. **种子与类目顺序强绑定**：种子通过 `CategoryIndex` 定位牌，`CategoriesList` 的顺序变化会导致旧种子应用时牌全部错位，需重新生成种子。

2. **ColumnsCounts 是上限不是精确值**：表示该列最多放多少张牌，`Cards.Count ≤ ColumnsCounts`，空位在运行时由随机牌填充。

3. **编辑器 .bytes 与 Luban 需手动同步**：编辑器生成的 `Seed_{id}.bytes`（BSON 格式）和 Luban `TbSeedConfigs` 是两套独立数据，需确保两者内容一致，否则运行时行为与编辑器预览不符。

4. **序列种子步数加成**：`SequenceSeedLevelHandler.GetSequenceSeedExtraMove()` 会返回额外步数，关卡实际步数 = `MovesLimit + 序列种子加成`。

5. **新增词不会自动插入运行时布局**：`GenerateLevelDataWithSeedConfig` 中新增词的插入逻辑被注释掉，词表有新词时只有编辑器预览（`ApplySeedConfigToColumns`）会处理，运行时不会。

6. **重开时种子不重复**：`SeedPool` 机制会把 `LayoutSeedsOthers` 预先洗牌后存入 `levelData.SeedPoolLayoutOrderList`，每次重开轮流取，保证同一关卡连续重开的种子不同。

7. **Sweep 是非标准 Fisher-Yates**：`Sweep` 方法每轮都从整个列表随机选位置交换（而非从当前位置到末尾），理论上分布均匀性略弱于标准 Fisher-Yates，但实际影响微乎其微。
