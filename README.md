# Vault Flying

使用 [Vaultwarden](https://github.com/dani-garcia/vaultwarden) 在 [Zeabur](https://zeabur.com) 上快速搭建属于你自己的密码管理器！

## 功能特性

- 通过 GitHub Actions 一键部署到 Zeabur
- 内置 [Litestream](https://litestream.io/) 支持，可将 SQLite 数据库自动备份到 S3 兼容存储
- 容器重启时自动恢复数据库

## 前置要求

- [Zeabur](https://zeabur.com) 账号
- [GitHub](https://github.com) 账号
- （可选）S3 兼容存储用于数据库备份（如 AWS S3、Cloudflare R2、Backblaze B2）

## 快速开始

### 第一步：Fork 仓库

将本仓库 [Fork](https://github.com/tsln1998/vault-flying/fork) 到你的 GitHub 账号。

### 第二步：创建 Zeabur 项目

1. 登录 [Zeabur 控制台](https://dash.zeabur.com)
2. 点击 **创建项目**
3. 选择项目所在区域
4. 创建完成后，从 URL 中记录以下信息：
   - **Project ID**：URL 中 `/projects/` 后面的 ID
   - **Environment ID**：URL 中 `envID` 参数的值
   - 示例 URL：`dash.zeabur.com/projects/abc123/services?envID=xyz789`
     - Project ID：`abc123`
     - Environment ID：`xyz789`

### 第三步：创建 Zeabur API Key

1. 前往 [Zeabur 设置 > API Keys](https://dash.zeabur.com/account/api-keys)
2. 点击 **创建 API Key**
3. 复制并保存生成的 API Key（只会显示一次）

### 第四步：配置 GitHub Secrets

进入你 Fork 的仓库的 **Settings > Secrets and variables > Actions**，添加以下 Secrets：

| Secret 名称 | 说明 |
|-------------|------|
| `ZEABUR_TOKEN` | 你的 Zeabur API Key |
| `ZEABUR_PROJECT_ID` | 你的 Zeabur 项目 ID |
| `ZEABUR_ENVIRONMENT_ID` | 你的 Zeabur 环境 ID |

### 第五步：部署

1. 进入你 Fork 的仓库的 **Actions** 页面
2. 在左侧边栏选择 **Zeabur Deploy**
3. 点击右侧的 **Run workflow**
4. 等待部署完成

### 第六步：在 Zeabur 上配置服务

部署完成后，在 Zeabur 控制台配置你的服务：

1. 进入 [Zeabur 控制台](https://dash.zeabur.com) 中的项目
2. 点击已部署的服务
3. 进入 **网络** 标签页，生成域名（或绑定自定义域名）
4. 进入 **变量** 标签页，配置环境变量（见下文）

## 环境变量

在 Zeabur 控制台的服务 **变量** 标签页中配置以下环境变量。

### 必需变量

| 变量名 | 说明 | 示例 |
|--------|------|------|
| `DOMAIN` | Vaultwarden 域名（需包含 https://） | `https://vault.example.com` |
| `ADMIN_TOKEN` | 管理面板密码（建议使用 Argon2 哈希） | 见下文 |

### 可选变量 - 通用配置

| 变量名 | 说明 | 默认值 |
|--------|------|--------|
| `SIGNUPS_ALLOWED` | 是否允许新用户注册 | `true` |
| `WEBSOCKET_ENABLED` | 是否启用 WebSocket 通知 | `true` |
| `ICON_SERVICE` | 图标服务提供商 | `bitwarden` |

### 可选变量 - SMTP 邮件配置

配置以下变量以启用邮件功能（验证、两步验证、密码提示）：

| 变量名 | 说明 | 示例 |
|--------|------|------|
| `SMTP_HOST` | SMTP 服务器地址 | `smtp.gmail.com` |
| `SMTP_PORT` | SMTP 服务器端口 | `587` |
| `SMTP_SECURITY` | SMTP 安全方式（`starttls`、`force_tls`、`off`） | `starttls` |
| `SMTP_FROM` | 发件人邮箱地址 | `vault@example.com` |
| `SMTP_USERNAME` | SMTP 用户名 | `your-email@gmail.com` |
| `SMTP_PASSWORD` | SMTP 密码或应用专用密码 | `your-app-password` |

### 可选变量 - 数据库备份（Litestream）

配置以下变量以启用 SQLite 自动备份到 S3 兼容存储：

| 变量名 | 说明 | 示例 |
|--------|------|------|
| `S3_ACCESS_KEY_ID` | S3 访问密钥 ID | `AKIAIOSFODNN7EXAMPLE` |
| `S3_SECRET_ACCESS_KEY` | S3 访问密钥 | `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY` |
| `S3_BUCKET` | S3 存储桶名称 | `my-vault-backup` |
| `S3_PATH` | 存储桶内路径前缀 | `sqlite` |
| `S3_ENDPOINT` | S3 端点 URL | `https://s3.us-west-2.amazonaws.com` |

**注意**：如果未配置 S3 相关变量，Litestream 备份将被禁用，Vaultwarden 将在无备份模式下运行。

## 生成管理员令牌

为了安全起见，建议使用 Argon2 哈希作为管理员令牌：

1. 访问 [Argon2 哈希生成器](https://argon2.online/)
2. 输入你想要的密码
3. 使用以下设置：
   - Salt：生成随机盐值
   - Parallelism：4
   - Memory Cost：65536
   - Iterations：3
   - Hash Length：32
   - Type：Argon2id
4. 复制生成的哈希值作为 `ADMIN_TOKEN`

你也可以使用纯文本密码（不建议在生产环境使用）。

## 持久化存储

Zeabur 为你的服务提供持久化存储。Vaultwarden 数据存储在 `/data` 目录，包括：

- `db.sqlite3` - 主数据库
- `attachments/` - 文件附件
- `sends/` - Bitwarden Send 文件
- `rsa_key*` - JWT 用的 RSA 密钥

请确保在 Zeabur 中为 `/data` 路径启用持久化存储。

## 更新

更新你的 Vaultwarden 实例：

1. 将你的 Fork 与上游仓库同步
2. 进入 **Actions** 页面，重新运行 **Zeabur Deploy** 工作流

## 常见问题

### 服务无法启动

- 在 Zeabur 控制台的服务 **日志** 标签页查看日志
- 确认所有必需的环境变量已正确设置
- 确保 `DOMAIN` 变量包含 `https://`

### 无法访问管理面板

- 管理面板地址为 `https://你的域名/admin`
- 确认 `ADMIN_TOKEN` 已正确设置
- 如果使用 Argon2 哈希，确保格式正确

### 邮件功能不工作

- 确认所有 SMTP 变量已配置
- 检查你的邮件服务商是否需要应用专用密码
- 先尝试使用 `SMTP_SECURITY=starttls`

### 数据库备份不工作

- 确认所有 S3 变量已正确配置
- 检查 S3 存储桶权限
- 确保 S3 端点 URL 对应你的服务商

## S3 兼容存储服务商

以下是一些常用的 S3 兼容存储选项：

| 服务商 | 端点示例 |
|--------|----------|
| AWS S3 | `https://s3.{region}.amazonaws.com` |
| Cloudflare R2 | `https://{account_id}.r2.cloudflarestorage.com` |
| Backblaze B2 | `https://s3.{region}.backblazeb2.com` |
| MinIO | `https://your-minio-server.com` |

## 许可证

[MIT 许可证](./LICENSE)
