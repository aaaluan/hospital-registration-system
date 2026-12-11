# 医院挂号管理系统（Hospital Registration System）

一个前后端分离的医院挂号管理系统，采用单仓（monorepo）结构管理：后端提供 RESTful 接口与 AI 智能导诊能力，前端提供面向管理员 / 医生 / 患者三类角色的业务界面。

## 目录结构

```
hospital-registration-system/
├── backend/          # 后端服务：Spring Boot 3.5 + Java 21 + MyBatis
├── frontend/         # 前端应用：Vue 3 + Vite + Element Plus
└── README.md
```

| 模块 | 技术栈 | 说明 |
| --- | --- | --- |
| `backend` | Java 21、Spring Boot 3.5、Maven、PostgreSQL(pgvector)、Redis、Sa-Token、LangChain4j | 挂号业务接口、认证鉴权、统计看板、AI 智能导诊 |
| `frontend` | Vue 3、Vite、Vue Router、Pinia、Element Plus、Axios | 登录、分组侧栏、首页看板、科室/医生/排班/挂号/用户/职称管理、AI 对话 |

## 功能模块

- **认证与权限**：账号密码登录，Sa-Token 签发 token 并存储于 Redis，按角色（ADMIN / DOCTOR / PATIENT）做菜单与数据权限隔离
- **基础数据**：科室（SysDept）、医生（SysDoctor）、职称（SysTitle）
- **排班管理**：排班新增 / 详情 / 修改 / 恢复出诊，修改时同步号源
- **挂号管理**：在线挂号、挂号详情、确认与取消，号源扣减
- **统计分析**：首页看板汇总科室、医生、排班、挂号数据
- **AI 导诊**：基于 LangChain4j + 阿里百炼（Qwen）对话模型与 text-embedding-v3 向量模型，配合 pgvector 做医疗知识检索
- **健康检查**：服务与依赖状态探活

## 环境要求

- JDK 21
- Maven 3.9+（或使用仓库自带 `mvnw`）
- Node.js 18+ 与 npm
- PostgreSQL 14+（需安装 `pgvector` 扩展）
- Redis 7+
- 可访问的阿里百炼（DashScope）API Key（仅 AI 导诊模块需要）

## 本地启动

### 1. 准备数据库

```bash
# 创建数据库后执行初始化脚本
psql -U postgres -d hrb -f backend/sql/init.sql
```

### 2. 启动后端

后端所有敏感配置均通过环境变量注入，不落盘。

```bash
cd backend
export DB_HOST=127.0.0.1 DB_PORT=5432 DB_NAME=hrb DB_USERNAME=postgres DB_PASSWORD=your_password
export REDIS_HOST=127.0.0.1 REDIS_PORT=6379
export DASHSCOPE_API_KEY=your_api_key        # 仅 AI 导诊需要
./mvnw spring-boot:run                        # Windows 用 mvnw.cmd
```

默认端口 `8080`，可通过 `SERVER_PORT` 覆盖。

### 3. 启动前端

```bash
cd frontend
npm install
npm run dev
```

Vite 开发服务器默认端口见 `frontend/vite.config.js`，接口地址在 `frontend/vite.config.js` 的代理配置中指向后端。

## 环境变量清单（backend）

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `SERVER_PORT` | `8080` | 服务端口 |
| `DB_HOST` / `DB_PORT` | `192.168.26.132` / `5432` | PostgreSQL 地址 |
| `DB_NAME` | `hrb` | 数据库名 |
| `DB_USERNAME` / `DB_PASSWORD` | `postgres` / 无 | 数据库账号密码 |
| `REDIS_HOST` / `REDIS_PORT` | `192.168.26.132` / `6379` | Redis 地址 |
| `DASHSCOPE_BASE_URL` | 百炼兼容模式地址 | 大模型服务地址 |
| `DASHSCOPE_API_KEY` | 无 | 百炼 API Key |
| `CHAT_MODEL_NAME` | `qwen3.8-flash` | 对话模型 |
| `EMBEDDING_MODEL_NAME` | `text-embedding-v3` | 向量模型（维度 1024） |
| `SQL_LOG_LEVEL` | `info` | Mapper 层 SQL 日志级别 |

> 请勿将真实密码、API Key 提交到仓库。本地如需覆盖配置，建议新建 `application-local.yml`（已在 `.gitignore` 中忽略）。

## 分支与提交规范

- 主分支：`main`，保持随时可运行
- 分支命名：`feature/xxx`、`fix/xxx`、`refactor/xxx`
- 提交信息：遵循 Conventional Commits，如 `feat: 新增挂号详情接口`、`fix: 职称名称重复时返回业务提示`

## License

本项目仅用于教学与个人实践。
