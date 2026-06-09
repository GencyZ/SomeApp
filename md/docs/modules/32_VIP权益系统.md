# VIP 权益系统（VIP & Prerogative System）

## 模块位置

| 文件 | 路径 |
|------|------|
| 权益类型枚举 | `Model/Share/Gen/PrerogativeType.cs`（Luban 自动生成）|
| VIP 数据模型 | `Model/Share/Module/CustomData/VipBaseData.cs` |
| 权益数据模型 | `Model/Share/Module/CustomData/PrerogativeBaseData.cs` |
| VIP 购买组件 | `HotfixView/.../Common/VipBuyComponent/VipBuyComponentSystem.cs` |
| 月卡购买面板 | `HotfixView/.../Common/VipPassPanelComponent/VipPassPanelComponentSystem.cs` |
| 权益配置 | `Model/Share/Gen/TbPrerogativeConfigs.cs`（Luban 自动生成）|
| LocalData 集成 | `Model/Share/Module/Unit/LocalData/LocalDataComponent.cs` |

---

## 功能概述

VIP 权益系统为付费玩家提供 20 种特权，覆盖生产加速、建筑加速、额外抽卡机会、战斗属性加成、泰坦奖励提升等方面。权益以到期时间戳（毫秒）为有效性判据，支持多种权益同时激活，与游戏各功能模块深度集成（BuildingHelper/SummonHelper/BattleSystem 等均有权益检查入口）。

---

## 权益类型（PrerogativeType，20 种）

| 枚举值 | ID | 说明 |
|-------|-----|------|
| FOOD_AND_IRON_BOOST | 1 | 食物和钢铁生产量加成（倍率由配置表决定）|
| ACTIVITY_LEVEL_SWEEP | 2 | 活动关卡可使用扫荡功能（无需手动战斗）|
| SKIP_VIDEO_AD | 3 | 跳过视频广告直接获得广告奖励（等效于看完广告）|
| REDUCED_NORMAL_POWER_CONSUMPTION | 4 | 普通关卡体力消耗减少（-N 点/次）|
| BUILDING_ACCELERATOR | 5 | 建筑建造/升级时间折扣（减少 X% 时间）|
| ANOTHER_WORKER | 6 | 额外工人槽位（并行施工数 +1，需 VIP 激活）|
| DAILY_EXTRA_DROW_CARD | 7 | 每日额外普通召唤（6021001）1 次（DailyTimes 每日重置）|
| DAILY_EXTRA_ADVANCED_DROW_CARD | 8 | 每日额外史诗/限定召唤 1 次（DailyTimes 每日重置）|
| DAILY_REWARD | 9 | 会员每日奖励（DailyTimes 每日重置，领取发放道具）|
| TIME_VIP_DAILY_REWARD | 10 | 省时 VIP 每日奖励（与普通会员奖励独立）|
| WORLD_EXP1 | 11 | 世界战斗经验掉落加成（+X%）|
| WORLD_EXP2 | 12 | 世界战斗经验加成叠加（与 WORLD_EXP1 叠加计算）|
| WORLD_FOOD | 13 | 世界战斗食物掉落加成（+X%）|
| WORLD_IRON | 14 | 世界战斗钢铁掉落加成（+X%）|
| WORLD_SOLDIER | 15 | 世界战斗士兵掉落加成（+X%）|
| WORLD_ATK_BUFF | 16 | 世界战斗攻击力加成（战斗中 ATK +X%）|
| TITAN_ATK_BUFF | 17 | 泰坦战斗专属攻击力加成（仅泰坦战生效）|
| TITAN_DEF_BUFF | 18 | 泰坦战斗专属防御力加成（仅泰坦战生效）|
| TITAN_REWARD_LEVEL | 19 | 泰坦奖励等级提升（结算时选择更高档位奖励）|
| TITAN_REWARD_ADD | 20 | 泰坦额外奖励掉落（结算时额外发放 N 个道具）|

---

## 数据模型

### VipBaseData（会员基础数据）

