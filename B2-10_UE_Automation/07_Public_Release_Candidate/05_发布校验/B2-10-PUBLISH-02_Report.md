# B2-10-PUBLISH-02 · 公开候选包审计

**PUBLISH_02_PASS** · 2027-01-02 · 仅通过候选包范围及完整性检查。待总控审核，未暂存、未提交、未推送。

建议仅按[发布白名单](../PUBLIC_RELEASE_WHITELIST.md)的 21 条 INCLUDE 精确路径交付。原档案的 28 条 EXCLUDE 不在候选包内。禁止将上级目录作为发布集合。此结论不授予第三方材料再分发许可。

## 一、发布范围与校验规则

[公开索引](../PUBLIC_RELEASE_INDEX.md)列出全部候选文件。下表路径相对候选目录。SANITIZED 即 PUBLIC_AFTER_SANITIZATION，共 15 份。PUBLIC 共 6 份，含表中 3 份新编文档、本报告、白名单和校验清单。后三份由本轮审计产生，无原始副本。白名单记录本报告摘要，[校验清单](SHA256SUMS.txt)覆盖其余 20 份文件，包括白名单，清单自身的实测值由独立回执交付。

来源编号对应第二节原件与原始 SHA-256。多来源摘编保留所列结论，未复制完整记录。原始五份核心文件 S01–S05 均与既有回执基准相符。

