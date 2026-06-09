# YooAsset 资源管线完整流程（逐节深挖版）

> 适用版本：YooAsset 2.3.17 / Unity 2022.3.62f2 / HybridCLR
> 整理范围：资源组织 → 打 Bundle（SBP）→ 上传 CDN → 启动初始化 → 版本/清单更新 → 下载 → 加载/卸载 → 覆盖安装清理 → 引用计数 → 打包策略 → Manifest 结构
>
> 关键文件索引：
> | 文件 | 职责 |
> |---|---|
> | `Unity/Assets/Framework/Runtime/Gear/Res/ResManager.cs` | 封装层 + 三种初始化 + 加载/下载/卸载 |
> | `Unity/Assets/Framework/Runtime/Gear/Res/ResVersionHelper.cs` | 版本号策略（强更/比较/校验） |
> | `Unity/Assets/Framework/Runtime/Gear/ApplicationKernel.cs` | 启动内核 + HybridCLR 装配 |
> | `Unity/Assets/Framework/Runtime/Gear/BootstrapPanel.cs` | 启动 UI + 并发初始化链 + 进度条 |
> | `Unity/Assets/Framework/Runtime/Utility/AppConst.cs` | CDN / 版本服务地址 |
> | `Unity/Assets/Scripts/GameApp.cs` | 热更入口 StartUp |
> | `Unity/Assets/Scripts/Manager/Share/PreDownloadMgr.cs` | 静默更新 + 关卡分批预下载 |
> | `Unity/Assets/Scripts/Manager/Share/SpriteProgressiveLoader.cs` | 渐进式（低清→高清）加载 |
> | `Unity/Assets/Scripts/Manager/Share/SceneryBgLoader.cs` | 场景大图按需下载 |
> | `Unity/Assets/Editor/Builder/Editor/BundlePackTool.cs` | AB 构建 + 上传目录整理 |
> | `Unity/Assets/Framework/Editor/BuildAssembliesHelper.cs` | 热更 dll 编译 |
> | `Unity/Assets/Framework/Editor/HybridCLREditor.cs` | AOT dll 拷贝 |
> | `Unity/Assets/AssetBundleCollectorSetting.asset` | 资源收集器配置 |

---

## 0. 全局参数与两套版本号

### 0.1 关键常量（`AppConst.cs`）
```csharp
public static string GetURL() {
#if DEV_BUILD || UNITY_EDITOR
    return "https://solitairedev.joinsuperhero.com";   // 测试版本服务
#else
    return "https://solitaire.joinsuperhero.com";      // 正式版本服务
#endif
}
public const string CDN     = "https://dqf4qmb4r1tbc.cloudfront.net";  // CloudFront CDN
public const string AppName = "SAMGame";
public const string AssetDir= "StreamingAssets";
```

| 项 | 值 | 位置 |
|---|---|---|
| 包名 | `DefaultPackage` | `ResManager.DefaultPkgName` `:77` |
| CDN 根 | `https://dqf4qmb4r1tbc.cloudfront.net` | `AppConst.CDN` |
| 版本服务（正式/测试） | `solitaire` / `solitairedev`.joinsuperhero.com | `AppConst.GetURL()` |
| CDN 资源路径 | `{CDN}/Android/Solitaire/v{大版本}`、`{CDN}/IOS/Solitaire/v{大版本}` | `ResManager.cs:292-304` |

### 0.2 两套版本号（务必区分）
- **大版本** = `Application.version` 取前两段。`GetHotFixBigVersion()`（`ResManager.cs:522-536`）：
  ```csharp
  var core = version.Split('-', '+')[0];   // "2.0.6-beta" → "2.0.6"
  var parts = core.Split('.');
  return parts.Length >= 2 ? $"{parts[0]}.{parts[1]}" : core;  // → "2.0"
  ```
  作用：决定 CDN 目录 `v2.0`。同一 `2.0.x` 包体共用一套 CDN 资源。
- **清单版本 `bundleVersion`** = 打包时 `{Application.version}.{yyyyMMddHHmm}`（如 `2.0.6.202606031530`）。作用：传给 `UpdatePackageManifestAsync`，定位具体哪份资源清单。

> 版本服务返回的 `value` 就是 `bundleVersion`；客户端用它更新清单。CDN 目录用大版本，清单选择用 bundleVersion，两者正交。

---

## 1. 资源组织与"引用"规则

### 1.1 收集器全局设置（`AssetBundleCollectorSetting.asset` 头部）
```
UniqueBundleName: 0       # 包名不加包裹名前缀
EnableAddressable: 0      # 不启用 Addressable 寻址（用 AssetPath/文件名）
LocationToLower: 0        # 地址不转小写 → 加载路径大小写敏感（!!! 易错点）
```

### 1.2 三类规则
- **ActiveRule**：`EnableGroup`（组生效）。
- **AddressRule**：全部 `AddressByFileName` → 业务用**文件名**即可寻址（重名会冲突，需保证文件名唯一）。
- **PackRule**（分包粒度）：
  | PackRule | 含义 | 用在 |
  |---|---|---|
  | `PackSeparately` | 每个资源单独成包 | UI（每 prefab 一包）、TileBigBg 大图、各 `_Low` |
  | `PackDirectory` | 每个子目录一包 | Audio/Config/Scene/AotDlls/Hotfix/各 WorldLevel(每30关) |
  | `PackTopDirectory` | 收集根整体一包 | Atlas/Level_Low/TiltBigBg_Low |
- **FilterRule**：`CollectAll` / `CollectSprite` / `CollectMaterial` / `CollectTMPFont`（后三个自定义见 `Assets/Editor/YooAssetCustomCollecter.cs`）。

### 1.3 自定义过滤规则（`YooAssetCustomCollecter.cs`）
```csharp
public class CollectMaterial : IFilterRule  // 只收 .mat
public class CollectTMPFont  : IFilterRule  // 只收 .asset（TMP 字体）
```
`CollectSprite` 用于关卡贴图组，只收图片资源。

