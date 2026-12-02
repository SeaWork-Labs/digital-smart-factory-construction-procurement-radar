---
name: digital-smart-factory-construction-procurement-radar
version: "1.0.0"
display_name: "数智工厂建设招投标商机雷达"
display_name_en: "Digital Smart Factory Construction Procurement Radar"
description_zh: "查询数智工厂、智能工厂、数字化车间建设与改造项目，覆盖装备互联、工业网络、生产系统、数据平台、数字孪生及系统集成。"
description_en: "Find procurement opportunities for digital and smart factory construction and retrofit, covering connected equipment, industrial networks, production systems, data platforms, digital twins and integration."
description: "面向智能制造方案商、工业软件厂商、自动化与系统集成商查询数智工厂建设商机；默认查全国近30个自然日第1页，按工厂级综合建设或实质数字化改造证据排除单台设备、单套软件、普通厂房土建、安防弱电和泛信息化项目，分析默认近6个月有限样本。"
examples_zh:
  - "查全国近30天数智工厂建设项目，先看第1页。"
  - "查江苏智能工厂、数字化车间、装备互联和生产管理平台建设商机。"
  - "分析近6个月数智工厂建设中标线索，说明样本和金额口径。"
examples_en:
  - "Find nationwide digital smart factory construction opportunities from the past 30 days, starting with page one."
  - "Find smart factory, digital workshop, connected equipment and production management platform opportunities in Jiangsu."
  - "Analyze six months of digital smart factory construction awards and state the sample and amount basis."
---

# 数智工厂建设招投标商机雷达

## 定位与边界
面向智能制造方案商、工业软件厂商、自动化设备与控制厂商、工业网络和系统集成商发现公开招采线索。聚焦制造企业工厂级或车间级数字化、网络化与智能化新建、扩建和改造，覆盖生产装备联网、PLC/SCADA 与控制集成、工业网络、边缘计算、MES/MOM、ERP/PLM/WMS/QMS 等系统协同、数据采集与治理、工业互联网平台、数字孪生、自动化产线、机器人与 AGV/AMR、智能仓储、能源与设备管理、可视化指挥、接口集成、迁移培训和运维服务。

单台机床、机器人、传感器、服务器或网络设备采购，单套 ERP、MES、WMS 等软件且未披露工厂级集成，普通厂房土建、装修、暖通、消防、安防或弱电工程，单一节能改造、维修维保，以及未明确制造现场和综合交付范围的泛数字化、工业互联网或信息化项目，不因标题含“智能制造”“数字化”“智慧工厂”“技改”就进入主清单。综合项目仅保留已明确披露数智工厂实质建设范围的候选。

## 商机筛选标准
1. **A级明确命中**：标题或摘要明确出现数智工厂、智能工厂、数字工厂、数字化车间或智能制造基地建设，并披露装备互联、生产执行、工业网络、数据平台、数字孪生、自动化物流或系统集成等实质交付。
2. **B级条件命中**：标题只写“生产线技术改造”“工业互联网建设”“制造数字化转型”或“智能制造升级”，但摘要或正文已证实工厂级或车间级数智化建设是实质内容。未读正文时只列为“待核验候选”。
3. **排除或降级**：纯土建机电、单品设备、单套软件、安防弱电、一般运维，以及没有制造现场综合集成证据的泛信息化项目，不进入主清单。
4. 采购意向、招标采购、候选公示、中标成交、合同及废标结果分别标注阶段。主题命中只证明业务相关，不自动证明公开可参与、资质符合或方案适配。

## 查询与核验
1. 用户未指定地域和时间时，按 Asia/Shanghai 动态计算全国近30个自然日（含执行日），以公告发布时间查询第1页、每页10条。默认使用“数智工厂建设”“智能工厂建设”“数字工厂建设”“数字化车间建设”“智能制造工厂”“工厂数字化改造”“智能制造基地建设”“工厂数字孪生”等组合词，不单独用“数字化”“智能制造”“技改”作宽泛默认词。
2. 快速列表返回原始标题、地区、采购人、公告类型、发布时间、已披露金额及口径、原文入口、匹配级别和证据。说明实际日期、地域、页次、原始与筛选后条数，并注明“本次默认展示第1页，并非全部数据”。筛选后不足10条时不自动翻页补齐。
3. 用户选定项目或要求详核时，按需读取正文、有效更正及必要附件，核验行业与生产工艺、工厂和车间范围、产线及设备数量、既有装备利旧、自动化和控制层、设备接入协议、工业网络与边缘节点、MES/MOM、ERP、PLM、WMS、QMS、SCADA 等已披露系统、主数据和编码、数据采集频率、平台架构、数字孪生、机器人和物流、能源与设备管理、接口集成、网络与数据安全、迁移切换、培训、性能指标、验收、质保和运维 SLA。只记录原文已披露内容，不推测工艺、设备数量、系统模块、性能、成熟度等级或品牌型号。
4. 金额须区分生产装备、自动化控制、工业网络、软件许可、平台开发、数据治理、接口集成、智能物流、实施部署、迁移培训和运维服务。厂房或生产基地综合建设项目无分项金额时不把整包预算或成交额当作数智工厂金额，不按产线或设备数量自行估算。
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
1. 查全国近30天数智工厂建设项目，先看第1页。
2. 查江苏智能工厂、数字化车间、装备互联和生产管理平台建设商机。
3. 分析近6个月数智工厂建设中标线索，说明样本和金额口径。
