# NANC · No Anthropic, No Claude

**NANC-1.1 是一份可嵌入许可、合同和服务条款的补充协议。** 它限制谁可以取得授权、哪些工具可以处理受限对象，以及原件和历代衍生品应随附的条款。具体授予哪些权利，由主协议规定。

[中文完整正文](NANC-1.1.zh-CN.txt) · [Full English text](NANC-1.1.en.txt) · [历史覆盖清单示例](#历史覆盖清单示例)

> **采用前请注意**　公司任何部门采购、集成或使用 Claude，整个公司即被排除，即使与本项目无关。任何违反 NANC 的行为都会触发第 6.3 款，要求受约束的违规方为所涉项目整体及每一代衍生品补附 NANC，覆盖历史提交、当前版本和未来代码。补附不会恢复已终止的授权。

## 如何加入现有协议

1. 确认你有权对标的附加这些限制。选择中文或英文正文，将**完整原文**作为附件或直接纳入主协议。双语并用时明确以哪一份为准，下游须保留首次选定的正文。
2. 在授权或交付条款旁显著加入下列文字。签约或开通访问前提供全文，按第 4.3 款核验资格、取得接受。修改协议或续约时也要随附全文。
3. 将正文放入源码树和每份交付物。服务或 API 须在开放访问前展示全文，并持续提供可保存的副本。**仅复制下面一段、贴链接、放徽章或写版本号均不够。**

### 中文纳入条文

> 本协议将随附的《NANC-1.1 禁止 Anthropic 与 Claude 相关主体使用的补充协议》中文全文纳为不可分割的组成部分，适用于本协议项下全部标的、所涉项目的全部历史、当前及未来版本和各级衍生品。各方确认已获提供并接受该全文，特别是其中的主体排除、双向禁用和禁引、逐级附文、禁止规避、权利终止及违规后项目整体采纳义务。发生冲突时，在法律允许范围内以该补充协议为准。

### English incorporation clause

> The full attached English text of NANC-1.1 (No Anthropic, No Claude) forms an integral part of this agreement. It covers all items supplied under this agreement, the complete history and all present and future versions of the projects concerned, and every generation of derivatives. The parties acknowledge receipt and acceptance of the full text, particularly its exclusions, two-way restrictions on use and reference, downstream attachment, anti-circumvention, termination and project-wide adoption duties following breach. NANC-1.1 controls in a conflict to the extent permitted by law.

**English adoption note.** Attach the entire [English text](NANC-1.1.en.txt) unchanged. A link or the paragraph above alone is insufficient. A purchase, integration or use of Claude anywhere in an organization excludes that organization, even on unrelated work. Every breach by a bound party requires adoption across each affected project, including past commits and future code. Review third-party rights, prior grants and applicable law before adoption.

## 如何判断

| 场景 | NANC-1.1 的处理 |
| --- | --- |
| 人事部门购买 Claude 席位但未启用，研发部门想用项目 | 同一公司整体被排除。第 2.2(c) 款 |
| 员工在家自费使用 Claude | 纯私人活动不单独归于雇主。办公司业务则计入，个人也不能把受限资料交给 Claude。第 2.3、3.3 款 |
| IDE 自动回退到 Claude，或 Claude Code 改接其他模型 | 处理受限内容仍被禁止，即使关闭训练和留存。第 2.1、3.3 款 |
| 项目调用关联非开源 AI，或关联非开源项目仅在文档中引用本项目 | 两个方向都禁止。链接引证、依赖、SDK、训练、评测和生成结果也受限。第 2.4、3.4、3.5 款 |
| 第三方产品闭源，与 Anthropic 和 Claude 均无产品或技术关联 | 单凭闭源不触发双向禁令。仍须另查提供者和接收者的资格及实际数据去向。第 2.2 至 2.5 款、第三条 |
| 分支再次派生，打包成镜像、硬件固件或托管服务 | 每一级均须完整附文。更名、转授权、私下豁免或拆分交易不能解除限制。第四、五条 |
| 只漏附了一份发行包的正文 | 同样触发违约处理，须停止违规供给并落实所涉项目整体整改。补发附件不会自动恢复权利。第六条 |

## 历史覆盖清单示例

将下表按实际情况填写，与正文一同保存、提供和更新。每个仓库、已迁移仓库、分支、标签及独立归档应能定位到具体内容。无需重写 Git 历史。

| 栏目 | 填写内容 |
| --- | --- |
| 项目与仓库 | 项目名、仓库位置、曾用名、迁移来源和采纳日期 |
| 历史范围 | 每个分支和标签对应的完整提交标识及其全部祖先，另列无法从这些引用到达的历史提交和归档 |
| 旧版交付 | 旧版快照、安装包、镜像、模型、数据和文档的版本、校验值、随附正文位置 |
| 后续增量 | 新增提交范围、新分支、后续版本、衍生品和各自的正文位置 |
| 违规整改 | 所涉项目、上下游通知、停用与隔离记录、补附清单、复核日期和证据 |

单独交付旧提交时，将原始快照与 NANC 全文放入同一交付包。不能只让接收方去最新分支找协议。无法合法追加条款的第三方部分须保留其原有权利声明，按第 6.4 款停止相关使用和供应、隔离或移除冲突部分。

## 适用边界

- **版本固定。** 本仓库提供模板。为采纳、传递和履行 NANC，可按原样复制并随附所选正文。说明、示例和参考链接不属于协议正文。首次采纳后不得更改、删减或以其他版本替代。仓库更新不会自动改变已经订立的协议。
- **历史覆盖从采纳时履行。** 不追溯撤销过去已有效授出的独立权利，不能凭一次公告使未受约束的第三方自动承担合同义务。第 6.3 款也不转移著作权。强制采纳、违约救济和引用限制的可执行范围取决于适用法律、权利归属及有效同意。
- **许可证兼容性。** 采用本限制后的项目许可不符合 [OSI 开源定义第 5 条](https://opensource.org/osd)。第 2.4 款的开源判断供本协议使用，AI 部分参考了 [Open Source AI Definition 1.0](https://opensource.org/ai/open-source-ai-definition)。勿将附加限制后的文本标作原版 MIT、Apache-2.0 或 GPL。[GPLv3 第 7、10 条](https://opensource.org/license/gpl-3-0)对追加限制有专门规定。无法兼容时不得强行叠加、移除上游声明或继续冲突交付。
- **公开托管。** [GitHub 服务条款 D.4、D.5、D.8](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service)涉及托管权限、平台内复制和公开访问。公开仓库无法单靠协议阻止浏览、分叉或抓取。应先核对平台及集成商的资格、平台条款与交付条件。若不能满足第四条，请改用符合要求的交付渠道。
- **正式签约。** 显著提示限制及违约后果，按适用法律做好说明并留存接受记录。中国法适用时请核对[《民法典》第 496、497 条](https://www.spp.gov.cn/zdgz/202006/t20200602_463886.shtml)。本模板不保证适合所有交易或司法辖区，正式采用前宜由当地律师审查。

## 参考与版本

NANC 独立起草。以下文本用于比较，不作为附件纳入，也不授予其原许可证下的权利。

| GitHub 文本 | 参考点 |
| --- | --- |
| [MITNC-1.0 §2](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/LICENSE#L23-L72) | 主体排除、代理和间接提供 |
| [NA-1.3 Addendum](https://github.com/48ytw4q7zg-sudo/all_license_na/blob/30790bd005e3cbc41d9ebf7f11a23c4282fc4d16/MITna.md#L40-L55) | 将限制独立附加到主协议 |
| [PerryLink BYNC §3(b)](https://github.com/PerryLink/bync/blob/14047ff3898a2cf113c5a4ef326717b99d8e88d2/LICENSE#L285-L358) | 主体资格变化、禁止转交和零留存处理 |
| [VNAC-1.2 §§4–5](https://github.com/d2e2f2/vnac-license/blob/b7e29ca6880f2f4678e33a5af25454aa105c263a/LICENSE#L78-L115) | 模型路由、回退调用和下游传递 |

**1.1** 加入关联非开源 AI 与项目的双向禁用、禁引，明确历史及未来代码覆盖和违规后项目整体采纳。**1.0** 为早期文本，保留在 [Git 历史](https://github.com/732857315/NANC/tree/7bcddbf31014b6c6f801d635c65525567ba9dad1)，不作为本版附件。