### 1.4 Tag 体系（下载分批的核心）
| Tag | 含义 |
|---|---|
| `Base` | 必须随安装包（进 StreamingAssets），首启即用 |
| `Level` | 仅 CDN，运行时按需/静默下载 |
| `AotDlls` | HybridCLR AOT 元数据（同时含 `Base`） |
| 细分 Tag（`TileBigBg`/`ThemeBigBg`/`ThemeBGBanner`…） | 给特定图组单独下载用 |

> `HasTag`（`PackageAsset.cs` / `PackageBundle.cs`）做 tag 匹配，下载器据此筛选资源。

---

## 2. 打 Bundle（编译热更 + SBP 构建）

入口 `BundlePackTool.PackageAndroid()`（`:21`）/`PackageIOS()`（`:316`）：先 `CopyHotFixDll()` 再 `TotalPackage_Increase()`。

### 2.1 Step1 编译热更 DLL
**正式：`CopyHotFixDll()`（`:40`）→ `BuildAssembliesHelper.BuildGameProj(Release)`（`BuildAssembliesHelper.cs:16`）**：
```csharp
public const string CodeDir        = "Assets/Res/HotFixDlls/";  // 产物落点(进Bundle)
public const string BuildOutputDir = "./Temp/Bin/Debug";        // 编译中间目录

BuildMuteAssembly("Scripts", ["Assets/Scripts/"], [], codeOptimization);
File.Copy(Temp/.../Scripts.dll, Assets/Res/HotFixDlls/Scripts.dll.bytes);
File.Copy(Temp/.../Scripts.pdb, Assets/Res/HotFixDlls/Scripts.pdb.bytes);
```
`BuildMuteAssembly`（`:32`）细节：
- 递归收集 `Assets/Scripts/**/*.cs` → `AssemblyBuilder`。
- `compilerOptions.AllowUnsafeCode = true`（HybridCLR 需要）。
- `additionalDefines = ["UNITY_COMPILE"]`；`flags = None`（正常发布，非 Dev）。
- `referencesOptions = UseEngineModules`；`ApiCompatibilityLevel` 取 PlayerSettings。
- `assemblyBuilder.Build()` 后**主线程 `Thread.Sleep(1)` 轮询 `EditorApplication.isCompiling`** 直到编译完成。

**Jenkins：`CopyHotFixDllForJenkins()`（`BundlePackTool.cs:50`）**——batchmode 下 `isCompiling` 不可靠，改用**文件存在性轮询**（`BuildMuteAssemblyForJenkins`，每 500ms 查 dll 是否生成，最多 10 分钟超时），并删旧文件、校验产物大小。

**AOT dll 准备：`HybridCLREditor.CopyAotDll()`（`HybridCLREditor.cs:13`，菜单 `HybridCLR/CopyAotDlls`）**：
```csharp
fromDir = HybridCLRSettings.strippedAOTDllOutputRootDir/{平台};
toDir   = development ? "Assets/Res/DevelopAotDlls" : "Assets/Res/ReleaseAotDlls";
Directory.Delete(toDir, true); Directory.CreateDirectory(toDir);
foreach (aotDll in HybridCLRSettings.patchAOTAssemblies)
    File.Copy(fromDir/aotDll, toDir/$"{aotDll}.bytes");   // 如 mscorlib.dll → mscorlib.dll.bytes
```

### 2.2 Step2 SBP 构建 `BuildBundle()`（`:350`）
```csharp
buildVersion = $"{Application.version}.{yyyyMMddHHmm}";    // 清单版本

ScriptableBuildParameters p = new();
p.BuiltinShadersBundleName = GetBuiltinShaderBundleName(packageName);  // 内置shader包名(须与收集器一致)
p.MonoScriptsBundleName    = GetMonoScriptsBundleName();               // "unitymonos"包
p.BuildOutputRoot          = AssetBundleBuilderHelper.GetDefaultBuildOutputRoot();
p.BuildinFileRoot          = AssetBundleBuilderHelper.GetStreamingAssetsRoot();
p.BuildPipeline            = EBuildPipeline.ScriptableBuildPipeline;   // SBP
p.BuildBundleType          = (int)EBuildBundleType.AssetBundle;
p.BuildTarget              = buildTarget;
p.PackageName              = "DefaultPackage";
p.PackageVersion           = buildVersion;
p.VerifyBuildingResult     = true;
p.EnableSharePackRule      = true;                                     // 共享依赖自动分包
p.FileNameStyle            = EFileNameStyle.BundleName_HashName;       // 包名+hash
p.BuildinFileCopyOption    = EBuildinFileCopyOption.ClearAndCopyByTags;// 内置目录:清空后按标签拷
p.BuildinFileCopyParams    = "Base";                                  // 仅Base进StreamingAssets
p.EncryptionServices       = new EncryptionNone();
p.CompressOption           = ECompressOption.LZ4;
p.ClearBuildCacheFiles     = false;                                   // 增量构建
p.UseAssetDependencyDB     = true;                                    // 依赖DB加速

var buildResult = new ScriptableBuildPipeline().Run(p, true);
if (buildResult.Success) CreateBundleInfo(buildResult.OutputPackageDirectory, buildVersion);
```

**参数详解**：
| 参数 | 作用与影响 |
|---|---|
| `BuildPipeline=SBP` | Scriptable Build Pipeline，增量、确定性好 |
| `PackageVersion` | 生成 `PackageManifest_DefaultPackage.{ver}.bytes/.hash` + `DefaultPackage.version` |
| `FileNameStyle=BundleName_HashName` | 文件名带 hash，内容变名变 → 天然增量/缓存友好 |
| `BuildinFileCopyOption=ClearAndCopyByTags` | 构建后清空内置目录再按标签拷贝，避免旧资源残留 |
| `BuildinFileCopyParams="Base"` | **只有 Base 进安装包**；其余只在 CDN（瘦包核心） |
| `CompressOption=LZ4` | 块压缩，按需解压 |
| `EncryptionServices=EncryptionNone` | 不加密（需加密则实现 `IDecryptionServices`） |
| `ClearBuildCacheFiles=false` | 保留缓存 → 增量构建提速 |
| `UseAssetDependencyDB=true` | 资源依赖关系 DB 加速依赖收集 |
| `EnableSharePackRule=true` | 多资源共同依赖的自动单独成包，兼容旧布局 |
| `MonoScriptsBundleName="unitymonos"` | MonoScript 独立成包（`GetMonoScriptsBundleName` `:343`） |
| `BuiltinShadersBundleName` | 内置 shader 独立成包，须与收集器命名一致（`:403`） |

