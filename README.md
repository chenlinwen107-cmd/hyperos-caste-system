# HyperOS 种姓制度验尸报告

> 文件在包里，应用在请求，转场在跑，就是不许播。
> 不是带不动，是不许动。

设备：REDMI Note 15（kunzite，骁龙 6 Gen 3 / Adreno 710，8GB+128GB），HyperOS 4.0.2.0。

## 一、死药丸：超级岛的波形不动

先说准：岛的展开/收起转场动画是有的，不动的是音乐波形这类 Lottie 动画。日志实锤：

- 音乐 tickerData 明确要求右侧 `pic=musicWave`、`autoplay=true`；
- 岛展开/收起转场正常运行（`noAnim=false`、`ANIM_START/FINISH` 齐全）；
- 但 `LottieProgressSyncHelper` 只出现 `pauseForIslandAnim: reset invisible lottie_island_big_island`，之后无恢复/播放记录。

即：应用要求播放、转场在跑、波形 Lottie 视图被置不可见后未见恢复。

### 动画文件就在包里

对 `miui.systemui.plugin`（25MB，3768 个文件）做全身检查：

- 包内 47 个 Lottie json 中有 `res/ElL.json`，内部名 **Export_music**，60fps、50 帧、84KB——音乐波形动画本体，文件名被混淆；
- 还有 `res/nZW.json`，内部名 **Export_music_pause**，1 帧——暂停态静态波形；
- `classes2.dex` 含 `musicWave`、`musicPause`、`LottieProgressSyncHelper`，以及 `sHomeSupportedDynamicIslandForHigh` / `sHomeSupportedDynamicIslandForMiddle`——岛的支持程度分高/中档。

第三方 iOS 风格主题自带的灵动岛，在同一台骁龙 6 Gen 3 上展开/收起/波形动画流畅。

### 最硬的证据：代码里写死了禁用条件

插件 `classes2.dex` 的 `miui.systemui.util.CommonUtils` 中有三个字段：`NOT_SUPPORT_LOTTIE`、`isMidLowLevel`、`isLowLevel`。反编译核对显示其关系为：

```
NOT_SUPPORT_LOTTIE = isMidLowLevel || isLowLevel
（计算力等级 2 或 1 → 禁用 Lottie）
本机 persist.sys.computility cpulevel=2, gpulevel=2
```

即等级 2 就已经落入禁用区间。这让“不是带不动，是不许动”从吐槽变成有代码依据的结论——不过严格说，“带得动”仍是推断：我们没能强行打开它实测，依据是主题岛在同机流畅运行、且动画文件本身只是 50 帧的五根柱子。

## 二、灰墙：控制中心没有模糊

默认主题下控制中心与通知栏是整面均匀中灰，壁纸透不过来；深色模式无变化。日志显示：

- `BlurController` 正常运行，模糊比例动画 0→1.0；
- 但 `NPVCInjector: handleStretchState mBgBlurRadius=0`——实际模糊半径被强制为 0。

材质属性（`persist.sys.background_blur_supported` 等）全为空；旧无 root 后门已封死（transaction 21 返回 `Not a data message`，transaction 14 返回 `Command not allowed for shell user`，直接 setprop 失败）。

柔光玻璃官方支持名单含小米 13/14/15/17、MIX、Civi 5 Pro、Redmi K70–K100 Pro 等，**Redmi Note 系列不在名单**。基础半透明模糊是十几年前的技术，Adreno 710 绰绰有余；不给降级版，直接铺灰。

## 三、尺子换了：computility V2 降级

```
[persist.sys.computility.cpulevel]: [2]
[persist.sys.computility.gpulevel]: [2]
[persist.sys.computility.version]: [2025]
[persist.sys.computilityV2.cpulevel]: [1]
[persist.sys.computilityV2.devicelevel]: [1]
[persist.sys.computilityV2.gpulevel]: [1]
[persist.sys.computilityV2.version]: [2026]
```

两把尺子刻度不同，不能直接比大小：代码里 V1 的 CPU/GPU 档范围是 1–6，V2 是 1–4。而且岛插件看的是 V1 的 2——正好落入上面 `NOT_SUPPORT_LOTTIE` 的禁用区间。SystemUI 日志反复 `getComputilityLevelV2(): 1`，说明 V2 也在被查，但波形禁用这一刀是 V1 的 2 砍的。

shell `setprop` 改这些属性返回 `Failed to set property`；是否 SELinux 拦截未查 `dmesg` 核实，不下定论。

`MiuiBooster.jar`（77KB）里有两套东西，别混：`DeviceLevelUtils` 管 `deviceLevelList`，含白名单机制（`white_list_device_level`、`Cannot find the device in the whiteList!`）；控制波形的 `ComputilityLevelUtils` 读的是 `persist.sys.computility.*` 属性。这些 persist 值最初由谁写入，我们没查到——只确认 shell 改不了、岛按它禁用 Lottie。

`settings system deviceLevelList` 原值 `v:1,c:1,g:1`，改成 `v:1,c:3,g:3` 重启后岛动画未恢复，后已写回原值。它只是镜像，源头在白名单与 persist 属性。

## 四、其他被砍的

- **堆叠后台**：设置里只有纵向/横向排布。写 `settings put global task_stack_view_layout_style -1`（Shizuku rish）后夺回，动画流畅——代码在，入口藏。
- **横屏旋转动画**：三项动画缩放均为 1.0，日志中 `onRotationAnimationStart` 与 `onRotationAnimationFinished` 仅隔约 15ms——回调在，效果被压没。
- **小组件堆叠**：HyperOS 4 官方功能，本机桌面 8.01.02.9262 叠不上；旗舰亦有同症状，尚不能定性为机型门控，记录在此，不冤枉人。

## 五、结论

这不是性能优化，是产品分层：

1. 出生定档：等级由系统预置属性决定，用户改不了（shell setprop 失败）；
2. 禁用写死在代码里：`NOT_SUPPORT_LOTTIE = isMidLowLevel || isLowLevel`，等级 2 即禁用；
3. 贵族特权要看得见：玻璃、岛动画、堆叠后台都是发布会截图里能一眼分出档次的东西，所以必须砍；
4. 贫民不许自救：setprop 失败，settings 有合法性校验，入口藏起来。

动画不是给芯片看的，是给价位段看的。

避雷清单：小米 🚫 勿购。

---

*2026-12-23 验尸记录。证据来自本机日志、APK 静态检查与属性实测；未 root，未刷机，未改系统分区。*
