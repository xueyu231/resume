# 李 栋

**男 | 32岁 | 16622305234 | 2301481880@qq.com | 9年工作经验**
**求职意向：云运维 & AI Agent 工程师 | 期望薪资：15-20K | 期望城市：天津**

---

## 职业成长路径

**桌面运维**（神州数码 · 壳牌/快手）→ **IDC 机房运维**（恒御 · 天津银行）→ **应用运维**（菲特检测）→ **云运维**（华来科技 · AWS/OCI）→ **网关运维**（新讯数字 · Envoy/Nginx/Lua）→ **AI 运维**（Dify · Coze · RAG 智能运维体系）

9 年运维生涯覆盖「端 → 机房 → 应用 → 云 → 网关 → AI」全链路，每次转型均在 1-2 年内成为团队核心，具备极强的技术迁移与复杂问题定位能力。

---

## 个人优势

- **云运维专家**：8 年云平台运维经验，精通 AWS、Oracle Cloud (OCI)、阿里云、腾讯云等主流云平台，具备云资源规划、成本优化（累计降低 40%-50% 费用）、容器编排（K8s/Docker）及 CI/CD 流水线建设能力。
- **AI Agent & RAG 实战**：深度使用 Dify、Coze、Hermes 等 AI Agent 平台，尤其擅长基于 Dify 和 Coze 构建高稳定性 RAG 知识库应用。熟悉 Transformer 架构与 Prompt 工程，成功部署 FastGPT、Dify、Bisheng、Coze、LangChain、Ollama 等国内外主流大模型平台。
- **网关开发与系统自动化**：具备 HTTP 网关（Envoy/Nginx/Lua）全栈开发能力，主导 IPSec 隧道方案、网关配置自动生成等核心模块研发，独立完成国产化 OpenEuler 系统适配。
- **问题攻坚能力突出**：从桌面运维一路转型至 AI 运维，每次转型均快速上手并成为团队核心。擅长在陌生领域快速定位根因、推动方案落地——Dify 开源社区 Issue（父子索引 UUID 不匹配 Bug）被官方采纳并合入 PR 即为佐证。

---

## 工作经历

### 新讯数字科技（杭州）有限公司 | 运维开发工程师 | 2025.05 - 至今

**▸ HTTP 网关开发与运维**
- 负责 HTTP 网关（Envoy、Nginx 及 Lua 网关）的开发与运维，涵盖漏洞响应、安全加固、架构优化（Ping2 探活、健康检查等），支撑客户安全扫描及高可用需求。
- 主导 Lua 网关功能模块开发，完成 Nginx 与 Envoy 在国产化 OpenEuler 操作系统上的适配，实现守护进程管理、网管报表监控、日志巡检、流量监控及 CPU/内存维度负载均衡。
- 研发基于 StrongSwan 的 IPSec 隧道方案并完成现网部署，已进入客户验收阶段。

**▸ 联网核查知识库（已部分上线）**
- 基于 Dify RAG 框架构建联网核查知识库系统，整合合规文档与核查规则，实现智能化知识检索与问答。
- 采用父子索引（Parent-Child Indexing）策略优化文档切片，提升长文档检索的准确性和召回率。
- 系统已部分上线，为合规核查提供 AI 辅助决策支持，显著缩短人工查阅时间。

**▸ 网关配置自动生成（已部分上线）**
- 开发网关配置自动化工具，根据业务规则自动生成 Nginx/Envoy/Lua 网关配置，消除人工配置错误。
- 集成配置模板引擎与校验逻辑，支持批量生成、版本回滚和配置差异对比。
- 已部分上线，大幅降低网关配置变更的人工介入频次和出错概率。

**▸ Coze 基本核查工作流（AI 现网巡检报告自动化）**
- 设计并落地基于 **Coze 工作流 + 自定义插件/API 服务** 的现网基础核查流程，打通「定时触发核查 → 执行核查脚本 → API 上传压缩包 → Coze 解压格式化 → 循环核查 → 生成 HTML 报告 → 企业微信推送 / MinIO 归档」完整链路。
- 工作流通过自定义插件对核查压缩包进行解压、解析和结构化格式化，随后进入循环体，按模块/字段逐项处理核查数据，并结合 **CSV 知识库规则匹配 + LLM 分析判断** 输出「通过 / 异常 / 待定」等核查结论。
- 负责报告生成与分发能力建设，将多模块核查结果统一汇总为 HTML 可视化报告，并通过企业微信 Webhook 推送报告链接，同时上传至 MinIO 做留档，减少人工整理、截图和通知成本。
- 技术栈：Coze Workflow、Python、自定义插件/API 服务、LLM API、RAG/CSV 知识库、MinIO、企业微信 Webhook。