---

## 3. 上传线上资源（CDN）

`CreateBundleInfo(outputPath, bundleVersion)`（`BundlePackTool.cs:409`）：
1. 建 `BundleRoot/`（先删后建），整目录拷成 `BundleRoot/{bundleVersion}/`。
2. 写四个描述文件给上传脚本/CI：

| 文件 | 内容 | 用途 |
|---|---|---|
| `json.txt` | `{ _id:"hunterstarwin", GameId:"epgame_{平台}", Version, BundleCode:bundleVersion }` | 上传元信息 |
| `application.txt` | `v{Application.version}` | 客户端版本 |
| `path.txt` | `/www/wwwroot/GameCDN/{平台}/EPGame/v{Application.version}/` | **目标服务器路径** |
| `bundleVersion.txt` | `{bundleVersion}` | 本次清单版本 |

平台判定：`UNITY_IOS`→`IOS`，`UNITY_ANDROID`→`Android`，其它→`StandaloneWindows64`。

上传后 CDN 结构对应运行时拉取的 `{CDN}/Android/Solitaire/v{大版本}/...`（含 `PackageManifest_DefaultPackage.{ver}.bytes/.hash`、`DefaultPackage.version`、各 `.bundle`）。

> **发布最后一步**：在版本服务后台把对应 key（`androidv{大版本}` / `iosv{大版本}`）的 `value` 设为新 `bundleVersion`，客户端启动时才会拉到新清单。

---

## 4. 启动流程（极详细）

### 4.1 总时序
```
ApplicationKernel.Awake()                          // 屏幕/单例/Tick
 → ApplicationKernel.Start()                        // SDKManager.Initlize + InitApplication
   → InitApplication()                              // DOTween/对象池/LoadingPanel/SDK
      → 创建 BootstrapPanel
         BootstrapPanel.Start():
           KickoffConcurrentInit() ──并发──> RunConcurrentInitAsync():
                                              ① ResVersionHelper.HandleForceUpdateVersion()
                                              ② ResManager.InitWeakOnlineAsync()
                                              ③ ApplicationKernel.PreloadHotfixAssetsAsync()
           ShowLoading() → BeforeInit()(隐私弹窗/SDK)
      → bootPanel.AfterInit()      // 等 SDK/隐私完成
      → bootPanel.WaitResInit()    // 等并发初始化链完成
      → uiRoot.Init()
      → StartHybridClr()           // 装配热更 dll → GameApp.StartUp
```

### 4.2 `ApplicationKernel.Awake()`（`:147`）
- 真机锁竖屏 `Screen.orientation = Portrait`、`runInBackground=true`、`fullScreen=true`。
- `DontDestroyOnLoad(gameObject)`。
- `TickRunner.Init()`（让加载管理器可运行）。
- **`Game.AddSingleton<ResManager>()`**（注册全局资源单例）。

### 4.3 `Start()` → `InitApplication()`（`:172` / `:181`）
1. `StartupProfiler.Begin()`（全程打点各阶段耗时）。
2. `TexturePackerManager.Init()`、`DOTween.Init()`（Linear / smoothDeltaTime）。
3. `Game.AddSingleton<ObjectPoolManager>()`。
4. 从 `Resources` 加载 `LoadingPanel`，`ShowLoading()`；其间 `SDKManager.InitSDK()/InitOther()`，再 `ShowLoading2()`，销毁 LoadingPanel。
5. 选 Bootstrap 变体（AB `art_ingame_1.14.11` → `GetUIType()`：0/1/2 → `BootstrapPanel`/`Edition2`/`Edition3`）。
6. 从 `Resources` 实例化 BootstrapPanel，挂到 `UIRoot`。
7. `await bootPanel.AfterInit()` → `await bootPanel.WaitResInit()`。
8. `uiRoot.Init()`；埋点 `ScrShow(AppStartScr/LoadScr)`、`FunnelEvent("res_init_success")`。
9. **`StartHybridClr()`**。

### 4.4 `BootstrapPanel`：并发初始化链
- `Start()`（`:60`）：`KickoffConcurrentInit()` + `ShowLoading()`（两者并行，用 Logo 展示空窗覆盖网络耗时）。
- `KickoffConcurrentInit()`（`:296`）：非编辑器才启动 `_concurrentInitTask = RunConcurrentInitAsync()`。
- **`RunConcurrentInitAsync()`（`:305`）串行三步**：
  ```csharp
  await ResVersionHelper.HandleForceUpdateVersion();                 // ① 强更版本号(≤1s/国内10s)
  bool ok = await ResManager.InitWeakOnlineAsync(进度回调, 版本回调); // ② YooAsset 初始化 + Base 下载
  if (!ok) return false;
  await ApplicationKernel.PreloadHotfixAssetsAsync();                // ③ 预读热更 dll + 注册 AOT 元数据
  return true;
  ```
  串行（而非并发两网络任务）的原因：让 YooAsset 用到①拿到的最新强更 bundle 版本号。
- `BeforeInit()`（`:143`）：处理隐私政策弹窗（`CheckPrivacyUiRequired`），同意后 `_privacy=true`，`FunnelEvent("sdk_init_success")`，`SDKInitialized=true`。**注释说明"隐私弹窗前热更合规，允许直接联网"**。

### 4.5 进度条逻辑（视觉与主流程解耦）
- `ResInitProgressCap = 0.99f`（`:325`）：资源阶段最多走到 99%。
- `ResManagerUpdateProgress(p)`（`:327`）：`_maxProgress = Clamp01(p) * 0.99`。
- `Update()`（`:242`）：`_start && _privacy` 后，`_currentProgress += 0.03f` 逼近 `_maxProgress`；到 1 触发 `_tcs`。
- `WaitResInit()`（`:267`）：编辑器走 `InitializeEditorYooAsset()`；真机 `await _concurrentInitTask`，失败则显示 `NetWorkError` 并死循环等待。
- `CompleteProgressAndWait()`（`:337`）：进 Home 阶段把 `_maxProgress=1`，等进度条视觉走满（由 `HomePanel.WaitBgChangeFinish` 调用）。
- 另：`GetLoadingTip()` 按本地时间(Morning/Afternoon/Night)+语言随机展示励志 Tips。

