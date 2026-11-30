# B2B市场白皮书撰写智能体

**当前版本：2026.11.30**

面向 B2B 科技产品营销的白皮书制作技能，覆盖需求澄清、资料研究、开篇策划、正文写作、整书精简与独立评审、图表与品牌排版、修订以及最终文件检查。

## 能做什么

- **问清方向**：每轮聚焦 1–3 个关键问题，明确读者、使用场景和希望推动的决策；已有答案不重复问。
- **寻找证据**：从已有资料出发，进行中英文检索，追溯原始来源，核对统计口径，补查相反证据。
- **策划开篇**：根据研究提出有依据的切入点，说明读者关联、正文过渡和推荐理由；需要时附开头示例。
- **规划内容**：明确议题边界、章节职责和篇幅分配，按项目配置企业实践比例。
- **完成写作**：组织完整论证、产品机制与企业实践，解释背景、投入、任务过程和结果。
- **保留重点**：记录用户要求保留的数字、定义和观点，精简、重写与排版后核对最终文件。
- **整书编辑**：压缩重复内容，从读者价值、结构、证据、案例、中文和呈现六个维度重新评审。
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
| [企业实践案例](skills/produce-b2b-whitepaper/references/enterprise-case-study.md) | 背景、团队投入、工作过程、实测与估算、案例占比 |
| [整书编辑与评审](skills/produce-b2b-whitepaper/references/editorial-review.md) | 精简、章节分工、六维评审和中文表达 |
| [视觉与排版](skills/produce-b2b-whitepaper/references/design-system.md) | 封面、内页、字体、架构图及图表设计 |
| [修订与成品检查](skills/produce-b2b-whitepaper/references/revision-and-delivery.md) | 修改联动、导出验证与交付检查 |
| [项目与交接模板](skills/produce-b2b-whitepaper/references/templates.md) | 简报、决策、检索、来源、页面与交接记录 |
| [凡泰极客项目配置](skills/produce-b2b-whitepaper/references/finogeeks-profile.md) | 品牌示例、历史制作经验及术语维护 |
| [assets](skills/produce-b2b-whitepaper/assets/) | 项目参数模板、品牌配色、Logo、图标与封面背景 |
| [agents/openai.yaml](skills/produce-b2b-whitepaper/agents/openai.yaml) | 技能显示名称、介绍和默认调用提示 |

## 本版更新

- 增加章节职责与篇幅预算，明确案例占比的统计口径。
- 增加关键内容保留清单，防止精简和重排遗漏用户要求。
- 补充当代研究、经典理论和实践记录的证据分工。
- 增加企业实践写法、整书精简及六维独立评审。
- 允许连续正文自然跨页，取消固定每页段落数和强制页底总结。
- 分离通用方法、品牌风格和历史项目参数。

调用名称保持 `$produce-b2b-whitepaper`。已导入旧版的工具需要用新版文件更新；仓库更新本身不会自动替换各工具中的已安装副本。

## 适配其他品牌

按当前项目替换品牌、产品名称、Logo、字体、色彩、读者与交付要求。凡泰极客配置中的页数、产品占比和历史案例是可调整的示例；新项目应重新核验当前产品资料与外部来源。

## 许可证

本仓库内容采用 [MIT License](LICENSE)。