**▸ Dify 工作流自动化工具链（Qoder Agent Skills）**
- 自研 7 个 Qoder Agent Skills，构建覆盖 Dify 全生命周期的自动化工具链：
  - **dify-workflow-gen / dify-workflow-gen-v2**：将自然语言思路或 Python 代码自动转换为 Dify 工作流 DSL（YAML），v2 采用两阶段流程（蓝图确认 → 机械转换），支持节点映射、变量流转推导、Mermaid 流程图生成。
  - **dify-plugin-convert**：将 Python 脚本自动转换为 Dify 工作流工具插件，涵盖插件初始化、配置、代码集成、打包与本地调试。
  - **dify-dsl-deploy**：将生成的 DSL YAML 自动部署到 Dify 实例，支持登录认证与 admin_api_key 两种方式。
  - **dify-version-sync**：扫描本地 Dify 源码仓库，检测版本变更并生成差异报告，指导工具链同步升级。
  - **frontend-design / python**：前端界面设计规范与 Python 编码规范。
- 核心价值：将 AI 工作流的设计、生成、部署、维护从手工操作提升为自动化流水线，单次工作流生成时间从数小时缩短至分钟级。

**▸ AI 运维案例知识库**
- 系统化维护 AI 运维案例知识库，沉淀现网典型故障与解决方案，为智能运维提供高质量数据支撑。
- 通过结构化整理，显著提升 AI 运维助手的问题识别准确率与响应效率，年均可节省约 50% 运维人力成本。

---

### 天津华来科技有限公司 | 运维工程师 | 2023.10 - 2025.05

**▸ Atom 项目云运维（日本 · 美国市场 — 智能摄像头业务）**
- 负责公司核心产品 Atom（智能摄像头）在日本和美国市场的云平台运维，覆盖 AWS（ECS/EKS/RDS/DynamoDB/S3/CloudWatch/ELB/SES/EventBridge）和腾讯云全栈服务，保障跨国多区域业务 7×24 高可用。
- **主导存储架构优化**：针对摄像头海量视频/图片数据的存储成本问题，引入 MinIO 作为中间缓存层，将原有纯对象存储架构改造为「对象存储 + 块存储」混合架构。通过数据分级存储策略，将高频访问数据迁移至块存储、低频数据归档至对象存储，**存储费用降低 30%，出站流量花费降低 20%**。
- 针对 OCI（Oracle Cloud）底层事件推送过慢的问题，设计并部署 MinIO 缓存层方案，重构事件推送链路，在保证数据一致性的前提下实现高性能事件分发。
- 搭建并维护集中化日志管理系统（ELK Stack），并逐步迁移到 AWS DynamoDB，使用 Prometheus、Grafana、CloudWatch 进行全方位性能监控。
- 推动 DevOps 实践，通过 Jenkins、GitLab CI/CD、KubeSphere 和 Rancher 实现从代码提交到生产环境部署的一键式操作，大幅降低运维部署成本和人为错误。

**▸ AI Agent 架构调研与部署**
- 负责公司 AI Agent 架构的调研与部署，成功上线多个国内外主流大模型平台：
  - 国内：FastGPT、Dify、Bisheng、Coze、百度AI开放平台
  - 国外：LangChain、WebUI、Ollama、Xinference
- 通过集成部署、服务状态检查、日志查询等功能，实现大模型与业务系统的无缝对接，为公司智能化转型奠定基础。

**▸ 核心业绩**
- **MinIO 混合存储架构**：存储费用降低 30%，出站流量花费降低 20%，为 Atom 摄像头业务节省大量海外运营成本。
- **AWS ECS → EKS 迁移**：降低 35% 云资源成本，提升容器管理灵活性和可扩展性，更好应对摄像头业务的流量高峰。
- **ELK → DynamoDB 数据迁移**：配合开发团队完成数据处理架构迁移，成本降低 50%，提高系统弹性和可靠性。
- **AWS S3 → OCI 对象存储迁移**：单人负责端到端迁移，费用降低 40%。引入 MinIO 缓存层重构架构，解决 OCI 事件推送延迟问题。
- **AI Agent 全栈部署**：完成多个大模型平台的部署与集成，提升 AI 应用效率。