---

## 5. YooAsset 初始化（三种 PlayMode）+ 版本/清单更新

### 5.1 三种模式
| 模式 | 方法 | FileSystem | 用途 |
|---|---|---|---|
| Editor 模拟 | `InitializeEditorYooAsset()` `:123` | `EditorFileSystem`（读 `Bundles/{平台}/DefaultPackage/Simulate`） | 编辑器免打包 |
| 单机离线 | `OfflinePlayMode()` `:194` | `BuildinFileSystem` | 纯内置包 |
| 在线热更 | `InitWeakOnlineAsync()` `:259` / `InitOnlineAsync()` `:378` | Buildin + Cache(远端) | 正式线上 |

编辑器模式：若 `Bundles/{平台}/DefaultPackage/Simulate` 不存在则回退 `EditorSimulateModeHelper.SimulateBuild()` 现场生成（`:139-145`）。

### 5.2 在线初始化标准三步（`InitWeakOnlineAsync`）
```csharp
// ── 创建包 ──
YooAssets.Initialize();
package = YooAssets.TryGetPackage("DefaultPackage") ?? YooAssets.CreatePackage("DefaultPackage");
YooAssets.SetDefaultPackage(package);

// ── 文件系统参数 ──
var buildinFSP = FileSystemParameters.CreateDefaultBuildinFileSystemParameters();
buildinFSP.AddParameter(COPY_BUILDIN_PACKAGE_MANIFEST, true);   // 开机拷内置清单进沙盒
var cacheFSP   = FileSystemParameters.CreateDefaultCacheFileSystemParameters(
                    new RemoteServices(cdnUrl, backCDNUrl));
cacheFSP.AddParameter(INSTALL_CLEAR_MODE, EOverwriteInstallClearMode.None); // 覆盖安装不清缓存

var createParameters = new HostPlayModeParameters {
    BuildinFileSystemParameters = buildinFSP,
    CacheFileSystemParameters   = cacheFSP,
};

// ① 初始化
await package.InitializeAsync(createParameters);
// ② 取最终清单版本
string version = await GetFinallyVersionAsync();   // 内置版本 vs 缓存版本取大
versionCallback?.Invoke(version);
// ③ 更新清单
await package.UpdatePackageManifestAsync(version);
// ④ 下载 Base（见第6节）
var downloader = package.CreateResourceDownloader("Base", 5, 2);
```

`RemoteServices`（`ResManager.cs:37`）实现 `IRemoteServices`：
```csharp
GetRemoteMainURL(fileName)     => $"{cdnUrl}/{fileName}";
GetRemoteFallbackURL(fileName) => $"{backCDNUrl}/{fileName}";
```
CDN 地址用 `GetHotFixBigVersion()` 拼：`{CDN}/Android/Solitaire/v2.0`。

### 5.3 清单版本来源
**弱网 `GetFinallyVersionAsync()`（`:574`）**：
```csharp
builtin = await GetBundleVersionAsnyc();        // 读 StreamingAssets/yoo/DefaultPackage/DefaultPackage.version
last    = ResVersionHelper.GetCurrentVersion(); // PlayerPrefs "bundleVersion"
// 去掉 '.' 转 long 比较，取较大者；解析失败则退回另一个
return max(builtin, last);
```
- `GetBundleVersionAsnyc()`（`:538`）：iOS 直接 `File.ReadAllText`，Android/编辑器用 `UnityWebRequest` 读 StreamingAssets。

**强网 `InitOnlineAsync()`**：直接请求版本服务：
```
GET {GetURL()}/v1/api/version?version=androidv{大版本}
返回 { value, state, message }，用 value 当清单版本
```

### 5.4 强更版本号 `HandleForceUpdateVersion()`（`ResVersionHelper.cs:14`）
- 启动链第一步，与 1 秒超时竞速（`Delay1Second`：`ChineseSimplified` 为 10 秒）。
- 请求 `?version=force_androidv{大版本}` 拿 `value`。
- 拿到且格式合法（`IsValidVersion`）且大于本地（`CompareVersion`>0）→ `SetCurrentVersion`（写 PlayerPrefs）。下次启动 `GetFinallyVersionAsync` 即用它。
- 超时/失败 → 忽略，不卡启动。

### 5.5 版本号工具
- `CompareVersion(v1,v2,out result)`（`:151`）：按 `.` 分段逐段比 long，段数不足补 0。
- `IsValidVersion(v)`（`:219`）：仅数字与 `.`，不能首尾/连续 `.`，每段非负整数。
- `IsVersionGreater` / `IsVersionGreaterOrEqual`（`:285`/`:298`）。

---

## 6. 下载逻辑（四个层次）

### 6.1 启动必下：Base 标签（阻塞进度条）
`InitWeakOnlineAsync` 尾部（`:349`）：
```csharp
var downloader = package.CreateResourceDownloader("Base", 5, 2);   // 5并发, 失败重试2
if (downloader.TotalDownloadCount > 0) {
    downloader.DownloadFinishCallback += _ => downTask.TrySetResult();
    downloader.DownloadUpdateCallback += d => progressCallback(d.Progress);  // 驱动进度条
    downloader.BeginDownload();
    await downTask.Task;
    return downloader.Status == EOperationStatus.Succeed;
}
```

### 6.2 静默整包更新：`PreDownloadMgr.HandleVersion()`（`:146`）
首页后台跑。请求版本服务拿 `NewVersion`，若 `> CurrentVersion`：
```csharp
var op = package.PreDownloadContentAsync(NewVersion);   // 预下"另一个版本"内容,不影响当前对局
await op.Task;
var dl = op.CreateResourceDownloader("Base", 5, 3);
dl.BeginDownload(); await dl.Task;
if (dl.Status==Succeed) ResVersionHelper.SetCurrentVersion(NewVersion);   // 下次冷启动切换
```
判断逻辑：`IsVersionGreaterOrEqual(Current, New)` 为真则不更新（线上≤本地）。

