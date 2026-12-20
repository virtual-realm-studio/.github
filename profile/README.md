# 虚境工作室 · Virtual Realm Studio

虚境工作室（Virtual Realm Studio）是「创新队」相关的 GitHub 组织，围绕**创新队队员选拔考试**维护三条产品线：Windows 考试客户端、在线考试页面与创新队官网。

## 我们在做什么

创新队通过一场申请考试选拔队员，考试包含考前须知、答题、计时、成绩与证书。本组织维护支撑这场考试完整流程的软件：

- **考试页面**：考生在浏览器中打开即可完成考试，无需安装客户端。
- **Windows 考试客户端**：面向正式考场，提供专注模式等防作弊能力、考试包一键开考、设备彩排与自动更新。
- **官网**：展示创新队介绍，并提供考试页面入口。

## 产品线

### Windows 考试客户端

仓库：[chuangxindui-exam-system](https://github.com/virtual-realm-studio/chuangxindui-exam-system)

基于 Electron 的 Windows 10/11 x64 考试客户端，核心能力：

- **专注模式**：考试窗口全屏置顶，支持键盘锁定与系统按键拦截（`Alt+Tab`、`Win`、`Alt+F4` 等）、剪贴板禁用与多显示器副屏遮挡。
- **考试管理与一键开考**：管理本机考试列表，支持 `.cxdkh` 考试配置、`.cxdprofile` 配置方案与考试包导入；考试包可包含多场考试与时间窗口，用于考场离线分发。
- **考前自检**：只读检查 Windows 版本与位数、电源、分辨率与缩放、更新状态、考试域名连通性、系统时间以及常见投屏 / 远控软件。
- **诊断包**：在本机生成脱敏诊断包，默认不含截图、不自动上传，便于排查问题。
- **设备彩排**：按考前自检、专注模式演练、模拟作答三步彩排；使用独立临时会话，不计成绩、不生成正式证书，也不写入正式考试数据。
- **异常重开与自动更新**：异常退出后可在 24 小时内重开原考试页面；安装版通过 Cloudflare Workers + R2 分发更新。
- **托盘常驻**：退出考试后应用驻留系统托盘，提供组织者应急退出入口。

客户端只负责考试外壳、专注模式与更新分发，不包含考试网页源码，也不读取考试页面的答案或本地存储。

### 考试页面

仓库：[innovation-team-exam](https://github.com/virtual-realm-studio/innovation-team-exam) ｜ 线上地址：<https://kh.cxdx.dpdns.org/>

「创新队队员申请考试」单文件静态页面（`index.html`），通过 Cloudflare Workers 托管，无后端、无构建步骤、无数据库：

- 包含考前须知、答题、计时、成绩与证书。
- 答题进度保存在浏览器 `localStorage`，支持刷新 / 重开页面后在 24 小时内自动续考。
- 支持手动暂停与断网暂停，网络恢复后继续计时与作答。
- 不依赖桌面客户端，在普通浏览器中可独立完整使用。

### 官网

仓库：[innovation-team-pages](https://github.com/virtual-realm-studio/innovation-team-pages) ｜ 线上地址：<https://cxdx.dpdns.org/>

创新队官网单文件静态页面（`index.html`），支持中英文切换，展示团队介绍与创意项目，并提供进入考试页面的入口。页面中的登录 / 注册弹窗仅为前端演示，不含真实账号鉴权与后端接口。

## 技术栈概览

| 领域 | 技术 |
| --- | --- |
| 桌面客户端 | Electron 45、Node.js 24、原生 JavaScript / HTML / CSS |
| 打包与更新 | electron-builder（Windows NSIS / zip x64）、electron-updater、Cloudflare Workers + R2 |
| 考试页面与官网 | 原生 HTML / CSS / JavaScript 单文件静态页，Cloudflare Workers 静态资源托管 |
| 自动化测试 | Playwright（客户端 E2E、考试页面浏览器测试） |
| 数据存储 | 客户端与页面均使用本机存储（`localStorage` / 本地文件），无数据库 |

## 仓库索引

| 仓库 | 说明 |
| --- | --- |
| [chuangxindui-exam-system](https://github.com/virtual-realm-studio/chuangxindui-exam-system) | Windows 考试客户端及 Cloudflare Worker 更新分发服务 |
| [innovation-team-exam](https://github.com/virtual-realm-studio/innovation-team-exam) | 创新队考试页面（线上：<https://kh.cxdx.dpdns.org/>） |
| [innovation-team-pages](https://github.com/virtual-realm-studio/innovation-team-pages) | 创新队官网静态页面 |
| [.github](https://github.com/virtual-realm-studio/.github) | 组织主页与组织级配置 |

## 入口与反馈

- **考试页面**：<https://kh.cxdx.dpdns.org/>
- **GitHub 组织**：<https://github.com/virtual-realm-studio>
- **问题与建议**：可通过对应仓库的 Issues 反馈

## 许可证

本组织各仓库均采用 GNU Affero General Public License v3.0（AGPL-3.0），详见各仓库中的 `LICENSE` 文件。