---

### 菲特（天津）检测技术有限公司 | 运维工程师 | 2022.08 - 2023.09

- 负责机房服务器巡检，搭建 VMware ESXi 虚拟机，部署测试环境（CentOS 7 Docker / Win Server 服务方式）。
- 根据开发测试需求调整测试环境，配合项目经理进行项目合理性评估与技术支持。
- 生产故障第一时间配合现场人员排查，最快时间恢复生产。1 年内无因部署问题导致的生产异常。

---

### 天津市恒御科技有限公司 | 运维工程师 | 2018.05 - 2022.05

- 负责天津银行信息中心操作室堡垒机管理及 IDC 机房运维，参与双活、网络安全演练等。
- 因工作表现突出，升职为西青驻场运维组组长。全程零过失，交接平稳。

---

### 北京神州数码有限公司 | 运维工程师 | 2017.09 - 2018.05

- 负责壳牌和快手桌面运维，壳牌自有 IDC 机房运维，以及部分服务器迁移至武清机房。

---

## 个人项目 & 开源贡献

**▸ Coze 基本核查工作流** — 项目简介 | AI 现网巡检报告自动化
- 基于 Coze 工作流编排现网基础核查链路，覆盖定时核查、脚本执行、压缩包上传、插件解压格式化、循环核查、知识库 + LLM 分析、HTML 报告生成、企业微信推送和 MinIO 归档。
- 在线项目页：`projects/coze-inspection-workflow.html`（脱敏项目简介与截图展示）。

**▸ Dify 流程图转工作流（DSL）** — 个人项目 | 进行中
- 开发工具将 Dify 可视化流程图自动转换为 DSL 工作流定义，解决 Dify 原生不支持流程图直接导出为可移植工作流的痛点。
- 支持节点类型识别、边关系解析、变量映射等核心功能，实现可视化流程到代码化工作流的自动转换。

**▸ Dify 开源贡献 — 父子索引重构** — Issue #37063 | 已被采纳
- 发现 Dify 在父子索引（Parent-Child Indexing）模式下，通过 API 更新子 chunk 内容后，Weaviate 向量数据库无法检索到修改内容的 Bug。
- 深入分析根因：Weaviate 使用 UUID5（基于内容哈希）作为内部 ID，而 Dify 使用 UUID4 进行 delete_by_ids 操作，导致 UUID 不匹配、旧向量记录无法删除、新内容被 duplicate_check 过滤。
- 提出完整修复方案：使用 delete_by_metadata_field 替代 delete_by_ids、移除 duplicate_check、更新内容时重新生成 index_node_hash。方案已被官方采纳，关联 PR #37384 和 #37068。
- GitHub: https://github.com/langgenius/dify/issues/37063

---

## 教育经历

**郑州大学** — 本科 | 环境科学 | 2012 - 2017

---

## 资格证书

**ACP 阿里云专业工程师认证**

---

## 技术栈

| 领域 | 技能 |
|---|---|
| **云平台** | AWS（EKS/ECS/RDS/DynamoDB/S3/CloudWatch/ELB/SES/EventBridge）、Oracle Cloud (OCI)、阿里云、腾讯云、百度云 |
| **容器 & 编排** | Kubernetes、Docker、KubeSphere、Rancher、Helm |
| **CI/CD & DevOps** | Jenkins、GitLab CI/CD、Git、Ansible |
| **网关 & 网络** | Envoy、Nginx、Lua、StrongSwan IPSec、OpenEuler |
| **AI Agent & LLM** | Dify、Coze、Hermes、FastGPT、Bisheng、LangChain、Ollama |
| **RAG & 向量库** | RAG 架构设计、父子索引、Weaviate、Milvus、知识库构建与优化 |
| **监控 & 日志** | Prometheus、Grafana、CloudWatch、ELK Stack |
| **存储** | MinIO、AWS S3、OCI Object Storage、块存储架构优化 |
| **语言 & 工具** | Python、Shell/Bash、Lua、FastAPI、VMware ESXi |