| 候选文件 | 分类 | 来源 | 改动、原因及技术影响 | 候选 SHA-256 |
|---|---|---|---|---|
| [01_建设纪实/B2-10_UE自动化施工系统建设纪实_Reconstruction.md](../01_建设纪实/B2-10_UE自动化施工系统建设纪实_Reconstruction.md) | SANITIZED | S08 | 明确重建身份，去除精确日志时刻以免关联会话，改用包内链接。保留事件先后与结论。 | `FDCD2F7EF480EB321CFB5D2B11E051EA4C6AAE9827F3569F24A9BE764E90CBD8` |
| [02_技术基线/B2-10_Automation_Capability_Matrix_V1.0.1.md](../02_技术基线/B2-10_Automation_Capability_Matrix_V1.0.1.md) | SANITIZED | S02 | 以 E 编号和任务代替会话标识与行号，概括报错及测试资产名，防止定位私人环境。保留工具名、等级、证据顺序与限制。 | `81EB63CF5E56605FBE23099C62FE3A55DD268F0E6DAFB0F79C6739E5D9610965` |
| [02_技术基线/B2-10_Matrix_Revision_History.md](../02_技术基线/B2-10_Matrix_Revision_History.md) | SANITIZED | S03、S02 | 用公开证据号替换私有定位，合并重复说明。保留全部变更方向和验证事实。 | `71DA4D233EAA83531A9BC964BCED66397434B7390DB4588549EB436E9C6A66FA` |
| [02_技术基线/B2-10_Environment_Baseline.md](../02_技术基线/B2-10_Environment_Baseline.md) | SANITIZED | S10 | 省略主机、服务地址、配置、进程和日志原文，避免还原本机环境。保留版本、规模与未验证项。 | `521A58D3B3F5CD478D3770F34B6AF3643ED23EA3223BBEFC1D7316334969B02A` |
| [02_技术基线/B2-10_Known_Issues.md](../02_技术基线/B2-10_Known_Issues.md) | SANITIZED | S11 | 仅取历史问题表，概括本机故障与系统检查字段以减少环境暴露。保留状态和影响。 | `614D113FAEF21B6388E494AE78811635D843FDF8118840B3D6251861559EDD5C` |
| [03_安全规范/B2-10_Operation_Safety_Protocol.md](../03_安全规范/B2-10_Operation_Safety_Protocol.md) | SANITIZED | S12 | 摘录通用安全要求，省略内部模板及部署标识。安全边界不变，不能代替施工授权。 | `E5ACF37B4C1071C5157AC7A8319CA5ED3506C324A7777FA052742BF79C74A137` |
| [04_脱敏验收报告/CLOSE-01/B2-10-CLOSE-01-R0_Report.md](../04_脱敏验收报告/CLOSE-01/B2-10-CLOSE-01-R0_Report.md) | SANITIZED | S13 | 删去内部环境、日志及操作明细，降低环境识别风险。结论及所列限制不变，省略原始过程。 | `CDFC37689C3117D617700B5C42C61A9F70B8E50E52F78F5758C4364290848836` |
| [04_脱敏验收报告/CLOSE-01/B2-10-CLOSE-01-R1_Report.md](../04_脱敏验收报告/CLOSE-01/B2-10-CLOSE-01-R1_Report.md) | SANITIZED | S14 | 删去内部环境、日志及操作明细，降低环境识别风险。结论及所列限制不变，省略原始过程。 | `685147455278C9AF095D94AFB97A07995C65A83EB225FEBCCE1159278200911E` |
| [04_脱敏验收报告/CLOSE-01/B2-10-CLOSE-01-R2_Report.md](../04_脱敏验收报告/CLOSE-01/B2-10-CLOSE-01-R2_Report.md) | SANITIZED | S15 | 删去内部环境、日志及操作明细，降低环境识别风险。结论及所列限制不变，省略原始过程。 | `4D10DFB6C0881682C80545C9937BDDDD38BA07C0ED9EB8F34FAD5AF5B20537D3` |
| [04_脱敏验收报告/CLOSE-01/B2-10-CLOSE-01-R3_Report.md](../04_脱敏验收报告/CLOSE-01/B2-10-CLOSE-01-R3_Report.md) | SANITIZED | S16 | 删去内部环境、日志及操作明细，降低环境识别风险。结论及所列限制不变，省略原始过程。 | `8D36C18AA1F66DCA1C9AD6A1B0CB9507D7085F7C936AC7946E85D17099F112D3` |
| [04_脱敏验收报告/CLOSE-01/B2-10-CLOSE-01-R4_Final_Report.md](../04_脱敏验收报告/CLOSE-01/B2-10-CLOSE-01-R4_Final_Report.md) | SANITIZED | S17 | 删去内部环境、日志及操作明细，降低环境识别风险。结论及所列限制不变，省略原始过程。 | `61CF99FF9206AB8D6D9DA15539A8F830257EE757D30B48C08AC92045BE0EFBF5` |
| [04_脱敏验收报告/MATRIX-RECOVERY/B2-10-MATRIX-RECOVERY-01_Report.md](../04_脱敏验收报告/MATRIX-RECOVERY/B2-10-MATRIX-RECOVERY-01_Report.md) | SANITIZED | S18 | 只摘录任务结果，排除会话定位与接口材料，避免披露或越权转载。结论及所列限制不变，省略原始过程。 | `955795AB6905734F74BDA4F2B06E25F578B057772558A54625F5414CBE09D4CA` |
| [04_脱敏验收报告/MATRIX-RECOVERY/B2-10-MATRIX-RECOVERY-02_Report.md](../04_脱敏验收报告/MATRIX-RECOVERY/B2-10-MATRIX-RECOVERY-02_Report.md) | SANITIZED | S19 | 只摘录任务结果，排除会话定位与接口材料，避免披露或越权转载。结论及所列限制不变，省略原始过程。 | `32FCB6C46838353C516F6A11B5F811ECBF350401FA035F17D6B0D22BC677D0CA` |
| [04_脱敏验收报告/MATRIX-RECOVERY/B2-10-MATRIX-RECOVERY-03_Report.md](../04_脱敏验收报告/MATRIX-RECOVERY/B2-10-MATRIX-RECOVERY-03_Report.md) | SANITIZED | S20 | 只摘录任务结果，排除会话定位与接口材料，避免披露或越权转载。结论及所列限制不变，省略原始过程。 | `FD396FCEAC898151977311D2A01ED59E3F9BDC2E7584B5244B4CF33D62997784` |
| [04_脱敏验收报告/MATRIX-RECOVERY/B2-10-MATRIX-RECOVERY-04_Report.md](../04_脱敏验收报告/MATRIX-RECOVERY/B2-10-MATRIX-RECOVERY-04_Report.md) | SANITIZED | S01、S21 | 只摘录任务结果，排除会话定位与接口材料，避免披露或越权转载。结论及所列限制不变，省略原始过程。 | `2A2E9596ACD539FB84EA2CA7B83A9E620717F152E430FEE565873176D6AB3C90` |
| [06_版本记录/CHANGELOG.md](../06_版本记录/CHANGELOG.md) | PUBLIC | S28 | 按公开范围重写导航，补记整改进度。版本关系不变。 | `095A3F46D45336E24AF05B3F3C7C7F4841A055D0959F5D485EC61056853245A0` |
| [README.md](../README.md) | PUBLIC | S07 | 面向公开读者重写，移除指向非公开资料的链接。保留统计、验证范围和规划。 | `C7748517AF15CDDA0DA6244328FA87854FC0CAA8EFA6DABCC80D67CE38946BA7` |
| [PUBLIC_RELEASE_INDEX.md](../PUBLIC_RELEASE_INDEX.md) | PUBLIC | S06 | 只链接候选包，避免越界访问。无技术结论变更。 | `166C7BF026701BEDC647D3F055E7F584A02442A96A15D1D73929FE117FFBAE00` |