```csharp
class VipBaseData
{
    public long EndStamp;  // VIP 到期时间戳（毫秒级 Unix 时间）
    public bool IsEffect { get => EndStamp > ServerTime.NowMs(); }
    // 直接比较毫秒时间戳，避免时区问题
}
```

### PrerogativeBaseData（权益基类）

```csharp
class PrerogativeBaseData
{
    public long EndStamp;  // 权益到期时间戳（毫秒）
    public bool IsEffect { get => EndStamp > ServerTime.NowMs(); }
}

// 带每日次数的权益（抽卡、每日奖励）
class PrerogativeDailyDrawCardData : PrerogativeBaseData
{
    public int DailyTimes;  // 当日剩余使用次数（跨天后由 ResetPrerogativeDailyTimes 重置）
}

// 带每日奖励的权益
class PrerogativeDailyRewardData : PrerogativeBaseData
{
    public int DailyTimes;       // 当日是否已领取（0=未领取，1=已领取）
    public int DailyRewardId;    // 当日奖励配置 ID（从 TbPrerogativeConfigs 读取）
}
```

### 接口标记

```csharp
interface IPrerogativeDailyRefreshTime
  // 标记有每日刷新机制的权益
  // CheckPassDay() 时遍历所有实现此接口的 PrerogativeBaseData，重置 DailyTimes

interface IPrerogativeDailyReward
  // 标记有每日奖励领取功能的权益
  // 用于主界面红点检查（DailyTimes > 0 表示可领取）
```

---

## 权益检查接口（LocalDataComponent）

```csharp
PrerogativeBaseData GetPrerogativeData(PrerogativeType type)
  → return LocalDataComponent.PrerogativeDatas[type]
    // PrerogativeDatas = Dictionary<PrerogativeType, PrerogativeBaseData>

bool GetPrerogativeIsEffect(PrerogativeType type) → bool
  → data = GetPrerogativeData(type)
  → if data == null: return false
  → return data.IsEffect  // 毫秒时间戳比较

bool GetAnyPrerogativeIsEffect(params PrerogativeType[] types) → bool
  // 任一权益有效则返回 true（用于"需要任意一种权益"的功能）
  → foreach type in types:
    if GetPrerogativeIsEffect(type): return true
  → return false

bool GetVipIsEffect() → bool
  → return LocalDataComponent.VipData.IsEffect
  // 注意：VipData 与 PrerogativeData 独立存储（月卡 VIP 与权益分开）

long GetPrerogativeEndStamp(PrerogativeType type) → long
  → return GetPrerogativeData(type)?.EndStamp ?? 0L
  // 用于倒计时 UI 显示（"VIP 还有 X 天到期"）

void ResetPrerogativeDailyTimes()
  // 跨天重置（由 UnitSystem.CheckPassDay() 调用）
  → foreach (type, data) in PrerogativeDatas:
    if data implements IPrerogativeDailyRefreshTime:
      ((PrerogativeDailyDrawCardData)data).DailyTimes = resetValue
        // resetValue 来自权益配置（通常为 1，即每天 1 次）
```

---

## VIP 购买组件（VipBuyComponent）

```csharp
void Init(int vipType)
  // vipType = 0：普通会员（月卡/年卡）
  //           1：省时 VIP

  → 礼包 ID 映射：
    - 普通 VIP 月卡：礼包 ID 5013027
    - 普通 VIP 年卡：礼包 ID 5013029
    - 省时 VIP：礼包 ID 5013031
  → 启动每秒刷新定时器（TimerComponent.NewRepeatedTimer(1000, SetState)）

void SetState()
  // 每秒刷新 UI 显示

  → if GetVipIsEffect() or GetPrerogativeIsEffect(对应type):
    → 显示剩余有效时间（ConvertLanguage(EndStamp)）
    → 隐藏购买按钮（已激活，不需要重复购买提示）
  → else:
    → 隐藏剩余时间
    → 显示购买按钮 + 价格

string ConvertLanguage(long endTimeStamp) → string
  // 格式化剩余时间字符串
  remaining = endTimeStamp - ServerTime.NowMs()
  days = remaining / 86400000L
  → if days >= 1: return $"剩余 {days}天 {HH:mm:ss}"
  → else: return $"剩余 {HH:mm:ss}"

void Buy()
  → 打开对应商城界面（ShopPanel → VIP 分区）

void SetPrice()
  → 从 PurchaseComponent（Apple/Google 商店本地价格）读取价格字符串
  → 显示实际本地化货币价格（如 "¥30" / "$4.99"）
```

