# 红薯净化 · HongshuClean

面向 Android 小红书官方客户端（`com.xingin.xhs`）的 LSPosed 模块。Jetpack Compose + Material 3 写的原生设置界面。

## 功能

| 开关 | 说明 |
|---|---|
| 解除下载限制 | 作者关闭下载的笔记也能保存 |
| 图片无水印 | 图片落盘时压掉水印参数 |
| 视频 / 实况无水印 | 下载流替换为干净播放流 |
| 广告清理 | 信息流广告降级 + 开屏拦截 |
| 详细日志 | 写观察文件，排障用 |

## 环境

- Android 6.0+ ／ Root + LSPosed
- 目标：小红书 `com.xingin.xhs`
- **已适配：9.54.1（9541801）**，其他版本未验证

## 安装

1. 安装 APK
2. LSPosed → 模块 → 启用「红薯净化」
3. 作用域勾选 `com.xingin.xhs`
4. 强行停止小红书后重新打开
5. 回到模块（LSPosed 模块页「打开」或桌面图标）确认显示「已激活」

## 说明

- 图标可隐藏，隐藏后从 LSPosed 模块页进入（模块声明了 `de.robv.android.xposed.category.MODULE_SETTINGS`）
- 完全免费，禁止倒卖
- 版权：半城　许可：GPL-3.0-only
