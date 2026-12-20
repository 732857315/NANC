# NANC 1.4 · No Anthropic, No Claude

[中文完整正文](NANC-1.4.zh-CN.txt) · [Full English text](NANC-1.4.en.txt) · [纳入条文与恢复提示](#纳入条文与恢复提示) · [历史覆盖清单示例](#历史覆盖清单示例)

**限制生效时，Anthropic 整个集团的任何业务都不得使用受限对象。** 内部工具、非 AI 业务、开源项目、非商业活动、受托开发和专门为其交付的工作均在内。NANC 是补充协议，主协议决定具体授予哪些权利。

**唯一约定解除条件**是 Anthropic 全公司所有业务代码完全开源且公众能够核验完整覆盖。任一业务重新闭源、新增闭源实现或完整覆盖不再可核验时，限制自动恢复。解除期间仍须向下游提示恢复机制并取得明确接受。

## 三种情形

| 情形 | 判断依据 | 适用结果 |
| --- | --- | --- |
| 独立公司使用例外 | 其他独立公司为自己的业务使用完全开源的相关成果，两个条件均满足 | 仅放行第 2.5 款规定的具体使用和引用。NANC 继续有效，Anthropic 自身不能援引。 |
| 全公司达标 | Anthropic 全部业务代码均符合第 8.1 至 8.4 款，公众可核验 | 实质限制自动解除。依第 8.5 款保留固定版本、恢复提示、接受和记录要求。 |
| 达标后重新闭源 | 第 8.6 款所列事实发生 | 自动恢复，约束恢复后的新行为和仍在持续的使用。解除期间合法完成的交付不追溯。 |

第三条核验接入前实际所用的 Anthropic 成果，包括本地修改、必要依赖和运行后端。组合后仅因附带 NANC 产生的限制不影响上游资格。第八条核验全公司业务代码。第三条对模型权重等非代码材料的要求仅用于使用例外。

## 纳入条文与恢复提示

1. 核实有权附加限制，并检查主协议、上游许可及平台条款。选择中文或英文全文，双语并用时明确以哪一份为准。下游沿用首次选定的正文。
2. 限制生效时，将原文作为附件或纳入主协议，显著提示主要限制、违约后果和恢复条件。向特定对象交付前核验使用者、最终受益方、用途和处理路径。依法保存接受主体、正文版本、时间及接受方式。
3. 将全文随源码、安装包、镜像等一同交付。服务与 API 在开放访问前展示全文并提供可保存副本。仅复制下面的纳入条文或提供网址无法替代正文。

### 中文纳入条文

> 随附的《NANC-1.4 Anthropic 全业务使用限制、完全开源解除与恢复条款》中文全文为本协议不可分割的组成部分，适用于本协议全部标的、相关项目的全部历史、现有及未来版本和各级衍生品。各方确认已取得并接受该全文，特别是全业务禁用、双向禁用和禁引、独立公司使用例外、逐级附文、禁止规避、权利终止与项目整体整改义务，以及第八条的自动解除和自动恢复机制。冲突时在法律允许范围内以该补充协议为准。

### English incorporation clause

> The attached English text of NANC-1.4 forms an integral part of this agreement and covers all items supplied, the entire history of the projects involved, current and future versions and every generation of derivatives. The parties acknowledge receipt and acceptance of the full text, including the ban on all Anthropic business use, restrictions in both directions, the independent-company exception, downstream attachment, anti-circumvention, termination of rights, project-wide remedies and automatic release and reinstatement under Section 8. NANC-1.4 controls in a conflict to the extent permitted by law.

### 解除期间的下游提示

仅在已核验解除条件时使用。实际交付时随附固定全文，或同时提供可保存该版本全文的持久链接。提示本身不能替代接受。请将接受动作和记录纳入签约或开通流程。

> 本次授权适用 NANC-1.4 第 8.5 款。实质限制现已解除。若 Anthropic 任一业务重新闭源或完整开源条件不再满足，限制将自动恢复，适用于届时新发生和持续的使用。本人或本人获授权代表的接收方已取得固定版本全文，明确接受恢复时适用该全文，并将在向下游提供时传递同一提示、取得明确接受并留存记录。

> This grant is subject to Section 8.5 of NANC-1.4. Substantive restrictions are currently lifted. If any Anthropic business code becomes closed again or the full open-source condition otherwise ceases to hold, restrictions automatically resume for new and continuing conduct. I have obtained the fixed text and, for myself or the Recipient I am authorized to represent, expressly accept its application upon reinstatement and agree to pass on this notice, obtain express acceptance and retain records downstream.

### 正文校验

以下为仓库原文件的 SHA-256，按 UTF-8 和 LF 换行计算。签约时保存所选附件，使用指向具体提交的固定链接，避免只指向会变化的主分支。

| 文件 | SHA-256 |
| --- | --- |
| [NANC-1.4.zh-CN.txt](NANC-1.4.zh-CN.txt) | `5bf543b41f71024361557dd3e45c50e0c36b885169e69ac2a1b257da1eb384d7` |
| [NANC-1.4.en.txt](NANC-1.4.en.txt) | `2413fe0478e7585e7ce3e124acbfabbc0b62349dbe9cf1caac3e5493c0ba0136` |

## 适用示例

| 场景 | 处理 |
| --- | --- |
| Anthropic 自己维护开源项目，或请独立承包商开发内部财务工具 | 限制生效时均禁止，见第 2.2、2.3 款。 |
| 一家独立公司为自己使用完全开源的 Anthropic 组件，组合后仅因 NANC 新增限制 | 按第 3.1 至 3.3 款核验接入前的组件及真实依赖，组合整体仍须遵守 NANC。个人私人使用不符合公司例外。 |
| 开源客户端实际调用闭源 Claude，或编辑器自动回退到该服务 | 不符合例外。只列有未启用的可选模型、其他部门另有无关订阅，不单独触发禁令。 |
| 技术评论列明名称和资料出处 | 按第 2.7 款限于必要引用。借评论名义接入服务、运行实现或发送代码仍受禁。 |
| 匿名访客查看或 Fork | 不自动视为接受，也不因此从 NANC 获得许可。独立法定或平台权利另行判断。 |
| 平台按用户请求自动生成采纳前的快照，或在恢复后生成解除期间合规形成的快照 | 满足第 4.5 款且无法改包时，可在同仓库或历史入口显著提供完整正文和版本映射。仍须满足接受和禁用要求。 |
| 提供者主动发送该旧提交的下载直链 | 属于主动交付，须逐包附文。平台原始压缩包没有正文时，应另行合法打包或改用受控渠道。 |
| 发行商漏附后已无权复制旧包 | 停供、返还或删除，另送全文和版本清单并留证。不得擅自重建旧包。可合法控制部分仍须整体整改。 |
| 解除前漏附，解除期间发布新版本 | 既有责任和到期补救仍在。新交付按第 8.5 款办理，旧违约不会单独延长新版本逐包附全文的义务。 |
| 一处源码链接临时下线，公开镜像仍可完整核验 | 不单凭单点故障认定恢复。若最初隐瞒了闭源部分，条件从未成就。 |
| 解除后新增闭源后端 | 自事实发生时恢复。停止不合规的持续使用，恢复受控正文与清单，再提供前核验、附文和取得接受。 |

## 核验与争议

核验解除时，将公开业务清单逐项对应到版本、仓库、许可、源码和构建资料，覆盖内部系统、非 AI 业务、训练与推理、后端、运维、委托开发、历史版本和未发布实现。仅开源 Claude、某个 SDK 或采纳 NANC 的项目均不够。无须公开真实密钥、密码、个人信息或客户数据。

主张解除者提供完整覆盖证据。主张恢复者应指明业务、版本、时间及具体反证。保留书面往来，按第 8.8 款复核。仅有异议不改变适用状态。出现具体反证且无法证明仍满足条件时，暂停依赖解除的争议行为。主协议有争议解决程序的，依其处理。

## 历史覆盖清单示例

将下表按实际情况填写，与正文一同保存、提供和更新。每个仓库、已迁移仓库、分支、标签及独立归档应能定位到具体内容。无需重写 Git 历史。

| 栏目 | 填写内容 |
| --- | --- |
| 项目与仓库 | 项目名、仓库位置、曾用名、迁移来源和采纳日期 |
| 历史范围 | 每个分支和标签对应的完整提交标识及其全部祖先，另列无法从这些引用到达的历史提交和归档 |
| 旧版交付 | 旧版快照、安装包、镜像、模型、数据和文档的版本、校验值、随附正文位置 |
| 后续增量 | 新增提交范围、新分支、后续版本、衍生品和各自的正文位置 |
| 违规整改 | 所涉项目、上下游通知、停用与隔离记录、补附清单、复核日期和证据 |

主动重发旧提交时，将快照与完整正文放在同一交付包。禁止为整改而越权持有、复制或重发。按第 6.2 至 6.5 款记录处置方式和通知结果。若平台无法同时满足附文、接受与使用限制，应使用可控的交付渠道。

## 适用边界

- **版本固定。** 本仓库提供模板。为采纳、传递和履行 NANC，可按原样复制并随附所选正文。说明、示例和参考链接不属于协议正文。本版生效期间不得更改、删减或以其他版本替代。仓库更新不会自动改变已经订立的协议。
- **历史覆盖从采纳时履行。** 不追溯撤销过去已有效授出的独立权利，不能凭一次公告使未受约束的第三方自动承担合同义务。第 6.3 款也不转移著作权。强制采纳、违约救济和引用限制的可执行范围取决于适用法律、权利归属及有效同意。
- **许可证兼容性。** NANC 含有主体和用途限制，不符合 [OSI 开源定义第 5、6 条](https://opensource.org/osd)。第 3.2 款的完全开源判断供本协议使用，AI 部分参考了 [Open Source AI Definition 1.0](https://opensource.org/ai/open-source-ai-definition)。勿将附加限制后的文本标作原版 MIT、Apache-2.0 或 GPL。[GPLv3 第 7、10 条](https://opensource.org/license/gpl-3-0)对追加限制有专门规定。无法兼容时不得强行叠加、移除上游声明或继续冲突交付。
- **公开托管。** [GitHub 服务条款 D.4、D.5、D.8](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service)涉及托管权限、平台内复制和公开访问。公开仓库无法单靠协议阻止浏览、分叉或抓取。[GitHub 自动生成的源码归档](https://docs.github.com/en/repositories/working-with-files/using-files/downloading-source-code-archives)按所选提交生成，不会自动加入后来新增的正文。应先核对使用者、受益方、实际数据流向、平台条款与交付条件。若不能满足第四条，请改用符合要求的交付渠道。
- **正式签约。** 显著提示限制及违约后果，按适用法律做好说明并留存接受记录。中国法适用时请核对[《民法典》第 158、159、465、496、497、566、567 条](https://www.stats.gov.cn/gk/tjfg/xgfxfg/202503/t20250312_1958939.html)。引用边界可参见[《著作权法》第 24 条](https://www.ncac.gov.cn/xxfb/flfg/flfg_532/202103/t20210309_50530.html)。本模板不保证适合所有交易或司法辖区，正式采用前宜由当地律师审查。

## 参考与版本

NANC 独立起草。以下文本用于比较，不作为附件纳入，也不授予其原许可证下的权利。

| GitHub 文本 | 参考点 |
| --- | --- |
| [MITNC-1.0 §2](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/LICENSE#L23-L72) | 代理和间接提供 |
| [NA-1.3 Addendum](https://github.com/48ytw4q7zg-sudo/all_license_na/blob/30790bd005e3cbc41d9ebf7f11a23c4282fc4d16/MITna.md#L40-L55) | 将限制独立附加到主协议 |
| [PerryLink BYNC §3(b)](https://github.com/PerryLink/bync/blob/14047ff3898a2cf113c5a4ef326717b99d8e88d2/LICENSE#L285-L358) | 禁止转交和零留存处理 |
| [VNAC-1.2 §§4–5](https://github.com/d2e2f2/vnac-license/blob/b7e29ca6880f2f4678e33a5af25454aa105c263a/LICENSE#L78-L115) | 模型路由、回退调用和下游传递 |

**1.4** 增加重新闭源后自动恢复、争议举证、接入前的开源判断、独立评论引用、平台历史快照、明确接受及合法补救规则。旧协议不自动升级。

[**1.3**](https://github.com/732857315/NANC/tree/d5cacdd4363965b56644a5f16f32bf9dbc75ee8e) 新增第八条，明确全公司业务代码完全开源的核验范围、唯一约定解除条件及解除后果，区分第三条的有限使用例外、主协议终止和本版 NANC 解除。

[**1.2**](https://github.com/732857315/NANC/tree/2992aff0372811dac31b56307230993f2d42e578) 明确覆盖 Anthropic 全部业务，增加“完全开源”和“其他独立公司为自身业务使用”必须同时满足的例外。保留历史与未来代码、衍生品、禁止规避和违规整改要求。旧版 [1.1](https://github.com/732857315/NANC/tree/7e2cddb8beb8794b11cac8d808a716175f661ba3) 和 [1.0](https://github.com/732857315/NANC/tree/7bcddbf31014b6c6f801d635c65525567ba9dad1) 保存在 Git 历史中，本版不自动替换既有协议。
