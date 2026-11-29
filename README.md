# 项目追问官

面向实习和校招求职者的 AI 技术面试练习工具。用自己的项目开口练习，围绕个人职责、实现选择和验证过程接受连续追问，把简历上的项目经历讲清楚。

[在线体验](https://101.200.59.175/) · [PAYATHON 2026 参赛作品](https://aipay.alipay.com/community?view=work%2FHKWI_d727581e96924092a24c05928252f3e6) · [本地运行](#本地运行)

## 开始练习

1. **免登录体验。** 打开正式体验站，点击「开始示例练习」。从校园自习室预约、课程资料问答、校园通知定时发送三个合成项目里选一个，体验五轮 AI 语音面试。面试官会播报问题，你可以开口回答，系统会转写语音并结合回答继续追问。
2. **用自己的项目练习。** 登录后新建项目档案，可以手动填写材料，也可以导入文字版 PDF、DOCX 或 UTF-8 TXT 简历，选中项目并核对识别结果。
3. **复盘后换个场景再答。** 复盘保留原问答、材料依据和需要补齐的细节。选一个薄弱点发起专项复测，对照两轮回答，看看自己这次多讲清了什么。

以校园预约示例为例，你说「我加了数据库唯一约束来防止重复预约」，面试官可能接着问「两个请求同时提交，失败的请求会收到什么响应？你怎么验证最后只有一个预约成功？」

![项目追问官的语音面试界面，左侧是 3D 面试官，右侧展示项目追问和示例参考回答](docs/screenshots/voice-interview.png)

## 正式体验站

- **语音与追问**由阿里云百炼提供，正式站启用了真实模型、语音转写和问题播报。示例项目提供参考回答，登录后可以围绕自己的材料练习。
- **训练包**通过爱猹收接入支付宝，0.90 元含 10 次。个人项目深挖和专项复测共用次数，每开启一轮消耗 1 次。已完成一笔线上实付测试，并确认对应账号到账 10 次。

## 本地运行

以下命令适用于仓库默认分支。准备 Java 17、Maven 3.9+ 和 Node.js 22.12+。默认使用规则演示、模拟支付和 H2 文件数据库，开箱即可体验文字训练流程。

Windows 用户在仓库根目录打开两个 PowerShell 终端，分别运行以下脚本。

```powershell
./scripts/start-backend.ps1
```

```powershell
./scripts/start-frontend.ps1
```

Linux 或 macOS 用户在仓库根目录分别启动后端与前端。

```bash
mvn -f backend/pom.xml spring-boot:run
```

```bash
npm --prefix frontend ci
npm --prefix frontend run dev
```

打开 [http://localhost:5173/](http://localhost:5173/)。前端默认来源校验使用 `localhost`，后端监听 `127.0.0.1:8080`。要配置真实模型、语音或支付，可按 [`.env.example`](.env.example) 给进程设置环境变量。Windows 启动脚本和 Docker Compose 可读取根目录的 `.env`。

## 技术栈与目录

| 路径                     | 内容                                                                 |
| ------------------------ | -------------------------------------------------------------------- |
| [`frontend/`](frontend/) | React、TypeScript、Vite，包含训练界面、复盘和 Playwright 测试        |
| [`backend/`](backend/)   | Java 17、Spring Boot、Flyway，管理账号、训练记录、模型调用和支付权益 |
| [`demo/`](demo/)         | 合成项目与质量评测样本                                               |
| [`docs/`](docs/)         | 使用、模型配置、支付和部署文档                                       |

生产部署使用 PostgreSQL 和 Nginx，部署步骤见 [部署说明](docs/DEPLOYMENT.md)。

## 构建与验证

在仓库根目录执行以下命令。

```bash
mvn -f backend/pom.xml package
npm --prefix frontend ci
npm --prefix frontend run build
npm --prefix frontend run test:e2e
```

端到端测试依赖已构建的后端 JAR，使用隔离的 H2 内存数据库、规则演示和模拟支付。Windows 使用已安装的 Edge，Linux 或 macOS 需安装 Playwright Chromium。运行前请确保本机的 `5174` 和 `18082` 端口空闲。

## 进一步阅读

- [上手指南](docs/ONBOARDING.md) · [模型与语音配置](docs/MODEL_INTEGRATION.md)
- [支付宝支付配置](docs/PAYMENT.md) · [验证记录](docs/VERIFICATION.md)
