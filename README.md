# 超级课程表去广告（Zygisk 模块）

作者：**磊lei**

基于 Zygisk + LSPlant 的超级课程表去广告模块，仅支持 ARM64 / Android 16。

## 模块信息

| 项目 | 内容 |
|---|---|
| 模块名 | 超级课程表去广告 |
| 模块 ID | `xta_zygisk` |
| 版本 | 1.0.0-zygisk.3-arm64（versionCode 3） |
| 作者 | 磊lei |
| 目标应用 | 超级课程表 `com.xtuone.android.syllabus` 9.9.57（380） |
| 平台 | ARM64，Android 16 |

## 下载

- 仓库内文件：[超级课程表去广告-Zygisk-v1.0.0-arm64-Android16.zip](./超级课程表去广告-Zygisk-v1.0.0-arm64-Android16.zip)
- Release 附件：[SuperCourseTable-AdBlock-Zygisk-v1.0.0-arm64-Android16.zip](https://github.com/2334369939-pixel/lei/releases/download/v1.0.0-zygisk.3/SuperCourseTable-AdBlock-Zygisk-v1.0.0-arm64-Android16.zip)

SHA-256：

```
4c367cdc06c55a8874d849a18e2e5d43edbbfbf0ce98eb2509dd39182af82f01  超级课程表去广告-Zygisk-v1.0.0-arm64-Android16.zip
```

## 环境要求

- 已 Root：KernelSU（或 Magisk）
- 已启用 Zygisk 环境（如 Zygisk Next）
- 超级课程表 9.9.57 / Android 16 / ARM64（其他版本未验证）

## 安装

1. 下载上面的 zip（**不要解压**）
2. KernelSU → 模块 → 从本地安装 → 选择该 zip
3. 重启手机
4. 打开超级课程表即可生效

> 模块 ID 保持不变（`xta_zygisk`），已安装旧版可直接覆盖安装，无需先卸载。

## 日志与排查

- 运行日志：`/sdcard/Android/data/com.xtuone.android.syllabus/files/xtak_log.txt`
- 若应用闪退，可抓取：`adb logcat -d > /sdcard/xta_logcat.txt`

## 免责声明

本项目仅供学习与交流使用，请勿用于商业用途；使用产生的风险与后果由使用者自行承担。