## 二、暂缓公开原件与许可待确认项

以下路径相对仓库的 `B2-10_UE_Automation/`。PRIVATE 即 PRIVATE_OR_PERMISSION_PENDING，全部 EXCLUDE。分类针对原件的直接分发，含重复件和内部审计快照。未把这些原件复制进候选包。PENDING 逐项标识尚未确认原文分发许可的资料。NOT_APPLICABLE 表示排除理由与第三方再分发无关。

| 来源 | 相对路径 | 原始 SHA-256 | 许可 | 排除理由 |
|---|---|---|---|---|
| S01 | `B2-10-MATRIX-RECOVERY-04_Report.md` | `2168C759626829C9264AEB6F3D3900C8E49A9B2FD7F94B4CCFAD92FC72F3E1DB` | PENDING | 接口相关材料仅取发现结果与统计 |
| S02 | `B2-10_Automation_Capability_Matrix_V1.0.1.md` | `D3C045459FD72FD774AB98152FA04DF1AFE9E95ABB0E5DDF846B3B2DEC8D8BEF` | PENDING | 原证据定位仅内部留存，公开任务号与结论 |
| S03 | `B2-10_Matrix_Revision_History.md` | `11681D993120DE94665E53261BB3C7FFC32AAFEE79B46888A655D56964994265` | NOT_APPLICABLE | 原证据定位仅内部留存，公开任务号与结论 |
| S04 | `B2-10_Tool_Registry_278.csv` | `C5D2A637F63FC41EB421C2A29CCAF9B2994A8415B1B77D33488FACC1CC2B4B8A` | PENDING | 完整接口定义与描述，未取得整库再分发许可 |
| S05 | `B2-10_Tool_Registry_278.json` | `F23E7C1D565280212C74581B1EBCD2A67B9F4EE0810091D51C60C9EF9361CEEF` | PENDING | 完整接口定义与描述，未取得整库再分发许可 |
| S06 | `INDEX.md` | `AD293B2EB3A14C594A86DB1FDF2E87E6E046E8C306A7223F18A7653669F86690` | NOT_APPLICABLE | 旧导航引用包外资料，以新编公开稿替代 |
| S07 | `README.md` | `6E2821B52C71E940EBFFE1F74B7BF1FB9701F1EEAF98DC68217303393D41B95F` | NOT_APPLICABLE | 旧导航引用包外资料，以新编公开稿替代 |
| S08 | `01_建设纪实/B2-10_UE自动化施工系统建设纪实_Reconstruction.md` | `F2EBC3F817FC799E8DE8F5E067A22100343F94079F46D2AD08954E7EDA163EAC` | NOT_APPLICABLE | 仅纳入改标身份及移除精确时刻的副本 |
| S09 | `01_建设纪实/B2-10_UE自动化施工系统建设纪实_V1.0.md` | `F2EBC3F817FC799E8DE8F5E067A22100343F94079F46D2AD08954E7EDA163EAC` | NOT_APPLICABLE | 同字节旧命名，避免误认为首次原件 |
| S10 | `02_技术基线/B2-10_Environment_Baseline.md` | `094AE97A06A63A7E9AD77CA27D235E2F0A88EA430684CB70BB98FAB7CAADF433` | PENDING | 环境及操作明细不随包分发，另作公开摘编 |
| S11 | `02_技术基线/B2-10_Known_Issues.md` | `8B05234EC1CD52E5994EC5C77F4E69138E3F92133DF81D6FA2E63BA9F6E48C09` | NOT_APPLICABLE | 环境及操作明细不随包分发，另作公开摘编 |
| S12 | `03_安全规范/B2-10_Operation_Safety_Protocol.md` | `8158BD883DADFAD090E34F1DC00F472DFEC303B132CDB0E6B11BB5FE36377DED` | NOT_APPLICABLE | 内部流程仅摘编通用原则 |
| S13 | `04_验收报告/CLOSE-01/B2-10-CLOSE-01-R0_Report.md` | `0E7BFEC81F5664E3724B60166AC91E8CBC113E941120B506511574AFF39E1174` | NOT_APPLICABLE | 环境及操作明细不随包分发，另作公开摘编 |
| S14 | `04_验收报告/CLOSE-01/B2-10-CLOSE-01-R1_Report.md` | `00A5DCB07C8205F12C5CEF67EFCD022EF29D97894BBC8517ECEA62F0FC14C559` | NOT_APPLICABLE | 环境及操作明细不随包分发，另作公开摘编 |
| S15 | `04_验收报告/CLOSE-01/B2-10-CLOSE-01-R2_Report.md` | `F7B607F28C1D4B40FD32E4DD8F8EECEBEA24ED0DFC2315B94AF6D48148F868F0` | NOT_APPLICABLE | 环境及操作明细不随包分发，另作公开摘编 |
| S16 | `04_验收报告/CLOSE-01/B2-10-CLOSE-01-R3_Report.md` | `B0B7C53CF4F9425AE2434A949857F3538628260F242D99B066DBA0D693525169` | PENDING | 环境及操作明细不随包分发，另作公开摘编 |
| S17 | `04_验收报告/CLOSE-01/B2-10-CLOSE-01-R4_Final_Report.md` | `E2F36EC007595B976D831CA522B031402C50ABE4781C9813DC9762F102A44B1A` | PENDING | 环境及操作明细不随包分发，另作公开摘编 |
| S18 | `04_验收报告/MATRIX-RECOVERY/B2-10-MATRIX-RECOVERY-01_Report.md` | `C21E13F0A1BDA04348FF1C2AFD2C905E81DCB29B17E893C088F5B81DE71EAC56` | PENDING | 接口相关材料仅取发现结果与统计 |
| S19 | `04_验收报告/MATRIX-RECOVERY/B2-10-MATRIX-RECOVERY-02_Report.md` | `EC5FC3E66203C25F73940864B871484B2A979A3DD1C198F45F5FF4ADFB054388` | PENDING | 接口相关材料仅取发现结果与统计 |
| S20 | `04_验收报告/MATRIX-RECOVERY/B2-10-MATRIX-RECOVERY-03_Report.md` | `1021165C5FE6684E4E2C6897EF7E7E24054D7B3224FDF63D51F6963CC27F9059` | PENDING | 原证据定位仅内部留存，公开任务号与结论 |
| S21 | `05_发布校验/B2-10-PUBLISH-01-FIX1_Report.md` | `8F2548A6C5E64FCEBACCD778FB0781D9A732AB55EEDA552C839C7BE588CBF1B5` | NOT_APPLICABLE | 含历史检索定位，仅保留核验结论 |
| S22 | `05_发布校验/B2-10-PUBLISH-01_Report.md` | `D6FF08204428421B371C0BCF91264BD80EB59C4050B21E29C281E26C26696268` | NOT_APPLICABLE | 历史发布范围与校验快照，仅内部归档 |
| S23 | `05_发布校验/PUBLIC_RELEASE_CHECKLIST.md` | `F597CEA0BAB8E496F4009310183F48FBE3BB7678696EEDF502DBFBEB38B0386B` | NOT_APPLICABLE | 历史发布范围与校验快照，仅内部归档 |
| S24 | `05_发布校验/SHA256SUMS.txt` | `6A6A075EECCFA12BB340CB67150E0254F910FD354740676AEA0E718C9C3E0BB9` | NOT_APPLICABLE | 历史发布范围与校验快照，仅内部归档 |
| S25 | `05_发布校验/复核-01/B2-10-PUBLISH-01_Report.md` | `D53FE8DAE4FBD5C2E2622FE04A929EB230D1A1D79657D0FEE0E8F5AA8EC9644B` | NOT_APPLICABLE | 历史发布范围与校验快照，仅内部归档 |
| S26 | `05_发布校验/复核-01/INDEX.md` | `6AE60A6FB7A49850E231C799ECC219EBF33218CFFA942FFD068E935455C8A30F` | NOT_APPLICABLE | 历史发布范围与校验快照，仅内部归档 |
| S27 | `05_发布校验/复核-01/SHA256SUMS.txt` | `9B2D755491E178EA2B7293D9D10DED02E07B198D24C38CD8E95C12A8E625A338` | NOT_APPLICABLE | 历史发布范围与校验快照，仅内部归档 |
| S28 | `06_版本记录/CHANGELOG.md` | `DB772E1C093C8CE6B78CE4AFE7BC9040BAA8EC09E9A064606D72139F5BD92E77` | NOT_APPLICABLE | 旧导航引用包外资料，以新编公开稿替代 |