---

## 月卡购买面板（VipPassPanelComponent）

```csharp
void Refresh(bool isMonth)
  → isMonth == true：展示月卡选项（30天）
  → isMonth == false：展示年卡选项（365天）
  → RefreshPanel()：更新图片/价格/权益奖励展示

void ShowBuyBtn()
  // 检查叠加冷却时间

  → currentEndStamp = GetPrerogativeEndStamp(prerogativeType)
  → remainDays = (currentEndStamp - ServerTime.NowMs()) / 86400000
  → cooldownDays = TbPrerogativeConfigs.Get(configId).MaxCooldownDays
  → if remainDays < cooldownDays:
    → 显示购买按钮（未超过冷却，可以叠加购买）
  → else:
    → 灰化按钮 + 显示"VIP 已满，无法叠加"提示
    // 防止玩家囤积过多 VIP 时长（通常冷却天数 = 30天，即最多叠加 30 天）

async ETTask BuyClicked()
  → 检查背包是否有半价优惠券（道具 ID 1200105）：
    → 若有：弹出选择弹窗（使用半价券 or 原价购买）
  → 发布 Commercialize_Call_BuyPurchaseEvent（解耦 IAP 触发）
  → IAP SDK 调起支付（Google Play / Apple StoreKit）
  → 支付成功回调：
    → 服务器验证 Receipt
    → 延长 PrerogativeBaseData.EndStamp（+30天 or +365天 的毫秒数）
    → 更新 LocalDataComponent
    → 刷新 VipBuyComponent UI
```

---

## 权益与各系统集成

| 权益 | 集成位置 | 实现方式 |
|------|---------|---------|
| `FOOD_AND_IRON_BOOST` | `BuildingHelper.GetProduceIncrease()` | 生产量 × 权益倍率 |
| `ANOTHER_WORKER` | `BuildingHelper.GetWorkingBuildingCount()` | 并行施工上限 + 1 |
| `BUILDING_ACCELERATOR` | 建筑倒计时折扣计算 | remainTime × (1 - discount%) |
| `DAILY_EXTRA_DROW_CARD` | `SummonHelper.GetDailySummonCount()` | 普通召唤次数 +1 |
| `DAILY_EXTRA_ADVANCED_DROW_CARD` | `SummonHelper.GetEpicSummonCount()` | 史诗/限定召唤次数 +1 |
| `SKIP_VIDEO_AD` | 广告播放前检查 | 跳过 SDK 调用，直接发放奖励 |
| `REDUCED_NORMAL_POWER_CONSUMPTION` | 体力消耗计算 | 消耗量 - N（最低消耗 1）|
| `TITAN_ATK_BUFF / TITAN_DEF_BUFF` | 泰坦战斗属性初始化 | 进入泰坦战斗时注入额外 ATK/DEF |
| `TITAN_REWARD_LEVEL` | 泰坦奖励结算 | 奖励等级 +1（选择更高档位）|
| `TITAN_REWARD_ADD` | 泰坦奖励结算 | 额外发放 N 个道具 |

---

## 技术栈

| 技术 | 用途 |
|------|------|
| Luban 配置（TbPrerogativeConfigs）| 权益参数、冷却天数、奖励 ID、每日次数 |
| LocalDataComponent（PrerogativeDatas）| 运行时权益状态缓存（Dictionary\<PrerogativeType, Data\>）|
| EndStamp 毫秒时间戳 | 到期判断（精确、无时区问题）|
| IPrerogativeDailyRefreshTime | 接口标记每日重置机制，跨天时统一处理 |
| IAP SDK（Google / Apple）| VIP 购买支付流程 |
| TimerComponent | VipBuyComponent 每秒刷新剩余时间显示 |
| Commercialize_Call_BuyPurchaseEvent | 事件解耦购买触发与 IAP 逻辑 |