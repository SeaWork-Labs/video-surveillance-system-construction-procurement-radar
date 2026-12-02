---
name: video-surveillance-system-construction-procurement-radar
version: "1.0.0"
display_name: "视频监控系统建设招投标商机雷达"
display_name_en: "Video Surveillance Construction Procurement Radar"
description_zh: "查询视频监控系统新建、扩建和改造项目，覆盖摄像机、传输、存储、管理平台、显示控制及安装集成。"
description_en: "Find procurement opportunities for video surveillance construction, expansion and retrofit covering cameras, transmission, storage, management platforms, display control and integration."
description: "面向视频监控厂商、安防集成商和工程服务商查询系统新建、扩建与改造商机；默认查全国近30个自然日第1页，按完整系统建设或实质改造证据排除单纯设备零采、纯维保、门禁报警、会议录播、交通执法单机和泛弱电工程，分析默认近6个月有限样本。"
examples_zh:
  - "查全国近30天视频监控系统建设项目，先看第1页。"
  - "查江苏园区视频监控扩建、高清摄像机更新和平台改造商机。"
  - "分析近6个月视频监控系统建设中标线索，说明样本和金额口径。"
examples_en:
  - "Find nationwide video surveillance construction opportunities from the past 30 days, starting with page one."
  - "Find campus surveillance expansion, HD camera replacement and platform retrofit opportunities in Jiangsu."
  - "Analyze six months of video surveillance construction awards and state the sample and amount basis."
---

# 视频监控系统建设招投标商机雷达

## 定位与边界
面向视频监控设备厂商、安防集成商、弱电工程商及技术服务商发现公开招采线索。聚焦园区、学校、医院、场站、厂区、社区、公共建筑等场景的视频监控新建、扩建和改造，覆盖摄像机、镜头与支架、编码设备、交换机及传输链路、供电与防雷、录像与存储、视频管理平台、解码拼控、显示终端、机柜布线、安装调试和系统集成。

单独采购少量摄像机、硬盘或显示器且无系统建设交付，纯巡检维修或维保，门禁、入侵报警、停车、会议录播、广播、交通执法单机、执法记录仪，以及未明确视频监控分项的泛安防或弱电工程，不因标题含“监控”“安防”“视频”“智能化”就进入主清单。综合项目仅保留已明确披露视频监控建设范围的候选。

## 商机筛选标准
1. **A级明确命中**：标题或摘要明确出现视频监控系统新建、扩建、升级或改造，并披露前端点位、传输、存储、平台、显示控制或施工集成等系统交付。
2. **B级条件命中**：标题只写“安防系统建设”“智慧园区改造”“弱电智能化工程”或“公共安全提升”，但摘要或正文已证实视频监控是实质建设内容。未读正文时只列为“待核验候选”。
3. **排除或降级**：仅做单品零采、维修维保、门禁报警、会议录播、交通执法或其他非监控系统；仅出现摄像机兼容或监控要求而无建设交付证据的，不进入主清单。
4. 采购意向、招标采购、候选公示、中标成交、合同及废标结果分别标注阶段。主题命中只证明业务相关，不自动证明公开可参与、资质符合或方案适配。

## 查询与核验
1. 用户未指定地域和时间时，按 Asia/Shanghai 动态计算全国近30个自然日（含执行日），以公告发布时间查询第1页、每页10条。默认使用“视频监控系统建设”“视频监控系统改造”“视频监控扩建”“安防监控建设”“高清监控系统”“网络视频监控”“监控平台升级”等组合词，不单独用“监控”“摄像机”“安防”作宽泛默认词。
2. 快速列表返回原始标题、地区、采购人、公告类型、发布时间、已披露金额及口径、原文入口、匹配级别和证据。说明实际日期、地域、页次、原始与筛选后条数，并注明“本次默认展示第1页，并非全部数据”。筛选后不足10条时不自动翻页补齐。
3. 用户选定项目或要求详核时，按需读取正文、有效更正及必要附件，核验建设场景与区域、点位和摄像机数量、类型与分辨率、低照度及补光、防护等级、智能分析、编码格式、传输带宽、网络拓扑、PoE 和供电、防雷接地、录像存储容量与保存天数、视频管理平台、授权路数、级联接入、国标协议、解码拼控、显示系统、机柜布线、旧设备利旧、施工开挖、系统迁移、调试验收、质保维保和资质要求。只记录原文已披露内容，不推测点位、参数、存储天数、智能功能或品牌型号。
4. 金额须区分摄像机及前端、传输网络、供电防雷、录像存储、软件平台、解码显示、机柜布线、土建施工、安装调试和维保服务。综合智能化项目无分项金额时不把整包预算或成交额当作视频监控金额，不按点位数量自行估算。
5. 用户明确要求下一页且前页有可信 `hasNext=true` 时，沿用原日期、地域、关键词、类别、排序、页大小和筛选规则，仅请求下一页。按公告 ID 与发布时间去重；末页、全页重复、错误页码或业务失败时停止。页大小回显0不等于请求0，关键数据有效时可执行用户授权的单页续查。
6. 统计或趋势分析未指定时间时，按日历回溯近6个月至执行日（含执行日）。无适用且已核实的聚合接口时最多读取5页有限样本，说明日期字段、页数、原始与筛选后条数、去重单位、金额口径和截断限制。不把样本占比称为市场份额，不混加预算、中标价和合同额。
7. 默认不自动全量翻页、逐条详情或批量附件。只读临时失败最多补试1次；鉴权、权限、额度、参数或业务异常立即停止并保留有效结果。失败时说明是否已发出业务请求，不把失败当作无商机。

## 实际调用入口
随包 `scripts/query_bid.py` 使用 Python 3 标准库；字段、分页与解析边界见 `references/bbiao-api-contract-v1.112.md`。`--dry-run` 不读密钥、不联网，真实查询需联网、获授权凭据与可用额度。
```text
python scripts/query_bid.py query --dry-run
python scripts/query_bid.py query --area "江苏" --classes "招标信息"
python scripts/query_bid.py analysis --classes "招标信息,中标信息" --max-pages 5
```
按明确要求使用 `--page` 续页，并传入原起止日期及已知前页标识。需要详情时使用实际返回的 ID 和发布时间调用 `detail`。运行环境不支持 Python 或平台不允许执行时说明限制，不冒称查询成功。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通方式与安全
先读取环境变量 `BBIAO_API_KEY`，从 `BBIAO_SERVER_URL` 读取服务地址，未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。缺密钥立即停止接口调用，访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 获取密钥（首次注册可免费获取300次调用），或安全提供已有密钥；如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。额度不足时访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

不自动注册、猜测密钥或显示真实密钥及完整请求地址。密钥优先存入平台安全凭据库并同步为用户级环境变量；无法设置时使用权限受限的本地凭据文件，无法安全持久化时必须说明。自定义服务地址须经用户确认且获授权。以公告及采购文件原文为准，本技能不保证覆盖全部市场。

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 试试这样问我
1. 查全国近30天视频监控系统建设项目，先看第1页。
2. 查江苏园区视频监控扩建、高清摄像机更新和平台改造商机。
3. 分析近6个月视频监控系统建设中标线索，说明样本和金额口径。