### 6.3 关卡资源分批：`PreDownloadMgr.RequestLevelsOnline()`（`:88`）
等 `DataManager.UserData.LevelData` 就绪后，按"每 30 关一文件夹"`Level_{a}_{b}` 优先级下载：
1. **当前关所在文件夹**：`package.GetAssetInfos("Level")` 过滤含 `currentLevelFolder` 路径的资源 → `DownLoadRes(locations)`。
2. **每日挑战**：`DownLoadByTags("DailyChallenge")`。⚠️ 见 §12.3：该标签收集器里不存在，当前为空操作。
3. **剩余全部关卡**：`DownLoadByTags("Level")`（已下的自动跳过），完成置 `isLevelPreloadOver=true`。

`GetLevelFolderName(level)`（`:77`）：`folderIndex=(level-1)/30`，返回 `Level_{start}_{end}`。

### 6.4 运行时按需 + 渐进式（占位图）
**`SceneryBgLoader`（场景大图，每张 2-3MB，`Level;TileBigBg`，PackSeparately）**：
- `IsLocalReady(res)`（`:128`）→ `!package.IsNeedDownloadFromRemote()`，UI 据此决定是否省过渡。
- `LoadAsync(res)`（`:140`）→ `LoadSpriteWithDownloadAsync`：本地有直接 `LoadSpriteAsync`；没有先 `EnsureDownloaded` 再加载。
- **同名请求去重 `EnsureDownloaded`（`:242`）**：`InFlightDownloads: Dictionary<assetPath, DownloadEntry>`；在途则共享同一个 `System.Threading.Tasks.TaskCompletionSource<bool>`（可被多次 await，UniTaskCompletionSource 只能 await 一次会抛异常）；完成后从字典移除。
- `DoDownload`（`:286`）：`ResManager.DownLoadRes([assetPath], 4)` 起下载，await `DownloadFinishCallback`。
- 编辑器 `EditorSimulateRemote`（`:64`）可强制走下载分支 + `UniTask.Delay` 模拟网络，验证"占位→真图"切换。

**`SpriteProgressiveLoader`（渐进式：低清→高清）**：
- `LoadSpriteProgressiveAsync`（`:27`）：高清在本地 → 直接加载；否则**先加载低清占位**（`DeriveLowResPath`：文件名插 `_low`，如 `banner.png`→`banner_low.png`，低清是 `Base` 随包），回调显示，再 `EnsureGroupDownloaded(groupName)` 下高清，完成后回调替换。
- **按组去重 `EnsureGroupDownloaded`（`:73`）**：同 `groupName` 并发共享一个 Task；`groupName` 默认取当前关 30 关组 `WorldLevel_{a}_{b}`（`GetLevelFolderName` `:173`）→ `DownLoadByTags(groupName)`。
- `LoadInto(UGUIObject, ...)`（`:134`）：下载期间 target 被 Destroy 或路径已切换则丢弃回调（`target.currAssetPath != onlinePath`）。

### 6.5 下载封装总表（`ResManager`）
| 方法 | 位置 | 说明 |
|---|---|---|
| `Download(tags, 4回调)` | `:665` | 全标签下载（8 并发 / 重试 3 / 超时 60） |
| `DownLoadByTags(tag, max=8, retry=2)` | `:1134` | `YooAssets.CreateResourceDownloader(tag)` + 立即 `BeginDownload()` |
| `DownLoadRes(locations, max=8, retry=2)` | `:1155` | 补 `Assets/Res/` 前缀 → `YooAssets.CreateBundleDownloader` + `BeginDownload()` |
| `PreDownLoadByVersion(version)` | `:1185` | `package.PreDownloadContentAsync(version)` |
| `IsNeedDownloadFromRemote(loc)` | `:1129` | `package.IsNeedDownloadFromRemote("Assets/Res/"+loc)` |
| `UpdatePackageManifest(ver, progress)` | `:648` | 带进度轮询的清单更新（超时 120s） |

---

## 7. 覆盖安装时的清单/缓存清理

本项目配置：内置 FS `COPY_BUILDIN_PACKAGE_MANIFEST=true`，缓存 FS `INSTALL_CLEAR_MODE=None`。

### 7.1 内置清单拷贝（`DBFSInitializeOperation.cs`）
`COPY_BUILDIN_PACKAGE_MANIFEST=true` 时初始化依次：
```
LoadBuildinPackageVersion   // 读内置包版本(StreamingAssets DefaultPackage.version)
→ CopyBuildinPackageHash     // 内置 .hash 拷进沙盒
→ CopyBuildinPackageManifest // 内置 manifest 拷进沙盒
→ InitUnpackFileSystem
```
目的：让新 APK 自带的内置清单在沙盒可用，作为候选版本。

### 7.2 覆盖安装检测（`DCFSInitializeOperation.cs:41` + `ApplicationFootPrint.cs`）
缓存 FS 第一步 `CheckAppFootPrint`：
```csharp
appFootPrint.Load(packageName);
if (appFootPrint.IsDirty()) {              // 水印变化=覆盖安装后首次打开
    switch (InstallClearMode) {
        case None:                  /* 不处理 */ break;          // 本项目
        case ClearAllCacheFiles:    DeleteAllBundleFiles()+DeleteAllManifestFiles(); break;
        case ClearAllBundleFiles:   DeleteAllBundleFiles();   break;
        case ClearAllManifestFiles: DeleteAllManifestFiles(); break;
    }
    appFootPrint.Coverage(packageName);    // 刷新水印
}
→ SearchCacheFiles → VerifyCacheFiles → CreateDownloadCenter
```
**水印 `IsDirty()`**：真机比对沙盒里存的 `Application.buildGUID`（**每次出包都变 → 覆盖安装必 dirty**）；编辑器比对 `Application.version`。

`EOverwriteInstallClearMode`（`EOverwriteInstallClearMode.cs`）：
| 值 | 行为 |
|---|---|
| `None`（本项目） | 不清任何缓存 |
| `ClearAllCacheFiles` | 清资源 + 清单 |
| `ClearAllBundleFiles` | 只清资源 |
| `ClearAllManifestFiles` | 只清清单 |

