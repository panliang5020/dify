# Skills 实施手册 00：总览与协作契约

| 项 | 内容 |
|---|---|
| 适用版本 | Dify 1.14.2 |
| 文档目的 | 把 Skills 整套方案拆解成 3 块**互不阻塞**的实施单元，每块单独交付即可独立演进 |
| 受众 | 后端 A 工程师、后端 B 工程师、前端工程师 |

---

## 1. 整体拆分

```
┌─────────────────────────────────────────────────────────────────┐
│  Skills 子系统                                                   │
│                                                                  │
│  ┌────────────────┐         ┌────────────────────────────────┐  │
│  │  后端 Part A   │ ─stub─► │     后端 Part B                │  │
│  │  核心管理       │ ◄────── │  安全流水线 + 沙箱执行         │  │
│  │  + Agent 集成  │  契约   │                                │  │
│  └────────┬───────┘         └────────────────────────────────┘  │
│           │ REST API                                             │
│           ▼                                                      │
│  ┌────────────────┐                                              │
│  │  前端           │                                              │
│  │  Web UI        │                                              │
│  └────────────────┘                                              │
└─────────────────────────────────────────────────────────────────┘
```

| 单元 | 范围 | 工时（单人） | 输出价值 |
|---|---|---|---|
| **后端 A** | 数据层、CRUD、缓存、Tier 0、Agent 插桩 | 3 周 | Tier 0 完全可用，模型可读到 SKILL.md |
| **后端 B** | Zip 解析、签名、扫描、沙箱、出网代理、Marketplace | 4 周 | Tier 1/2 可用，含脚本执行 |
| **前端** | 列表、Tier 0 编辑器、详情、导入、挂载、市场 | 3 周 | UI 完整 |

**A、B、前端可三人并行**，前后总工时 ~4 周（取最长链路）。

---

## 2. 后端 A ↔ 后端 B 接口契约（最关键）

### 2.1 接口定义位置

下列接口由 **后端 A 定义并实现初版（含 stub）**，**后端 B 在 M4 阶段替换 stub 内的实现**。
**接口签名一旦冻结不再变动**，B 仅替换函数体。

```python
# api/core/skills/sandbox/executor.py — 由 Part A 创建桩文件，Part B 替换实现
class SkillSandboxExecutor:
    @classmethod
    def execute(
        cls,
        *,
        tenant_id: str,
        skill: "Skill",          # core.skills.entities.skill_entities.Skill
        script: str,
        args: dict,
        message_id: str | None,
    ) -> dict:
        """
        Part A 阶段（stub）：始终抛 SkillSandboxUnavailable
        Part B 阶段（实装）：调用 dify-sandbox HTTP，返回 {stdout, exit_code, duration_ms, ...}
        """
        ...


# api/core/skills/sandbox/health.py — 同上
class SandboxHealth:
    @classmethod
    def is_ready(cls) -> bool:
        """
        Part A 阶段：直接返回 False（让 skill_run 失败优雅降级）
        Part B 阶段：调用 dify-sandbox /health + 探针，缓存 30s
        """
        ...


# api/services/skill_service.py — 该方法由 Part A 创建，Part B 增加 Tier 1/2 分支
class SkillService:
    @classmethod
    def import_skill(
        cls,
        tenant_id: str,
        user_id: str,
        content_type: str,
        body: bytes,
        filename: str | None = None,
    ) -> "Skill":
        """
        Part A 阶段：仅支持 Tier 0（content_type=text/markdown 或 application/json）
                    其他类型抛 NotImplementedError("Tier 1/2 import requires Part B")
        Part B 阶段：增加 .difyskill zip 解析、签名校验、AST 扫描分支
        """
        ...
```

### 2.2 共享数据模型（不可变契约）

下列文件由 **Part A 定义**，Part B **只能读不能改**：

| 文件 | 内容 |
|---|---|
| `api/core/skills/entities/skill_entities.py` | `SkillFrontmatter` / `SkillPermissions` / `SkillRuntime` / `Skill` / `SkillMeta` |
| `api/core/skills/errors.py` | `SkillErrorCode` 枚举 + 异常类 |
| `api/models/skill.py` | SQLAlchemy 模型（Skill / SkillVersion / ...） |
| `api/core/skills/cache.py` | `SkillCache` Redis 操作 |

如 Part B 需要扩展枚举/字段，提交 issue 给 A 协调。

### 2.3 配置项分工

| 配置项 | 归属 | 文件 |
|---|---|---|
| `SKILLS_ENABLED` | A | `api/configs/feature/__init__.py` |
| `SKILL_MAX_PER_APP` | A | 同上 |
| `SKILL_PACKAGE_MAX_SIZE_BYTES` | B | 同上（B 阶段添加） |
| `SKILL_VERIFY_PUBLIC_KEY` | B | 同上 |
| `SKILL_EGRESS_PROXY_URL` | B | 同上 |
| `SKILL_EGRESS_HOSTNAME_ALLOWLIST` | B | 同上 |
| `SKILL_SANDBOX_IMAGE` | B | 同上 |

---

## 3. 后端 ↔ 前端 接口契约

### 3.1 OpenAPI 风格分组

