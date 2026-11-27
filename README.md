# B2B市场白皮书撰写智能体

面向 B2B 科技产品营销的白皮书制作技能，覆盖需求澄清、资料研究、开篇策划、正文写作、图表与品牌排版、修订以及最终文件检查。

## 能做什么

- **问清方向**：每轮聚焦 1–3 个关键问题，明确读者、使用场景和希望推动的决策；已有答案不重复问。
- **寻找证据**：从已有资料出发，进行中英文检索，追溯原始来源，核对统计口径，补查相反证据。
- **策划开篇**：根据研究提出有依据的切入点，说明读者关联、正文过渡和推荐理由；需要时附开头示例。
- **完成写作**：组织逐页论点、产品机制、案例与评估，保持事实、推论和产品阶段清晰。
- **设计与排版**：统一品牌、字体、图表语义及页面结构，保留可编辑源文件。
- **修订与交付**：同步正文、卡片、图内文字和最终 PDF，检查引用、页面、字体与内容完整性。

## 开始使用

技能入口是 [SKILL.md](skills/produce-b2b-whitepaper/SKILL.md)。将完整的 `skills/produce-b2b-whitepaper/` 文件夹导入支持该技能格式的工具，并保留 `references/`、`assets/` 和 `agents/` 的相对路径。

在已加载该技能的环境中，可以使用以下提示：

> 请使用 $produce-b2b-whitepaper，先阅读我提供的材料，针对方向缺口问我几个关键问题，再检索权威资料，提出适合白皮书开篇的切入点。暂不写全文。

> 请使用 $produce-b2b-whitepaper，制作面向企业 CIO 的白皮书，用于销售交流。先明确核心问题与证据，再完成正文、排版、PDF 和可编辑源文件。

> 请使用 $produce-b2b-whitepaper，将这批修订同步到正文、数据卡片、图中文字和最终 PDF，保留其他已确认内容。

具体的联网研究、文件生成、图片处理及最终检查由执行环境提供相应工具。本仓库提供技能、模板和素材，不包含独立的模型服务或文档渲染程序。

## 内容导航

| 文件或目录 | 用途 |
| --- | --- |
| [技能主文件](skills/produce-b2b-whitepaper/SKILL.md) | 任务识别、资料导航与完整执行流程 |
| [关键提问与资料检索](skills/produce-b2b-whitepaper/references/discovery-and-research.md) | 分阶段问法、检索问题、核验与开篇选择 |
| [写作与证据](skills/produce-b2b-whitepaper/references/editorial-and-evidence.md) | 论证、统计口径、产品能力、案例、测试与引用 |
| [视觉与排版](skills/produce-b2b-whitepaper/references/design-system.md) | 封面、内页、字体、架构图及图表设计 |
| [修订与成品检查](skills/produce-b2b-whitepaper/references/revision-and-delivery.md) | 修改联动、导出验证与交付检查 |
| [项目与交接模板](skills/produce-b2b-whitepaper/references/templates.md) | 简报、决策、检索、来源、页面与交接记录 |
| [凡泰极客项目配置](skills/produce-b2b-whitepaper/references/finogeeks-profile.md) | 品牌示例、历史制作经验及术语维护 |
| [assets](skills/produce-b2b-whitepaper/assets/) | 项目参数模板、品牌配色、Logo、图标与封面背景 |
| [agents/openai.yaml](skills/produce-b2b-whitepaper/agents/openai.yaml) | 技能显示名称、介绍和默认调用提示 |

## 适配其他品牌

按当前项目替换品牌、产品名称、Logo、字体、色彩、读者与交付要求。凡泰极客配置中的页数、产品占比和历史案例是可调整的示例；新项目应重新核验当前产品资料与外部来源。

## 许可证

本仓库内容采用 [MIT License](LICENSE)。
