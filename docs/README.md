# 千问办公绿皮书 2.1 · Skill

面向零基础读者的绿色图文办公手册，也是一份可复用的本地 Skill：可按任务查阅办公方法、设计模拟练习，或维护并重新生成绿皮书。包含完整正文、配图、练习答案、分章源稿及构建检查工具。

- [直接在线阅读绿皮书](https://paul090515.github.io/qianwen-office-greenbook/)
- [下载 Skill 完整 ZIP](https://paul090515.github.io/qianwen-office-greenbook/qianwen-office-greenbook-skill.zip)
- [下载 WorkBuddy 开放平台专用 ZIP（解压后小于3MB）](https://paul090515.github.io/qianwen-office-greenbook/qianwen-office-greenbook-workbuddy.zip)
- [下载完整图文阅读资料包](https://paul090515.github.io/qianwen-office-greenbook/千问办公绿皮书2.1_完整图文资料包.zip)
- [查看 Skill 指令](SKILL.md) · [可编辑文稿](千问办公绿皮书.md)

本版含 24 篇正文、27 幅正文配图、36 段可复制示例和 3 组有答案的模拟练习。2026 年 12 月 20 日根据中国版千问办公公开资料修订。书稿版本与客户端版本分别编号。

## 2.1 版从哪里读

| 想解决的问题 | 直接阅读 |
| --- | --- |
| 跨设备做事，先确认哪台电脑在工作 | [第 2 篇 · 登录与远程控制](https://paul090515.github.io/qianwen-office-greenbook/#task-2) |
| 查找资料、判断版本和补传文件 | [第 5 篇 · 把材料交清楚](https://paul090515.github.io/qianwen-office-greenbook/#task-5) |
| 选中一段文字、一列数据或一页演示再修改 | [第 6 至 8 篇 · 人机共创](https://paul090515.github.io/qianwen-office-greenbook/#task-6) |
| 设置定时任务或按钉钉消息触发 | [第 16 篇 · 自动任务](https://paul090515.github.io/qianwen-office-greenbook/#task-16) |
| 从六条消息整理出活动时间、地点和两项分工 | [第 24 篇 · 改期实战](https://paul090515.github.io/qianwen-office-greenbook/#task-24) |

新版保留原有篇号和两组练习，新增改期消息 CSV、核对答案和逐项判断示意图。网页封面可直达练习，手机菜单支持按任务找章节。需要继续编辑时，可[下载文稿与配图](https://paul090515.github.io/qianwen-office-greenbook/千问办公绿皮书_可编辑稿与配图.zip)。

## 安装与调用

**上传 WorkBuddy 开放平台：** 下载上方专用 ZIP，在“配置技能”中上传整个压缩包，无需先解压。该包补齐平台要求的中英文名称、描述和版本信息；完整保留正文、图片、练习和构建工具，通过共用一份完整网页满足解压后3MB的限制。解压阅读时打开 `千问办公绿皮书.html`，或通过 `index.html` 自动进入同一本书。两个文件请保留在同一目录。Codex 安装继续使用原“Skill 完整 ZIP”。

下载 Skill ZIP 并解压，把其中完整的 `qianwen-office-greenbook` 文件夹放到本地 Codex 的 `~/.codex/skills/` 目录，保留文件夹内所有文件；已存在同名文件夹时先保留旧版，避免直接覆盖。Skill 名为 `$qianwen-office-greenbook`。

示例请求：

```text
使用 $qianwen-office-greenbook，教我用千问办公核对一张表。
使用 $qianwen-office-greenbook，更新绿皮书的材料管理章节，保持绿色图文风格，并交付网页、文稿和ZIP。
```

只阅读和使用知识资料，不需要安装 Node.js 或 Python；只有重新构建、核验或打包时才需要相应工具。Skill 本身不连接千问办公账号，不提供账号权限。

## 阅读与编辑

解压后用浏览器打开 `千问办公绿皮书.html` 或 `index.html`，即可离线阅读；官方来源和产品功能仍需联网。`千问办公绿皮书.md` 是合并文稿，编辑或转交时与 `assets/` 配图一起保留。

持续维护时编辑 `chapters/` 分章源稿，使用 `book.json` 管理顺序、标题、分组、版本与核查日期；构建会重新生成合并文稿，不能只修改生成文件。建议先复制完整目录到工作区，再在副本中修改。

## 重新构建与检查

在源稿目录内运行下方命令。从 GitHub 克隆后先进入 `docs/`，从 Skill 包解压后直接进入 `qianwen-office-greenbook/`。要求 Node.js 20以上、Python 3.9以上；构建唯一依赖为已锁定版本的 `marked`。有可用依赖环境就复用，否则先运行 `npm install --ignore-scripts`。

```sh
node scripts/build.mjs
python3 scripts/verify_book.py
python3 scripts/package_book.py --output ../千问办公绿皮书_完整资料包.zip
```

三个脚本也接受项目目录作为位置参数。构建不改写分章原稿；核验会检查目录、图片、内嵌下载及三组模拟数据；打包只输出供读者使用的材料，默认拒绝覆盖已有ZIP。结构检查不代替实际浏览器排版检查或产品账号实测。

### 维护在线版

GitHub Pages 仍从 `main` 根目录发布。先在 `docs/` 中完成构建和核验，再把两份 HTML、合并文稿和 `manifest.json` 同步到仓库根目录。将根目录合并文稿中的图片路径和清单中的 `coverIcon` 改为以 `docs/assets/` 开头。源稿目录和资料包内继续用 `assets/`。四种下载包放在根目录，旧版阅读包保留原名。提交前对照首页链接检查版本和文件名。

## 配套资料

- `practice/`：活动报名、共享工具借还、改期消息三组 CSV 与 JSON 核对答案，均为模拟数据。
- `图片来源.md`、`sources.json`：图标、官方示例图片和正文来源。
- `references/editorial-rules.md`：原创性、事实核查、教学与发布要求。
- `agents/openai.yaml`：Skill显示信息。

本书不是官方出版物。功能、界面、套餐与权限随版本和账号变化；不要把官方帮助页图片或模拟答案当成真实账号执行证明。