前端按以下分组消费 API（详见前端文档 §3）：

| 分组 | Part A 提供 | Part B 提供 |
|---|---|---|
| Skill 列表/详情/状态 | ✅ | — |
| Tier 0 创建/编辑（`POST /skills`, `PUT /skills/{id}`） | ✅ | — |
| Tier 1/2 导入（`POST /skills/import` 含 .difyskill） | 桩（返回 422 not_implemented） | 真实现 |
| App 挂载（`POST /apps/{app_id}/skills`） | ✅ | — |
| 凭据配置 | ✅ | — |
| Marketplace | 桩（返回空列表） | 真实现 |
| 测试触发（`POST /skills/{id}/test`） | ✅ | — |

### 3.2 联调阶段

- **W2 末**：前端 + Part A 联调 Tier 0 全流程（创建 → 挂载 → Agent 调用）
- **W4 末**：前端 + Part B 联调 .difyskill 导入 + 扫描报告展示
- **W5**：三方联调 Marketplace + 沙箱执行

---

## 4. 实施时序

```
W1   W2   W3   W4   W5   W6
├────┼────┼────┼────┼────┼─────────────►

后端 A:
[数据库 + 实体]
    [SkillEngine + Cache]
        [Console API + Tier 0]
            [Agent Mixin + 锚点 PR]
                [集成 + 联调]

后端 B:
[沙箱加固 + 健康检查]
     [SkillPackager + 签名]
          [StaticScanner + 测试]
               [SandboxExecutor 实装]
                    [Egress 代理]
                         [Marketplace]

前端:
[基础脚手架 + API client]
     [列表 + 详情]
          [Tier 0 编辑器]      ← 重点
               [导入页]
                    [挂载 + 市场]
                         [联调]

里程碑:
  W2末: Tier 0 MVP 联调通过 ────────────────► 内部 demo
  W4末: Tier 2 沙箱基线通过                    ► 安全测试
  W6末: 完整方案 GA                             ► 灰度发布
```

---

## 5. P0 修复前置（W1 D1-D5）

下列修复由对应 Part 的工程师在 W1 第一周完成，**不修则方案有已知 bug**：

| ID | 归属 | 修复点 |
|---|---|---|
| P0-1 | B | `verify_manifest` separators 改 `(",",":")` |
| P0-2 | B | sandbox preflight.sh 完整化 |
| P0-3 | B | AST 扫描器增加 `_check_dynamic_bypass` |
| P0-4 | B | 解压前校验 namelist（路径穿越） |
| P0-5 | B | Envoy 配置 domains 字段去重 |
| P0-6 | A | Redis 限流改 Lua 脚本 |
| P0-7 | A | 在 base/fc/cot agent runner 植入锚点注释（独立 PR） |

---

## 6. 文档导航

| 文档 | 内容 | 受众 |
|---|---|---|
| `Skills实施手册-00-总览与协作契约.md` | 本文 | 全员 |
| `Skills实施手册-01-后端A-核心管理与Agent集成.md` | Part A 完整实施 | 后端 A |
| `Skills实施手册-02-后端B-安全流水线与沙箱.md` | Part B 完整实施 | 后端 B |
| `Skills实施手册-03-前端实施.md` | Web UI 完整实施 | 前端 |

---

## 7. 验收清单

### Part A 验收（W3 末）
- [ ] 数据库迁移上下可逆
- [ ] `SKILLS_ENABLED=true` 后 Agent 注入 L1 元数据
- [ ] `POST /skills` 接受 JSON body 创建 Tier 0 Skill
- [ ] 模型调用 `skill_open` → 返回 SKILL.md 正文
- [ ] 模型调用 `skill_run` → 返回 `sandbox_unavailable`（优雅降级）
- [ ] 全部 P0-6 / P0-7 已修
- [ ] 单测覆盖率 > 75%

### Part B 验收（W5 末）
- [ ] `.difyskill` 上传后正确判定 Tier 并落库
- [ ] 含 `os.system` 的恶意脚本被 AST 拦截
- [ ] 路径穿越 zip 在解压前被拦截
- [ ] 沙箱在老内核（CentOS 7 / kernel 3.10）启动通过 preflight
- [ ] `skill_run` 端到端跑通（含超时、OOM 测试）
- [ ] 出网请求经 Envoy 代理，非白名单拒绝
- [ ] 全部 P0-1~P0-5 已修
- [ ] 安全测试报告

### 前端验收（W3 末 Tier 0、W5 末完整）
- [ ] Tier 0 编辑器可创建并保存 Skill
- [ ] 详情页正确渲染 Markdown
- [ ] App 挂载流程含权限二次确认
- [ ] 扫描失败时正确展示 ScanReport
- [ ] i18n（中/英）覆盖所有新增文案
- [ ] 暗黑模式适配
- [ ] 关键路径 e2e 测试通过

---

> 三份实施手册之间的依赖关系是单向的：A → B、A → 前端。
> A 完成即可单独上线 Tier 0；B 完成上线 Tier 1/2；前端按节奏跟进。
> 这种拆分让"任何一方延期都不阻塞另两方"，是把整体风险降到最低的关键。
