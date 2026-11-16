## 0.2.0

- Android 开屏新增 SDK 加载成功事件，保留原有渲染就绪和曝光事件。
- Android 开屏错误新增可选 failureSource，用于区分 SDK 与插件本地失败。

- 新增 HarmonyOS 初始化、开屏、插屏缓存/就绪检查/展示与统一事件通道。
- 直接接入穿山甲 OHOS SDK 7.6.4，保留 Debug 测试助手，不使用 FlutterAdsCore。
- 增加 OHOS 超时、Ability 分离、迟到回调隔离与生命周期测试。

## 0.1.0

- Android 原生 SDK 初始化及可选隐私配置。
- 开屏加载、展示和曝光期限控制。
- 插屏广告缓存，支持独立加载、就绪检查、展示和释放。
- 统一可取消订阅的事件流；Activity 分离清理和迟到回调隔离。
- 宿主可选 Debug 测试助手，无 FlutterAdsCore 依赖。