## 三、技术一致性与隐私审查

| 统计口径 | V1 注册 | V2 调用 | V3 回读 | V4 运行 | F 失败 |
|---|---:|---:|---:|---:|---:|
| V1.0 · R3/R4 冻结 | 241 | 24 | 8 | 3 | 2 |
| V1.0.1 · 独立复核 | 217 | 40 | 16 | 3 | 2 |

独立复核发现 24 项证据差异。原始 R3/R4 未被覆盖，V1.0.1 未替换冻结版。StartPIE 和 CaptureViewport 在两列均保留 F。历史等级不能保证当前版本全面兼容。

- 公开矩阵对照原表核验 278 个完整注册名、两列等级、任务证据号与差异集合。保留 20 个工具集、43 个 E 编号、24 项差异及两项失败。未把 NOT VERIFIED 改为成功。注册或调用不代表取得再分发权。
- 重建稿已明确首次原件未恢复、重建日期及证据来源。九份历史报告为结论摘编。以任务号和公开证据号代替内部定位，概述运行结果，去除会话标识、物理位置、进程号、个人路径、精确日志时刻、网络地址和配置。
- 对候选包执行文件类型、正文和路径检查。未发现私人路径、会话唯一标识、内部存储定位、明文凭证、私有网络端点或原始日志。未包含完整接口定义、工具描述库、插件实现、引擎源码或工程资产。仅列项目的技术事实、完整工具标识与自主说明。未通过可读取性推定许可。
- 按文件所在目录核对 Markdown 相对链接，目标均在白名单内，大小写一致。按实际字节核对 SHA-256。模式扫描不构成对所有未知隐私风险的保证。若后续引入外部材料或改动字节，应重新审查及制表。

## 四、工作区记录

| 项目 | 执行前 | 执行后 |
|---|---|---|
| 分支及 HEAD | main · `6e01464a2c72d4fcdc617022ff1f72b62dd42635` | 相同 |
| Git 索引 SHA-256 | `61878AFDACA1F5DE6E8720C68B9DFA73089398D8B2D8D214F83D083A334BC718` | 相同，暂存差异为 0 |
| 工作区状态，逐文件列出未跟踪项 | 28 份原档案 | 49 份，新增仅为候选包 21 份 |
| 既有文件 | 28 份档案及其他 204 份 | 232 份逐项哈希不变，无修改、覆盖或删除 |

本次仅整理本地档案，未连接编辑器或服务，未进行新的业务验收。待确认资料继续排除。若要发布原始工具库，须另行取得明确授权并重新审核。
