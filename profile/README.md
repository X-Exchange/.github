# X-Exchange

> 加密货币交易所系统（A / B / C 三套应用）的代码与初始化数据组织。

## 这个组织包含什么

- **私有仓库**（需授权后可见）：交易所源码、部署包与数据库初始化快照。
- **桌面脚本**：`Exchange一键启动.bat`（启动全部服务并自动打开登录页）与 `Exchange 一键停止.bat`（停止服务，保留 MySQL / Redis / MongoDB）。
- 本页仅展示概览；具体仓库、部署步骤与账号信息在获得组织成员权限后，见 `Exchange-Deploy` 仓库的 `部署文档.md`。

## 快速开始（已获授权的成员）

1. 让管理员把你的 GitHub 账号加入 **X-Exchange** 组织，并配置 SSH key 或 PAT。
2. 克隆部署总入口到固定路径 `D:\github\Exchange`：

   ```bat
   git clone git@github.com:X-Exchange/Exchange-Deploy.git D:\github\Exchange
   D:\github\Exchange\deploy-exchange.bat
   ```

3. `deploy-exchange.bat` 只处理 **X-Exchange** 本组织的仓库：自动补齐三套源码，并在桌面生成 `Exchange一键启动.bat`。
4. 按 `D:\github\Exchange\部署文档.md` 还原 MySQL / Redis / MongoDB / PostgreSQL 初始化数据并构建产物；环境版本、构建注意事项与常见故障见该文档第 2、4、6 节。
5. 双击桌面 `Exchange一键启动.bat` 启动系统；需要停机时双击 `Exchange 一键停止.bat`。

## 说明

- 全部代码与数据仓库均为 **Private**，未授权账号无法访问。
- 本页为公开页面，不包含任何账号口令或内部凭据；敏感信息仅保存在私有仓库的部署文档中。
- 本组织与 `X-Manager-Platform` 完全独立：各自独立的仓库、初始化数据与一键启动脚本，互不交叉。
