# Roguelike 肉鸽副本系统

## 模块位置

| 文件 | 路径 |
|------|------|
| 客户端 Helper | `HotfixView/Client/Game/Home/Helper/RoguelikeHelper.cs`（1870+ 行）|
| 数据模型 | `Model/Share/Module/CustomData/Activity/RoguelikeData.cs` |
| Buff 系统 | `HotfixView/Client/Game/Game/Component/Skill/RogueLike/RogueLikeBuffComponentSystem.cs` |
| 配置表（Luban 生成）| `Model/Share/Gen/cfg.TbRoguelike*.cs` |

---

## 功能概述

Roguelike 副本（ActivityType.ROGUELIKE = 20）是随机化的卡牌策略副本模式。玩家在地图上选择节点路线，每个节点触发不同事件（战斗/商店/随机事件/精英战），收集遗物（Relic）、英雄、资源，最终挑战 Boss。每局随机生成地图与事件，具有极高重复可玩性。系统核心在 `RoguelikeHelper.cs`（1870+ 行），封装了地图生成、遗物效果计算、节点交互、难度调整等全部逻辑。

---

## 核心枚举类型

### RoguelikeItemType — 物品类型（5 种）

| 枚举值 | 数字 | 说明 |
|--------|------|------|
| CallBeacon | 1 | 英雄召唤信标（消耗信标可在局内召唤新英雄加入队伍）|
| Resources | 2 | 通用资源（局内货币，用于商店购买）|
| Relic | 3 | 遗物/神器（持续生效的被动效果道具）|
| Key | 5 | 钥匙道具（用于解锁特定节点或宝箱）|
| RelicType | 6 | 遗物类型选择器（从多个遗物中选一个）|

### RoguelikeEffectType — 效果类型（24 种）

| 枚举值 | 数字 | 说明 |
|--------|------|------|
| Call | 1 | 立即召唤英雄（将新英雄加入局内队伍）|
| GetResources | 2 | 获得资源（局内货币增加）|
| GameSceneBuff | 3 | 为所有后续战斗添加场景 Buff（全局效果）|
| TileRule | 4 | 修改棋盘格规则（影响三消棋盘特定格子行为）|
| AddBattleReward | 5 | 增加战斗奖励百分比（后续战斗掉落×加成）|
| ReduceCallConsumption | 6 | 降低英雄召唤消耗（信标使用成本减少）|
| Wrap | 7 | 英雄晋阶/超越（提升某英雄的品阶）|
| EnterNodeGetResources | 8 | 进入节点时获得资源（节点入场奖励）|
| BoardRule | 9 | 棋盘规则修改（修改三消整体规则，如特殊棋子概率）|
| GetRelic | 11 | 获得/失去遗物（事件触发时添加或移除某遗物）|
| Battle | 12 | 战斗修改器（修改本次战斗的特定参数）|
| ChangeEnding | 13 | 更改最终 Boss 战（替换 Boss 类型或追加特殊 Boss）|
| GetReward | 14 | 获得奖励包（发放指定礼包道具）|
| SetResource | 15 | 设置资源数值（直接设定资源量，非增量）|
| KeyConversionEfficiency | 16 | 提升钥匙转化效率（钥匙使用收益倍率）|
| MapRate | 17 | 改变地图节点类型出现概率（商店/战斗/事件节点比例）|
| AttributeAdd | 21 | 增加英雄属性（某英雄或全队属性永久增加）|
| SceneBuffAdd | 22 | 根据资源数量添加场景 Buff（资源越多 Buff 越强）|
| ScoreAdd | 23 | 增加最终得分（结算分数加成）|
| DodgeAdd | 24 | 增加闪避概率（战斗中闪避率提升）|

### RoguelikeUnlockType — 解锁条件类型（5 种）

| 枚举值 | 数字 | 说明 |
|--------|------|------|
| ResourceReach | 1 | 局内资源达到指定数量才解锁该节点/选项 |
| HeroStateReach | 2 | 英雄达到指定状态（品阶/等级）才解锁 |
| IncidentThrough | 3 | 完成指定随机事件后解锁后续选项 |
| SkillTreeLock | 4 | 技能树特定节点未研究时锁定 |
| HeroCount | 5 | 队伍中英雄数量达到指定值才解锁 |

---

## 配置表（Luban，10 张）

