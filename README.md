# NTE-mods（异环模组云端仓库）

本仓库为「异环模组管理器」（包名 `com.dox.ntemodmanager`）提供云端模组下载列表与安装包下载。

## 结构

- `mods.json`（`main` 分支根目录）：模组目录索引，App 在「下载」页读取它。
- Release 标签 `mods`：所有模组 zip 都放在这个 Release 的附件（Assets）里。

## 添加新模组（推荐用脚本，自动算大小/哈希并验证链接）

在管理器源码目录执行（需要环境里有 `/root/.config/gh_token`）：

```bash
python3 tools/cloud_mods.py add /路径/模组.zip --name "界面显示名" --version 1.0 --desc "简短介绍"
```

脚本会自动：
1. 把 zip 上传到 `dox9999/NTE-mods` 的 `mods` Release 附件（同名旧附件会被替换）；
2. 自动计算文件大小和 SHA-256，把条目写入 `mods.json` 的 `main` 分支；
3. 下载各线路验证文件 SHA-256 一致后才算完成。

删除条目：`python3 tools/cloud_mods.py remove <id>`；只检查链接：`python3 tools/cloud_mods.py verify`。

## 手动在 GitHub 网页添加（不用脚本也可以）

1. 打开 Releases 里标签为 `mods` 的 Release，上传你的 `.zip` 附件（**附件名建议用英文/数字/短横线**，避免部分镜像对中文 URL 转码出错）。
2. 在网页编辑根目录 `mods.json`，在 `"mods"` 数组里加一项：

```json
{
  "id": "my-mod-1",
  "name": "模组显示名",
  "file": "my-mod-1.zip",
  "versionText": "1.0",
  "size": 12345,
  "sha256": "可选，填了 App 会强制校验 SHA-256",
  "desc": "一句话说明这个模组的作用",
  "author": "作者名",
  "date": "2026-12-30"
}
```

- `id` 唯一标识（改同名模组时保持 id 不变可显示「有更新」）。
- `size` 和 `sha256` 由 App 用来校验下载完整性；`sha256` 留空字符串时只校验大小和 zip 可读性。
- 改完保存到 `main` 分支即可，**不需要重新发布 App**。App 端下拉刷新或重新进入「下载」页会拉取最新列表。