### 7.3 为何选 None
配合 `GetFinallyVersionAsync()`（内置版本 vs 缓存版本取大），覆盖安装后**保留沙盒里已静默更新下载的更高版本资源**，不全量重下。安全前提是 `BundleName_HashName` 命名——内容变文件名变，新旧不冲突，老缓存不会污染新版本。

---

## 8. 加载 / 卸载 API

全部走 `ResManager.Instance`，传**文件名**即可，`GetRealPath()`（`:1072`）自动补 `Assets/Res/`（已 `Assets` 开头不补）。

| 需求 | 同步 | 异步 |
|---|---|---|
| 通用资源 | `LoadAsset<T>` `:1091`（`package.LoadAssetSync`） | `LoadAssetAsync<T>` `:980`（`package.LoadAssetAsync`） |
| Prefab | `LoadPrefab` `:711` | `LoadPrefabAsync` `:716` |
| 图集精灵 | `LoadSpriteInAtlas(atlas,sprite)` `:765` | `LoadSpriteInAtlasAsync` `:785` |
| Sprite | `LoadSprite` `:884` | `LoadSpriteAsync` `:890` |
| Texture2D | `LoadTexture2D` `:815` | `LoadTexture2DAsync` `:804` |
| AnimationClip | `LoadAnimationClip` `:864` | `LoadAnimationClipAsync` `:858` |
| 场景 | — | `LoadScene(name,mode)` `:902` |
| 整目录 | `LoadAllAssets` `:844` | `LoadAllAssetsAsync<T>` `:830`（AOT dll 用） |
| 原始文件 | `LoadRawFile` `:974` | `LoadRawFileAsync` `:965` |

- `LoadScene`（`:902`）：编辑器 `EditorSceneManager.LoadSceneInPlayMode`，真机 `package.LoadSceneAsync`。
- `LoadSpriteInAtlas`（`:765`）：加载 `SpriteAtlas` 再 `GetSprite(name)`（自动去 `.png` 后缀）。
- 卸载：`UnloadAssetBundle(path)` `:1053`、整体 `UnloadUnusedAssetsAsync()` `:1083`（见第 11 节队列细节）。

---

## 9. HybridCLR 装配（与 YooAsset 衔接）

### 9.1 预热 `PreloadHotfixAssetsAsync()`（`ApplicationKernel.cs:83`）
由 `RunConcurrentInitAsync` 在 YooAsset 初始化成功后调用，用进度条动画期间空闲覆盖 IO：
```csharp
#if UNITY_EDITOR
    _hotfixPreloaded = true; return;          // 编辑器走 AppDomain，无需预热
#else
    bool loadPdb = SystemInfo.systemMemorySize >= 15000;   // 仅 ≥15GB 内存机型加载 pdb
    var dllTask = LoadAssetAsync<TextAsset>("HotFixDlls/Scripts.dll.bytes");
    var pdbTask = loadPdb ? LoadAssetAsync<TextAsset>("HotFixDlls/Scripts.pdb.bytes")
                          : UniTask.FromResult<TextAsset>(null);
  #if DEV_BUILD
    string aotdllPath = "Assets/Res/DevelopAotDlls/mscorlib.dll.bytes";
  #else
    string aotdllPath = "Assets/Res/ReleaseAotDlls/mscorlib.dll.bytes";
  #endif
    var aotdllTask = LoadAllAssetsAsync(aotdllPath);       // 整目录一次拿全部 AOT dll
    var (aotdlls, dllAsset, pdbAsset) = await UniTask.WhenAll(aotdllTask, dllTask, pdbTask);
    _AotDlls = aotdlls;
    _hotfixDllBytes = dllAsset?.bytes;
    _hotfixPdbBytes = (loadPdb && pdbAsset!=null) ? pdbAsset.bytes : null;
    _hotfixPreloaded = true;
#endif
```
注释要点：用同步 `LoadMetadataForAOTAssembly` 而非异步，是因为异步 `LoadAllAssetsAsync` 返回集合语义曾导致 UniTask 泛型 `TrySetResult` 找不到 AOT metadata；预热失败会直接 NRE（已无 fallback）。

### 9.2 装配 `StartHybridClr()`（`:31`）
```csharp
TimerManager.Init(); Game.AddSingleton<GameContainer>();
if (PlatformUtil.IsRunInEditor())
    gameAss = AppDomain.CurrentDomain.GetAssemblies().First(a => a.GetName().Name=="Scripts");
else {
    LoadMetadataForAOTAssembly();                 // 注册 AOT 元数据(同步)
    gameAss = _hotfixPdbBytes != null
        ? Assembly.Load(_hotfixDllBytes, _hotfixPdbBytes)
        : Assembly.Load(_hotfixDllBytes);
    _hotfixDllBytes = _hotfixPdbBytes = null;     // 尽快 GC ~9MB
}
var types = AssemblyHelper.GetAssemblyTypes(typeof(ApplicationKernel).Assembly, gameAss);
GameContainer.Instance.Add(types);
// 反射调用热更入口
var appType = gameAss.GetType("GameApp");
appType.GetMethod("StartUp").Invoke(null, null);  // → GameApp.StartUp()
```

### 9.3 AOT 元数据 `LoadMetadataForAOTAssembly()`（`:126`）
```csharp
for (int i=0; i<_AotDlls.Count; i++) {
    byte[] bytes = (_AotDlls[i] as TextAsset).bytes;
    RuntimeApi.LoadMetadataForAOTAssembly(bytes, HomologousImageMode.SuperSet);
}
```
作用：为 AOT 程序集补原始 metadata；AOT 泛型函数无 native 实现时自动转解释执行。

**资源路径约定**：
- 热更 dll：`Assets/Res/HotFixDlls/Scripts.dll.bytes`、`Scripts.pdb.bytes`
- AOT dll：`Assets/Res/ReleaseAotDlls/*.dll.bytes`（发布）/ `DevelopAotDlls/*.dll.bytes`（开发）
- 三者均在收集器标 `Base` → Base 下载阶段已确保本地存在。

---

## 10. GameApp 入口