| 配置表 | 说明 |
|--------|------|
| `TbRoguelikeChapterConfigs` | 章节/关卡配置（Boss 类型、可用节点数、通关奖励）|
| `TbRoguelikeItemConfigs` | 道具/遗物配置（效果类型、效果参数、稀有度、图标）|
| `TbRoguelikeMapConfigs` | 地图生成配置（节点类型分布权重、地图层数、分支数量）|
| `TbRoguelikeNodeConfigs` | 节点类型配置（战斗/商店/事件/精英/Boss 节点的参数）|
| `TbRoguelikeShopConfigs` | 商店货架配置（出售道具池、价格、刷新次数）|
| `TbRoguelikeDifficultyConfigs` | 难度修改器配置（敌人强度系数、奖励倍率、特殊规则）|
| `TbRoguelikeSkillTreeConfigs` | 技能树配置（局外解锁的持久被动技能节点）|
| `TbRoguelikeAdaptabilityConfigs` | 适应性/经验配置（局外成长系统，英雄与遗物的适配度）|
| `TbRoguelikeConstConfigs` | 游戏常量配置（信标消耗基础值、遗物选择数量等）|
| `TbRoguelikeUnlockConfigs` | 解锁条件配置（各 UnlockType 对应的判断参数）|

---

## 核心数据结构（RoguelikeData）

```
RoguelikeData（活动总数据，本地存储）
├── ChapterId              - 当前选择的章节 ID
├── DifficultyId           - 当前难度
├── IsRunning              - 是否有进行中的局
├── CurrentFloor           - 当前所在地图层数
├── CurrentNodeId          - 当前所在节点 ID
├── Resources              - 局内资源数量（局内货币）
├── Heroes[]               - 队伍中的英雄列表
│   └── HeroId/Level/Tier  - 英雄信息
├── Relics[]               - 已获取遗物列表
│   └── RelicId/EffectType - 遗物信息
├── Keys                   - 持有钥匙数量
├── MapNodes[]             - 已生成的地图节点及状态
│   └── NodeId/Type/IsVisited/IsCompleted
└── Score                  - 本局累计得分
```

---

## RoguelikeHelper 核心逻辑（1870+ 行）

### 地图生成

```csharp
void GenerateMap(int chapterId, int difficultyId)
  → config = TbRoguelikeChapterConfigs.Get(chapterId)
  → mapConfig = TbRoguelikeMapConfigs.Get(config.MapId)
  → 逐层生成节点：
    foreach layer in config.LayerCount:
      → 根据 mapConfig.NodeTypeWeights 随机节点类型
        // 战斗节点权重最高，商店节点次之，事件节点最低
      → 生成分支（mapConfig.BranchCount 决定并行路线数）
      → 记录节点连通性（玩家可到达的路径）
  → 最后一层强制为 Boss 节点
  → 存储到 RoguelikeData.MapNodes
```

### 遗物效果计算

```csharp
void ApplyRelicEffect(RoguelikeItemConfig relicConfig, RelicTrigger trigger)
  // 根据遗物 EffectType 执行对应逻辑
  → switch relicConfig.EffectType:
    case GameSceneBuff:
      → BattleSystem.AddSceneBuff(relicConfig.EffectParams)
        // 将遗物 Buff 注入下一场战斗

    case TileRule:
      → Match3RuleComponent.AddTileRule(relicConfig.EffectParams)
        // 修改三消棋盘特定格子的规则

    case AttributeAdd:
      → foreach hero in currentTeam:
          hero.NumericComponent.Add(relicConfig.AttributeType, relicConfig.Value)
        // 永久增加英雄属性，持续整局

    case AddBattleReward:
      → rewardMultiplier += relicConfig.EffectParams[0]
        // 积累奖励倍率，战斗结算时统一乘以

    case SceneBuffAdd:
      → buffLevel = GetBuffLevel(currentResources, relicConfig.EffectParams)
        // resources > threshold[i] → 选择对应等级的 Buff
      → BattleSystem.AddSceneBuff(buffLevel)

    case ReduceCallConsumption:
      → callCostMultiplier -= relicConfig.EffectParams[0]
        // 降低信标召唤消耗（不低于最小值）
```

### 节点交互

