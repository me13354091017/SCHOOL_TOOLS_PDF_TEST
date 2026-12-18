# SCHOOL_TOOLS_PDF_TEST

`SCHOOL_TOOLS_PDF` 的测试版发布仓库。

- 正式版只在主仓库发布：https://github.com/me13354091017/SCHOOL_TOOLS_PDF
- 配套 ClassIsland 联动插件见：https://github.com/me13354091017/SCHOOL_TOOLS_PDF_ClassIsland
- 未发布的测试版只在本仓库发布，统一标记为 Pre-release。
- 应用「设置 → 应用更新 → 选择更新通道 → 测试通道」读取本仓库的 Releases。
- 本仓库不存放源码，构建时从主仓库指定分支或提交拉取。

## 发布一个测试版

在 Actions 里运行 `Publish Test Release`，填写：

| 输入 | 说明 | 示例 |
| --- | --- | --- |
| `app_version` | 应用版本号，测试期间保持不变 | `1.2.1` |
| `build_label` | 同一版本的测试构建序号，必须为 `beta.N` | `beta.1` |
| `source_ref` | 主仓库分支或提交 | `main` |
| `title` | Release 标题 | `1.2.1 Beta 测试版` |
| `notes` | 本次改动说明 | `KillerPDF 转换与 OCR 接入` |
| `patch_url` / `patch_sha256` | 可选，构建前应用补丁 | 留空 |

发布后的标签形如 `v1.2.1-beta.1`，资产名固定为 `SCHOOL_TOOLS_PDF_x64_setup.exe`，应用更新器按这个文件名查找安装包。

## 边界

- 测试版不创建主仓库 Release、不打主仓库标签、不改母站公告。
- 正式版验收通过后，仍在主仓库发布，测试通道用户可在主仓库正式版发布后切回稳定通道。
