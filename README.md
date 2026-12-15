# 票页 · Invoice OCR

在本机批量识别中英文发票，核对原票后导出 CSV 或 Excel。支持 PDF、PNG、JPG 和 JPEG。

**[下载安装包 · Downloads](https://github.com/YihaoLiu237/InvoiceOCR-Releases/releases)**

| 系统 | 在 Assets 中选择 | 启动方式 |
| --- | --- | --- |
| macOS · Apple Silicon | `InvoiceOCR-macOS-arm64.zip` | 解压并打开 Invoice OCR.app |
| Windows · x64 试用版 | `InvoiceOCR-Windows-x64.zip` | 完整解压后运行 InvoiceOCR.exe，保留 app 和 runtime 目录 |

GitHub 自动生成的 Source code 压缩包仅含下载说明。请使用上表列出的安装包。两版均未签名，Mac 版未公证，Windows 版尚未实机验证。请核对发布页中的 SHA-256，并遵循系统安全提示。

## 使用

1. 选择保存项目或新建项目。点击“选择文件”或“选择文件夹”。文件夹仅导入第一层，单个文件上限为 50 MB。
2. 每页按一张发票处理。点击字段对照原票，核对发票号、日期、销售方和含税总额。低清图、复杂版式和金额冲突可能需要人工补录。
3. 选择项目和批次，按筛选结果、已勾选发票或全部记录导出。重复导入会保留多份记录。

## 本地数据

内置 OCR 模型，无需上传发票到云端。应用使用本机回环地址。项目历史含未加密的原件副本和修改结果，可在应用内按批次删除。请勿在公开 Issue 中提交真实发票、税号或未脱敏的截图。

- Mac 数据目录为 `~/Library/Application Support/InvoiceOCR`
- Windows 数据目录为 `%LOCALAPPDATA%\InvoiceOCR`

## English

Download the matching ZIP from **Releases → Assets**, extract the entire archive, then open the app. Switch to English in the top-right menu. Choose a project, import files or a folder, review each field against the original, and export selected rows or all records. Processing is local. History includes unencrypted copies of your invoices. Check the results before using them for accounting.

Both builds are unsigned. The Mac app is not notarized. The Windows x64 build is experimental and has not been tested on a Windows machine. It uses Microsoft Edge or your default browser. See [release notes](CHANGELOG.md) for details.