```csharp
async ETTask EnterNode(int nodeId)
  → nodeConfig = TbRoguelikeNodeConfigs.Get(nodeId)
  → UnlockCheck(nodeConfig.UnlockConditions)  // 检查解锁条件
  → switch nodeConfig.NodeType:
    case Battle:
      → 启动三消战斗（使用局内英雄队伍）
      → 战斗胜利：GetBattleRewards() × rewardMultiplier
      → 战斗失败：扣除英雄血量或触发死亡事件

    case Shop:
      → 生成商店货架（TbRoguelikeShopConfigs 随机选取道具）
      → 玩家消耗 Resources 购买
      → 每次刷新消耗额外资源

    case Incident:
      → 随机选取事件（TbRoguelikeNodeConfigs.IncidentPool）
      → 展示选项（1~3 个，根据 UnlockConditions 过滤可用选项）
      → 玩家选择 → 执行对应 Effect

    case Elite:
      → 强化版战斗（敌人属性 × DifficultyConfig.EliteMultiplier）
      → 额外掉落精英遗物

    case Boss:
      → 最终 Boss 战（若有 ChangeEnding 遗物则替换 Boss）
      → 胜利：章节通关，发放通关奖励
```

### 解锁条件判断

```csharp
bool UnlockCheck(UnlockCondition[] conditions)
  → foreach condition in conditions:
    switch condition.Type:
      case ResourceReach:
        → if currentResources < condition.Para: return false
      case HeroStateReach:
        → hero = FindHero(condition.HeroId)
        → if hero.Tier < condition.Para: return false
      case IncidentThrough:
        → if !completedIncidents.Contains(condition.IncidentId): return false
      case SkillTreeLock:
        → if !skillTree.IsUnlocked(condition.SkillNodeId): return false
      case HeroCount:
        → if currentTeam.Count < condition.Para: return false
  → return true
```

### 难度调整

```csharp
void ApplyDifficulty(int difficultyId)
  → diffConfig = TbRoguelikeDifficultyConfigs.Get(difficultyId)
  → 敌人属性 *= diffConfig.EnemyStrengthMultiplier
  → 战斗奖励 *= diffConfig.RewardMultiplier
  → 若 diffConfig.HasSpecialRule:
      → 应用特殊规则（如强制某种棋盘限制）
```

---

## Buff 系统（RogueLikeBuffComponentSystem）

```csharp
// 局内 Buff 与标准 Buff 系统分离，专属于 Roguelike 局内使用
class RogueLikeBuffComponentSystem
  // 挂载在战斗根 Entity 上，每局开始时重新初始化

  Awake():
    → 从 RoguelikeData.Relics 中读取所有 GameSceneBuff 类型遗物
    → 为当前战斗注入对应的场景 Buff
    → 遗物 Buff 叠加（同类 Buff 数值叠加，不同类独立生效）

  void TouchOff(BuffOpportunity opportunity):
    → 检查所有局内 Buff 的触发时机
    → 匹配 opportunity 的 Buff 执行 Execute()

  void AddEnemyObservers():
    → 为敌方单位添加 Buff 观察者（处理部分反制型遗物效果）
```

---

## UI 组件

| 组件 | 功能 |
|------|------|
| `RoguelikeEntryComponent` | 活动入口展示（章节选择、难度选择、历史记录）|
| `RoguelikeLevelComponent` | 关卡选择界面（展示地图缩略图与通关要求）|
| `RoguelikeMileStoneComponent` | 里程碑进度展示（局外成就/解锁进度）|
| `RoguelikeNodeItemComponent` | 地图节点展示项（图标/状态/连线渲染）|
| `RoguelikeRelicItemComponent` | 遗物展示项（图标/名称/效果描述）|
| `RoguelikeShopItemComponent` | 商店道具展示项（价格/库存/购买按钮）|
| `RoguelikeSkillTreeComponent` | 技能树面板（局外持久解锁的被动技能节点树）|

---

## 技术栈

| 技术 | 用途 |
|------|------|
| Luban 配置（10 张表）| 章节/节点/遗物/难度/商店/技能树全数据驱动 |
| RoguelikeData | 本地存储局内进度（JSON→zlib→AtomicFileWriter）|
| ActivityType.ROGUELIKE (20) | 活动调度入口（活动系统统一管理）|
| RogueLikeBuffComponentSystem | 专属局内 Buff 系统（与标准 Buff 隔离）|
| RoguelikeHelper（1870+ 行）| 地图生成/遗物效果/节点交互/难度调整全封装 |
| BuffOpportunity | 遗物 Buff 触发时机与战斗系统集成 |
| Match3（三消系统）| Roguelike 战斗节点复用三消战斗框架 |
| ECS Component | 局内状态存储，Destroy 时自动清理 |