`gameAss.GetType("GameApp").GetMethod("StartUp").Invoke(null,null)` 进入热更层 `GameApp.StartUp()`（`Scripts/GameApp.cs`）：注册全局 `Singleton`（`Game.AddSingleton<T>()`，如 UIManager/DataManager/TableManager/ABTestMgr/PreDownloadMgr 等），`AsyncInitialize()` 异步初始化各 Manager，最终进入 Home。局内单例由各 `GameManager.CreateManagers()` 创建（见项目规则）。

---

## 11. 引用计数机制（两级 + 业务一层）

### 11.1 第一级：Provider（资源对象级，`ProviderOperation.cs`）
- 一个 `Provider` ↔ 一个 `AssetPath`。`RefCount`（`:63`）= 持有它的 **Handle 数**。
- `CreateHandle()`→`AddHandle()`（`:247`，`RefCount++`）；`handle.Release()`→`RemoveHandle()`（`:267`，`RefCount--`）。
- **同资源复用同 Provider**：`ResourceManager.LoadAssetAsync`（`:179`）用 `providerGUID="LoadAssetAsync"+GUID` 查找复用 → 加载 N 次 = 1 Provider + N Handle。
- 创建 Provider 时（`:107`）对**主包+依赖包**各 `bundleLoader.Reference()`；`DestroyProvider()`（`:205`）各 `Release()`。
- `CanDestroyProvider()`（`:227`）：`RefCount<=0`（开 `UseWeakReferenceHandle` 时先清理弱引用）。

### 11.2 第二级：BundleLoader（资源包级，`LoadBundleFileOperation.cs`）
- 一个 `BundleLoader` ↔ 一个 AB 文件。`RefCount`（`:36`）= 引用它的 **Provider 数**。
- `CanDestroyLoader()`（`:188`）需同时：
  1. `CanReleasableLoader()`（`:216`）：不在加载中 **且** `RefCount<=0`；
  2. **引用链上的包全部已销毁**（遍历 `LoadBundleInfo.Bundle.ReferenceBundleIDs` 逐个 `CheckBundleDestroyed`，`:196-207`）——**互相引用的包卸不掉**。
- `DestroyLoader()`（`:163`）：置 `IsDestroyed`，加载中禁止销毁（抛异常），`RefCount>0` 禁止销毁，`Result.UnloadBundleFile()` **真正卸载 AB 内存**。

### 11.3 卸载入口 `ResourceManager.TryUnloadUnusedAsset`（`:69`）
```
循环 loopCount 次:
  主包 mainLoader.TryDestroyProviders()      // 销毁 RefCount<=0 的 Provider → 给 bundle Release
  if mainLoader.CanDestroyLoader(): DestroyLoader() + LoaderDic.Remove
  foreach 依赖包 dependID:
    if dependLoader.CanDestroyLoader(): DestroyLoader() + LoaderDic.Remove
```
`TryDestroyProviders`（`LoadBundleFileOperation.cs:240`）遍历 `_providers`，对 `CanDestroyProvider()` 为真者 `DestroyProvider()` 并移除。

### 11.4 第三级：ResManager 加载队列（项目自封装）
`loadedQueue: Dictionary<string, Queue<AssetHandle>>`（`:64`）：
- 每次 `LoadAsset*` 把返回的 `AssetHandle` **入队**（如 `:990`）。
- `UnloadAssetBundle(path)`（`:1053`）：队列为空打 WARNING return；否则**出队一个** `handle.Release()`，再 `package.TryUnloadUnusedAsset(path)`。

> ⚠️ 业务"一次加载 ↔ 一次卸载"必须配对：
> - 少卸载 → Handle 滞留、Provider RefCount 不归零 → Bundle 常驻内存（泄漏）。
> - 多卸载 → 队列空时安全 return，不误伤别人 Handle，但计数会错乱。
> - `loadedHandlers` 字段（`:62`）当前未参与计数，真正生效的是 `loadedQueue`。

---

## 12. 当前项目打包策略详细分析

收集器 **130+ 个 Group**，用 **Tag 划分随包/按需**，用 **PackRule 控制粒度**。

### 12.1 随包 vs 按需（Tag 边界）
| 类别 | Group | Tag | 策略 |
|---|---|---|---|
| 框架/通用 | AotDlls、Hotfix、Atlas、Audio、Config、UI、Scene、Material、ThemeBG | `Base` | 全部随包 |
| **前 120 关** | `WorldLevel_1_30` ~ `WorldLevel_91_120` | `Base` | **随包**，新用户开局即玩 |
| **121 关以后** | `WorldLevel_121_150` ~ `WorldLevel_3000`（每 30 关一组） | `Level` | **CDN 按需下载** |
| 主题大图(高清) | TileBigBg、ThemeBigBg、ThemeBigBgUp、ThemeBGBanner/Card/InGame | `Level`(+细分tag) | 按需下载 |
| 低清占位 | `Level_Low`、`TiltBigBg_Low`、`ThemeBgLow`、`TileBgCard` | `Base` | **随包做占位图** |

### 12.2 解读
- **120 关边界**：包体大小 vs 首玩体验的平衡点；后续关卡边玩边由 `PreDownloadMgr` 静默补齐（与 `LevelsPerFolder=30` 严格对应）。
- **高低清分离**：高清 `Level`（按需）+ 低清 `Base`（随包）→ 慢网/未下载时用低清占位，体验不断档（`SpriteProgressiveLoader` / `SceneryBgLoader`）。
- **UI 用 `PackSeparately`**：面板粒度独立成包，单面板更新/卸载不波及其它，配合引用计数精确释放。
- **大图 `PackSeparately`**：每张 2-3MB 独立 bundle，用哪张下哪张，避免整组下载。

### 12.3 已发现的问题点
- **`DailyChallenge` 标签在收集器中不存在**：`PreDownloadMgr.RequestLevelsOnline` 的 `DownLoadByTags("DailyChallenge")`（`PreDownloadMgr.cs:126`）当前匹配 0 资源，是**空操作**。每日挑战资源若需独立预下，应给对应 Group 补 `DailyChallenge` 标签；否则只靠 `Level` 那批兜底下载。
- `WorldLevel_NoUse`（`Level`）等历史遗留组建议清理，避免清单膨胀。
- `AddressByFileName` + `LocationToLower=0` → **文件名必须全局唯一且大小写正确**，否则寻址失败/冲突。

