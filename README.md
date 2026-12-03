# wnssedu 课程自动连播（多校）

[![Install](https://img.shields.io/badge/安装-一键安装脚本-blue)](https://github.com/6hz-t/wnssedu-auto-play/raw/hubu_support/wnssedu-auto-play.user.js)

面向 **wnssedu** 网络教育平台的看课任务自动连播油猴脚本。一套脚本、多校共用，通过按域名区分的「学校配置」适配不同学校，目前已支持华南理工大学与湖北大学。

> **挂机真播，不刷进度、不加速、不伪造观看记录** —— 视频按原速真实播放完，脚本只负责帮你完成「点下一节 / 切下一章」这个重复动作，稳、慢、但省心。

## ✨ 功能

- 视频**原速真实播放**（静音），播完自动切到下一小节
- 一章播完自动返回任务列表，弹窗定位并切到下一章继续
- 面板输入框指定**从第几章开始**
- 进度存 `localStorage`，刷新 / 重开页面不丢，且**每个学校独立保存**
- 悬浮面板一键「开始 / 停止 / 重置」

## 🖥️ 支持学校

| 学校 | 站点 | 状态 |
| --- | --- | --- |
| 华南理工大学 | `scut.wnssedu.com` | ✅ 已适配 |
| 湖北大学 | `hubu.wnssedu.com` | ✅ 已适配（本分支新增） |

各校共用同一套 wnssedu 平台与保利威（Polyv）播放器，课程结构均为「章节 → 小节」，因此脚本主体完全复用，学校之间只有域名和默认学习计划（`lPlanId`）不同。

## 📦 安装

1. 安装浏览器扩展 **Tampermonkey**（篡改猴）：
   - Chrome / Edge：[Chrome 应用商店](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)
   - Firefox：[Firefox 附加组件](https://addons.mozilla.org/firefox/addon/tampermonkey/)
2. 安装本脚本（任选其一）：
   - **一键安装**：点击 [安装 wnssedu-auto-play.user.js](https://github.com/6hz-t/wnssedu-auto-play/raw/hubu_support/wnssedu-auto-play.user.js)，Tampermonkey 自动弹出安装页，点「安装」
   - 或下载仓库里的 `wnssedu-auto-play.user.js`，在 Tampermonkey 管理面板「新建脚本」里整体粘贴保存

> 本分支的安装链接指向 `6hz-t/wnssedu-auto-play` 的 `hubu_support` 分支。若后续合并回上游，链接可改回 `dreaming271/wnssedu-auto-play` 的 `main` 分支。

## 🚀 使用

1. 登录对应学校的平台，进入「看课任务列表」页（`studytasklist.htm`）
2. 右下角出现「wnssedu 自动连播」悬浮面板，标题会显示当前学校
3. 从第一章开始：点「重置」→ 点「开始」
4. 从第 N 章开始：输入框填 `N` → 点「从这章开始」
5. 挂机即可，视频自动播放、自动切下一节 / 下一章

## 🔧 如何新增一所学校

1. 确定该校的 wnssedu 子域名，例如 `xxx.wnssedu.com`
2. 在脚本顶部 `SITES` 配置里加一行：

   ```js
   'xxx.wnssedu.com': { name: '学校名称', defaultPlanId: '这里填默认学习计划ID' },
   ```

3. 用该校账号打开任务列表页，查看网址里的 `lPlanId` 参数，填入 `defaultPlanId`（脚本后续也会自动记住当前值）
4. 如果该校页面结构或文案与现有学校不同，再扩展脚本里对应的通用解析函数

由于 `@match` 已使用 `https://*.wnssedu.com/*`，**新增学校无需改动脚本头部**，只要加一行 `SITES` 配置即可。

## 🤝 提 PR / Fork 流程

- 从上游 `dreaming271/wnssedu-auto-play` 的 `main` 拉取最新代码
- 创建分支，命名如 `xxx_support`（例如 `hubu_support`）
- 只提交与该校相关的改动：优先只加 `SITES` 配置，必要时附带最小化的通用兼容修改
- 保持单文件脚本，不要把无关改动混进同一个 PR
- 提交后向上游发起 Pull Request，标题注明「新增 XX 大学适配」，正文附上测试截图与说明

这样每个学校一个 PR，上游作者容易审阅，后续维护也互不干扰。

## ❓ 常见问题

- **日志显示「全部章节已完成 / 章节索引越界」**：进度记录错乱，点「重置」清空，再重新指定起始章节。
- **日志显示「未找到视频」**：视频页的播放器还没加载出来，刷新一次视频页即可。
- **日志显示「暂不支持当前站点」**：说明当前子域名还没在 `SITES` 里配置，按上文「如何新增一所学校」添加。
- **想让脚本暂停**：点「停止」，脚本不会再切页。

## 💬 反馈

遇到问题或想提建议？欢迎到 [Issues](https://github.com/6hz-t/wnssedu-auto-play/issues) 提交反馈。

报告 Bug 时请尽量附上：

- 出问题的页面网址（任务列表页 / 视频页）
- 浏览器控制台（`F12` → Console）里 `[wnssedu]` 开头的日志
- 课程结构（几章、每章几节），方便定位

## ⚠️ 免责声明

- 本脚本仅供**个人学习、提升听课效率**使用。
- 视频以**原速真实播放**，不伪造观看进度、不加速、不绕过任何考核。
- 可能违反平台用户协议，使用后果由使用者自负。
- 请仅用于你有权访问的课程内容，**勿用于刷课、代刷、代挂等违规用途**。

## 📄 License

[MIT](LICENSE)
