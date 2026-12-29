# 边境手记 · BorderNotes

UE 5.6 纯内容工程。编辑器和游戏的默认地图均为 `/Game/Town/Maps/L_Town`，包含整座岛、小镇和初期营地。当前版本只移交地图及依赖，没有接入旧工程的角色、交互、菜单和剧情。

## 在本机打开

1. 安装 Git LFS，运行 `git lfs install`。
2. 克隆工程后在仓库目录运行 `git lfs pull`，再用 UE 5.6 打开 `BorderNotes.uproject`。
3. 需要完整工作区时，将[策划与制作表格](https://github.com/DULEOlk/BorderNotes-Docs)单独克隆到本工程根目录下的 `docs`。两个仓库分别提交。

## 开发顺序

首先验证角色的走跑、镜头和碰撞，再逐步接入交互。旧 [Dispatch](https://github.com/DULEOlk/Dispatch) 工程供回查。新地图的运行不依赖旧工程。

## 提交设置

UE 的生成目录和本地设置不入库。请在第一次提交前配置本地过滤器，避免把 UE 生成的 Android 文件服务令牌提交给远端。在 Git Bash 中运行以下命令。

```sh
git config --local filter.bn-local-settings.clean "sed -E '/^[[:space:]]*SecurityToken[[:space:]]*=/Id'"
git config --local filter.bn-local-settings.smudge cat
git config --local filter.bn-local-settings.required true
```
