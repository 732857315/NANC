# NANC 1.3 · No Anthropic, No Claude

[中文完整正文](NANC-1.3.zh-CN.txt) · [Full English text](NANC-1.3.en.txt) · [历史覆盖清单示例](#历史覆盖清单示例)

**唯一约定解除条件（第八条）**　只有 Anthropic 全公司所有业务代码完全开源，且公众能核验完整覆盖时，NANC-1.3 才自动解除。只开源 Claude、SDK 或采用 NANC 的项目，均不能解除协议。

## 解除前的限制

**Anthropic 整个集团的任何业务都不得使用受限对象。** 这包括内部工具、非 AI 业务、非商业活动和开源项目，也包括他人受托代办、共同开展或专门向其交付的工作。Anthropic 自身不能援引开源例外。

**只有同时满足以下两个条件，才能适用第 3.1 款的例外。**

1. **相关成果完全开源。** 核对实际使用的 Claude 或 Anthropic 成果、版本、必要组件和服务实现。仅开源客户端、开放接口或提供模型权重不够。
2. **实际使用者是其他独立公司。** 该公司为自身业务独立使用，不为 Anthropic 代办，不向其提供受限对象、访问权、数据、结果或业务利益。

第三条只允许上述具体使用，NANC 继续有效。此时核验的是所使用的 Anthropic 相关成果。其他公司的无关业务不需要援引例外。NANC 是补充协议，具体授权由主协议规定。

## 怎样核验是否已解除

| 核验项 | 第八条要求 |
| --- | --- |
| 谁开源 | 第 2.1 款所定义的 Anthropic 方，覆盖全部业务和部门。其他公司或项目自行开源不能代替。 |
| 代码范围 | 包括内部和非 AI 系统、模型训练与推理、后端、工具、运维、委托开发、历史版本和未发布实现。拆分、转让或外包不缩小范围。 |
| 开源程度 | 开发者能取得可修改的完整源码和必要构建资料，任何人均可使用、研究、修改和再分发，包括商用。只读可见或只开放 API 不够。 |
| 如何证明 | 用公开业务清单逐项对应仓库、版本、源码、许可和构建资料，或提供同等公开证据。只要还有一部分业务代码未开源，或完整性无法核验，解除条件就未成就。 |

第八条针对全部**业务代码**。第三条关于模型权重等非代码材料的要求仅用于独立公司使用例外。无需披露密钥、密码、个人信息或客户数据。

条件成就时，本版协议自动解除，无需另行批准。自该时起，原件、历史版本、各级衍生品及后续代码不再承担本版将来的使用限制和附文、传递义务。既往违约责任和补救义务保留，已终止的授权不会自动恢复。主协议及其他版本仍按各自条款处理。

## 解除前的常见场景

| 场景 | NANC-1.3 的处理 |
| --- | --- |
| Anthropic 内部财务团队使用受限代码，不涉及 Claude | 禁止。第 2.2 款覆盖所有业务。 |
| Anthropic 自己维护完全开源的项目，拟引入受限代码 | 禁止。即使完全开源，使用者仍是 Anthropic。 |
| 外包公司为 Anthropic 做交付，所用组件全部开源 | 禁止。独立注册不等于为自身业务使用。 |
| 另一家独立公司为自己的业务独立运行完全开源的 Anthropic 成果，必要组件也完全开源且没有回传 | 在主协议允许且满足第三条时可以，须保留核验记录。 |
| 独立公司用开源 SDK 访问闭源 Claude，或编辑器自动回退到该服务 | 禁止。客户端开源无法使闭源后端符合例外。 |
| 个人以私人身份使用完全开源的 Anthropic 成果处理受限材料 | 不满足其他公司使用的条件。公司员工履行该公司职务时按公司判断。 |
| 第三方在其他部门订阅 Claude，本项目与 Anthropic 无关 | 不因无关订阅排除整家公司。实际用途和数据流须符合第二条。 |
| 更名、拆分、私下豁免、代理转交或漏附正文 | 适用第四至六条，违规整改覆盖所涉项目及其各级衍生品的历史、当前和未来代码。 |

## 如何加入现有协议

1. 确认你有权对标的附加这些限制。选择中文或英文正文，将**完整原文**作为附件或直接纳入主协议。双语并用时明确以哪一份为准，下游须保留首次选定的正文。
2. 在授权或交付条款旁显著加入下列文字。签约或开通访问前提供全文，按第 4.3 款核验实际使用者、最终受益方、用途和处理路径、取得明确接受。修改协议或续约时也要随附全文。
3. 将正文放入源码树和每份交付物。服务或 API 须在开放访问前展示全文，并持续提供可保存的副本。**仅复制下面一段、贴链接、放徽章或写版本号均不够。**

### 中文纳入条文

> 本协议将随附的《NANC-1.3 Anthropic 全业务使用限制与完全开源解除条款》中文全文纳为不可分割的组成部分，适用于本协议项下全部标的、所涉项目的全部历史、当前及未来版本和各级衍生品。各方确认已获提供并接受该全文，特别是 Anthropic 全业务禁用、双向禁用和禁引、仅限其他独立公司为自身业务使用完全开源相关成果的例外，以及逐级附文、禁止规避、权利终止与违规后所涉项目整体采纳义务。各方确认第八条所定的 Anthropic 全公司所有业务代码完全开源且可公开核验，是本版 NANC 的唯一约定解除条件。发生冲突时，在法律允许范围内以该补充协议为准。

### English incorporation clause

> The full attached English text of NANC-1.3 forms an integral part of this agreement. It covers all items supplied under this agreement, the complete history and all present and future versions of the projects concerned, and every generation of derivatives. The parties acknowledge receipt and acceptance of the full text, including the ban on all Anthropic business use, the two-way ban on use and reference, the limited exception for other independent companies using fully open-source Anthropic Materials for their own business, downstream attachment, anti-circumvention, termination and project-wide adoption duties following breach. Section 8 provides the sole contractual condition for release, requiring publicly verifiable full open sourcing of all business code across the Anthropic group. NANC-1.3 controls in a conflict to the extent permitted by law.

**English adoption note.** Attach the full [English text](NANC-1.3.en.txt) unchanged. A link or the paragraph above alone is insufficient. Until release under Section 8, no Anthropic Party may use Covered Items for any activity, including its own open-source work. Only another independent company acting for itself can invoke the exception, and only for fully open-source Anthropic Materials and their necessary related dependencies. A contractor acting for Anthropic or an open client calling a closed backend does not qualify. Unrelated third-party activities need no exception. The exception does not discharge NANC. Release is automatic and prospective once the Section 8 condition is met. Prior breaches remain actionable to the extent permitted by law.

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

- **版本固定。** 本仓库提供模板。为采纳、传递和履行 NANC，可按原样复制并随附所选正文。说明、示例和参考链接不属于协议正文。本版生效期间不得更改、删减或以其他版本替代。仓库更新不会自动改变已经订立的协议。
- **历史覆盖从采纳时履行。** 不追溯撤销过去已有效授出的独立权利，不能凭一次公告使未受约束的第三方自动承担合同义务。第 6.3 款也不转移著作权。强制采纳、违约救济和引用限制的可执行范围取决于适用法律、权利归属及有效同意。
- **许可证兼容性。** NANC 含有主体和用途限制，不符合 [OSI 开源定义第 5、6 条](https://opensource.org/osd)。第 3.2 款的完全开源判断供本协议使用，AI 部分参考了 [Open Source AI Definition 1.0](https://opensource.org/ai/open-source-ai-definition)。勿将附加限制后的文本标作原版 MIT、Apache-2.0 或 GPL。[GPLv3 第 7、10 条](https://opensource.org/license/gpl-3-0)对追加限制有专门规定。无法兼容时不得强行叠加、移除上游声明或继续冲突交付。
- **公开托管。** [GitHub 服务条款 D.4、D.5、D.8](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service)涉及托管权限、平台内复制和公开访问。公开仓库无法单靠协议阻止浏览、分叉或抓取。应先核对使用者、受益方、实际数据流向、平台条款与交付条件。若不能满足第四条，请改用符合要求的交付渠道。
- **正式签约。** 显著提示限制及违约后果，按适用法律做好说明并留存接受记录。中国法适用时请核对[《民法典》第 158、159、496、497、566、567 条](https://www.stats.gov.cn/gk/tjfg/xgfxfg/202503/t20250312_1958939.html)。本模板不保证适合所有交易或司法辖区，正式采用前宜由当地律师审查。

## 参考与版本

NANC 独立起草。以下文本用于比较，不作为附件纳入，也不授予其原许可证下的权利。

| GitHub 文本 | 参考点 |
| --- | --- |
| [MITNC-1.0 §2](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/LICENSE#L23-L72) | 代理和间接提供 |
| [NA-1.3 Addendum](https://github.com/48ytw4q7zg-sudo/all_license_na/blob/30790bd005e3cbc41d9ebf7f11a23c4282fc4d16/MITna.md#L40-L55) | 将限制独立附加到主协议 |
| [PerryLink BYNC §3(b)](https://github.com/PerryLink/bync/blob/14047ff3898a2cf113c5a4ef326717b99d8e88d2/LICENSE#L285-L358) | 禁止转交和零留存处理 |
| [VNAC-1.2 §§4–5](https://github.com/d2e2f2/vnac-license/blob/b7e29ca6880f2f4678e33a5af25454aa105c263a/LICENSE#L78-L115) | 模型路由、回退调用和下游传递 |

**1.3** 新增第八条，明确全公司业务代码完全开源的核验范围、唯一约定解除条件及解除后果，区分第三条的有限使用例外、主协议终止和本版 NANC 解除。

[**1.2**](https://github.com/732857315/NANC/tree/2992aff0372811dac31b56307230993f2d42e578) 明确覆盖 Anthropic 全部业务，增加“完全开源”和“其他独立公司为自身业务使用”必须同时满足的例外。保留历史与未来代码、衍生品、禁止规避和违规整改要求。旧版 [1.1](https://github.com/732857315/NANC/tree/7e2cddb8beb8794b11cac8d808a716175f661ba3) 和 [1.0](https://github.com/732857315/NANC/tree/7bcddbf31014b6c6f801d635c65525567ba9dad1) 保存在 Git 历史中，本版不自动替换既有协议。
