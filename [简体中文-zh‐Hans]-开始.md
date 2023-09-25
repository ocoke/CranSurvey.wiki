> ⚠ 警告：CranSurvey 正在进行 Alpha 测试，未来可能会有重大变化！

## 部署

> 📝 CranSurvey 基于 Nitro，支持 Serverless 部署，兼容多种类型数据库。

> 在 Alpha 测试期间，我们建议您从源代码在服务器上部署 CranSurvey，以确保您处于最新状态。

### 在服务器上运行

- 首先，将 GitHub 上的存储库克隆到本地。

```bash
git clone https://github.com/oCoke/CranSurvey.git
cd CranSurvey
```

- 使用 `Yarn` 安装依赖项。

```bash
yarn install
```

- 编辑环境变量以配置数据库。

```bash
touch .env
```

> 例如，通过使用 [`Node.js 文件系统`](https://unstorage.unjs.io/drivers/fs#nodejs-filesystem) 作为数据库，您的 `.env` 文件将会是：

```env
db_name=fs
# 存储数据的目录
db_config={"base":"./.tmp"}
```

尽管一些数据库不需要 `db_config` 进行设置，也请将其设置为 JSON 格式。

```env
# 仅在开发下使用内存存储！
db_name=memory
db_config={}
```

- 构建 CranSurvey

```bash
yarn build
```

- 在您的服务器上（运行/预览）CranSurvey

```bash
yarn preview
```