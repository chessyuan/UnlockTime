# UnlockTime

在 Galaxy S24+ 上定时运行手机任务。到点后，应用可在本机解锁、按顺序打开应用，或在固定位置连续点击。

[下载 APK](https://github.com/chessyuan/UnlockTime/releases/latest) · [English](README.en.md)

**实机验证范围**为三星 Galaxy S24+（SM-S9260）、Android 16、图案锁屏。其他机型尚待验证。v0.6.4 的发布包是 build17 Debug APK。[测试记录](docs/UNIFIED_TEST_REPORT.md)

## 开始使用

1. 安装 APK，启用 UnlockTime 无障碍服务，允许精确闹钟和任务通知。同签名版本可直接覆盖升级。
2. 如需自动解锁，在本机设置与系统一致的锁屏凭据。手机重启后需先手动解锁一次。
3. 新建任务，设置时间和动作。使用 AI 操作时，再连接所选模型服务。

操作手机的任务依次执行，排队超过计划时间 10 分钟会跳过本次。单个任务可依次打开最多 5 个应用，单次连点最多 60 下。

锁屏凭据在本机加密保存。AI 操作所需的普通屏幕内容和任务上下文会发给所选模型服务。[安全与隐私](docs/UNIFIED_SECURITY.md)

AI 操作基于 joungminsung 的 OpenPhoneUse，本机唤醒与认证来自 LocalWake。[上游项目](https://github.com/joungminsung/OpenPhoneUse) · [更新记录](CHANGELOG.md) · [MIT 许可](LICENSE) · [第三方署名](THIRD_PARTY_NOTICES.md)