---

## 13. Manifest 如何记录资源

清单类 `PackageManifest`（`PackageManifest.cs`），产物 `PackageManifest_DefaultPackage.{ver}.bytes`（二进制）+ `.hash`（校验）+ `DefaultPackage.version`（版本文本）。

### 13.1 清单头部元信息
`FileVersion / EnableAddressable / LocationToLower / IncludeAssetGUID / OutputNameStyle / BuildBundleType / BuildPipeline / PackageName / PackageVersion / PackageNote`。

### 13.2 两张核心列表
**① `AssetList: List<PackageAsset>`**（业务可寻址的资源）
| 字段 | 说明 |
|---|---|
| `Address` | 可寻址地址（本项目=文件名） |
| `AssetPath` | 完整路径（如 `Assets/Res/UI/xxx.prefab`） |
| `AssetGUID` | GUID（`IncludeAssetGUID` 默认关则为空） |
| `AssetTags` | 标签数组（`HasTag` 用于下载筛选） |
| `BundleID` | **所属包**在 BundleList 的索引 |
| `DependBundleIDs` | **该资源依赖的所有包**索引（框架层查询结果） |

**② `BundleList: List<PackageBundle>`**（真实 AB 文件）
| 字段 | 说明 |
|---|---|
| `BundleName` | 包名 |
| `FileHash`（=`BundleGUID`） | 文件哈希，**内容寻址/增量更新依据** |
| `FileCRC` / `UnityCRC` | 校验码 |
| `FileSize` | 字节数（下载进度/总量） |
| `Encrypted` | 是否加密（本项目 false） |
| `Tags` | 包级标签 |
| `DependBundleIDs` | 该包依赖的包（引擎层查询结果） |
| `FileName` | `InitBundle` 里由 `OutputNameStyle+BundleName+FileHash` 生成 |
| `IncludeMainAssets`（NonSerialized） | 该包含的主资源列表（运行时回填） |
| `ReferenceBundleIDs`（NonSerialized） | **谁引用了我**（运行时回填，卸载判定用） |

### 13.3 运行时索引与依赖图 `Initialize()`（`PackageManifest.cs:120`）
1. **回填主资源到包**：遍历 `AssetList`，把 `PackageAsset` 塞进 `BundleList[BundleID].IncludeMainAssets`。
2. **构建反向依赖图**：遍历每个包的 `DependBundleIDs`，对被依赖包 `AddReferenceBundleID(index)` → 填 `ReferenceBundleIDs`（第 11.2 节"互相引用不能卸"的数据源）。
3. 建查询字典（NonSerialized，不进文件）：
   - `AssetDic`：`AssetPath → PackageAsset`
   - `AssetPathMapping1`：`Location → AssetPath`
   - `AssetPathMapping2`：`AssetGUID → AssetPath`
   - `BundleDic1/2/3`：`BundleName / FileName / BundleGUID → PackageBundle`

### 13.4 一次加载的查表链路
```
LoadAsset("xxx.prefab")
 → GetRealPath → "Assets/Res/.../xxx.prefab"
 → ConvertLocationToAssetInfo: AssetPathMapping1[loc] → AssetPath → AssetDic[AssetPath] → PackageAsset
 → GetMainPackageBundle(asset.BundleID)        // 主包
 + GetAssetAllDependencies(asset)              // 依赖包(asset.DependBundleIDs)
 → 各包 BundleLoader 加载并 Reference() → AssetBundle.LoadAsset → AssetHandle
```
按标签下载：`GetAssetInfosByTags(tags)` 遍历 `AssetList` 用 `HasTag` 过滤 → downloader。

### 13.5 版本与增量更新关系
- 清单文件名带 `{version}`，`UpdatePackageManifestAsync(version)` = 切到该版本清单。
- 包 `FileName` 含 `FileHash`：某包内容变 → hash 变 → 文件名变 → 下载器按 FileName/Hash 对比本地缓存，只下变化包，未变跳过 → **天然增量更新**。
- 这也是覆盖安装 `INSTALL_CLEAR_MODE=None` 能安全保留旧缓存的根本原因（hash 命名，新旧不互相覆盖）。

---

## 14. 全链路总览

```
[编译] BuildAssembliesHelper.BuildGameProj → Scripts.dll.bytes/pdb.bytes 落 Res/HotFixDlls
       HybridCLREditor.CopyAotDll → AOT dll 落 Res/Release(Develop)AotDlls
[打包] 收集器按 Group/Tag(Base/Level/...) 分包 → SBP+LZ4 增量构建
       BuildinFileCopyParams="Base" 只把 Base 拷进 StreamingAssets
       CreateBundleInfo → BundleRoot/{bundleVer} + path.txt/json.txt 等
[上传] BundleRoot 上传 CDN /{平台}/Solitaire/v{大版本}/ → 版本服务登记 bundleVer
[启动] Awake(AddSingleton<ResManager>) → InitApplication(LoadingPanel/SDK) → BootstrapPanel:
        ① HandleForceUpdateVersion(≤1s) ② InitWeakOnlineAsync ③ PreloadHotfixAssetsAsync
        InitWeakOnlineAsync: Initialize/CreatePackage → InitializeAsync(HostPlayMode,
          COPY_BUILDIN_MANIFEST=true, INSTALL_CLEAR=None) → 清单版本(内置vs缓存取大)
          → UpdatePackageManifestAsync → 下载 Base 标签(驱动进度条)
        → StartHybridClr: LoadMetadataForAOTAssembly + Assembly.Load(dll,pdb) → GameApp.StartUp
[运行] 首页后台: PreDownloadMgr 静默整包预更(下次启动切换) + 关卡按文件夹/标签分批下
        渐进式: 低清(Base随包)占位 → 高清(Level按需)下完替换; 同名/同组下载去重
[加载] ResManager.LoadXxx(文件名) → Provider(RefCount=Handle数) + BundleLoader(RefCount=Provider数)
        + loadedQueue 入队; UnloadAssetBundle 出队 Release → TryUnloadUnusedAsset
[覆盖安装] buildGUID 变 → 水印 dirty → InstallClearMode=None 不清缓存 → 保留已下高版本资源
```