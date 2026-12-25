# 技术架构和安全规范（草案）

    Web 管理端 / CLI / CI
             │ HTTPS
      轻量管理 API
             │ 私有网络
          OpenBao
             │
         加密持久卷

独立单仓库：Vue 3 + TypeScript + Vite 管理端；Go 管理 API 和跨平台 CLI（初步技术选型）；管理端静态文件可嵌入 API 二进制。秘密存储采用 OpenBao KV v2 和集成持久存储；不自行实现密码学，不依赖 PostgreSQL / Redis。初期仅新增两项服务（OpenBao、轻量管理服务）；复用已有 HTTPS 反代。优先利用 OpenBao 元数据、审计和授权能力，避免另存密钥副本。

## 安全要求
- OpenBao 管理端口私有访问，外部入口 HTTPS；管理 API 必须将真实调用者权限传递给底层或使用受限代理身份，不以全局 root token 执行业务。
- 人员登录独立认证流程，优先 OIDC；机器 AppRole/等效机器身份，短期令牌、服务范围最小授权、可撤销、OS 安全存储。初始化 root 不用于日常操作。
- 路径示例 kv/data/projects/demo-api/dev/services/core-api；环境、服务均有服务端策略检查。
- 秘密列表只返回名称/范围/版本/时间；单项查看及批量运行配置获取有独立权限，敏感回应 no-store，禁止值写入日志、Git、镜像、前端公开变量或命令历史。生产优先受限运行时文件注入；进程环境仍可能被同权限进程或 Docker 管理员读取。
- 会话使用 Secure/HttpOnly/SameSite，校验 CSRF、路径、越权、XSS、输入及速率限制。防并发覆盖；审计敏感读取、修改、回滚、凭证发放撤销。
- 备份加密且位于另一故障域；验证恢复。解封材料分开安全存放，配置可信自动解封或人工解封流程。单节点不是高可用，正式生产根据可用性要求扩展节点。

## API 规划
GET /api/projects、GET /api/projects/{id}/environments/{env}/services/{svc}/secrets（仅元数据）、POST 同路径（写入）、POST /secrets/{key}/reveal、POST /import/preview、POST /import/commit、POST /resolve（仅服务配置）、GET /versions、POST /rollback、GET /api/audit。所有作用域和权限校验在后端执行。

## 目录规划
apps/web、cmd/decanter、cmd/server、internal（认证/策略/OpenBao adapter/业务）、deploy、examples、docs。

## 资源与运维
个人单实例试运行初始预算：额外 512 MB–1 GB 可用内存，2 GB 磁盘（仅容量预算，非实测；不含长期审计与异地备份）。限定同步频率、连接超时、健康探测、日志保留。上线前实测并验证解封、故障、恢复、发布回滚。在旧系统保持运行的情况下独立验证，绝不在开源仓库上传真实密钥。

参考：[集成存储](https://openbao.org/docs/configuration/storage/raft/)、[AppRole](https://openbao.org/docs/auth/approle/)、[解封机制](https://openbao.org/docs/concepts/seal/)。
