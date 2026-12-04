# zenlayer 价格全解析：$8.72/月的云主机够用吗？裸金属最低多少钱？两处价目倒挂怎么避开（附 10 个套餐对比与计费口径）

Zenlayer 目前的公开折后价是：弹性计算 **$8.72/月**（1 vCPU、1 GB 内存）到 **$148.4/月**（16 vCPU、32 GB），裸金属 **$103.2/月**（4 物理核、32 GB）到 **$505.4/月**（6 物理核、64 GB）。这两组数字都不含公网流量，裸金属的带宽还要另外选。

价格页上的折扣对从该入口注册的账号自动生效，每一笔订单都会打折，不需要填优惠码。下面把 10 个套餐逐档列出来，再说清三件容易误判的事：$8.72 不是到手总价、价目表里有两处倒挂、第三方报价为什么和官网对不上。

> **选购速览**
> 跑一个小站、后台服务或轻量业务：2 vCPU / 4 GB，折后 **$21/月**，流量另算。
> 只想用最低成本试一下：1 vCPU / 1 GB，**$8.72/月**。
> 要独享物理核：4 物理核 / 32 GB，**$103.2/月**。同系列的 4 核 16 GB 反而要 $139.2，不要选错。
> 👉 [查看弹性计算全部配置与折后价](https://console.zenlayer.com/zec/virtualMachine/create?utm_source=cloud-website&utm_medium=cta&utm_campaign=plans-page&utm_content=customize-in-console&utm_source_secondary=cloud-website&utm_medium_secondary=cta&utm_campaign_secondary=plans-page&utm_content_secondary=customize-in-console&referralCode=yCQu4S3U)

## 弹性计算：5 档配置，按秒计费

弹性计算全部按量付费、按秒计费，页面上的月价按连续运行 720 小时估算。每档都带 20 GB NVMe SSD 和 1 个独立 IPv4，公网流量按 GB 单独计费。

| 配置 | 存储与网络 | 标准价 | 折后月价 | 小时价 | 购买 |
| --- | --- | --- | --- | --- | --- |
| 1 vCPU · 1 GB | 20 GB NVMe + 1 IPv4 | $15.5/月 | **$8.72/月** | $0.0121/h | [开通 1 vCPU 实例](https://console.zenlayer.com/zec/virtualMachine/create?utm_source=cloud-website&utm_medium=cta&utm_campaign=plans-page&utm_content=customize-in-console&utm_source_secondary=cloud-website&utm_medium_secondary=cta&utm_campaign_secondary=plans-page&utm_content_secondary=customize-in-console&referralCode=yCQu4S3U) |
| 2 vCPU · 4 GB | 20 GB NVMe + 1 IPv4 | $30/月 | **$21/月** | $0.0292/h | [开通 2 vCPU 实例](https://console.zenlayer.com/zec/virtualMachine/create?utm_source=cloud-website&utm_medium=cta&utm_campaign=plans-page&utm_content=customize-in-console&utm_source_secondary=cloud-website&utm_medium_secondary=cta&utm_campaign_secondary=plans-page&utm_content_secondary=customize-in-console&referralCode=yCQu4S3U) |
| 4 vCPU · 8 GB | 20 GB NVMe + 1 IPv4 | $56/月 | **$39.2/月** | $0.0544/h | [开通 4 vCPU 实例](https://console.zenlayer.com/zec/virtualMachine/create?utm_source=cloud-website&utm_medium=cta&utm_campaign=plans-page&utm_content=customize-in-console&utm_source_secondary=cloud-website&utm_medium_secondary=cta&utm_campaign_secondary=plans-page&utm_content_secondary=customize-in-console&referralCode=yCQu4S3U) |
| 8 vCPU · 16 GB | 20 GB NVMe + 1 IPv4 | $108/月 | **$75.6/月** | $0.1050/h | [开通 8 vCPU 实例](https://console.zenlayer.com/zec/virtualMachine/create?utm_source=cloud-website&utm_medium=cta&utm_campaign=plans-page&utm_content=customize-in-console&utm_source_secondary=cloud-website&utm_medium_secondary=cta&utm_campaign_secondary=plans-page&utm_content_secondary=customize-in-console&referralCode=yCQu4S3U) |
| 16 vCPU · 32 GB | 20 GB NVMe + 1 IPv4 | $212/月 | **$148.4/月** | $0.2061/h | [开通 16 vCPU 实例](https://console.zenlayer.com/zec/virtualMachine/create?utm_source=cloud-website&utm_medium=cta&utm_campaign=plans-page&utm_content=customize-in-console&utm_source_secondary=cloud-website&utm_medium_secondary=cta&utm_campaign_secondary=plans-page&utm_content_secondary=customize-in-console&referralCode=yCQu4S3U) |

小时价才是真实的计费单位。拿最低档验算：$8.72 ÷ 720 ≈ $0.0121，五档的月价都等于小时价 × 720，说明月价只是连续运行一整月的估算值，实际扣费按秒累计。控制台里还有价格页没列出的配置。

## 裸金属：5 档物理机，按月订阅

裸金属是独享物理服务器，月价即实付金额，页面上的小时价是按 720 小时折算出来的估算值。带宽另计。

| 配置 | 存储与网络 | 标准价 | 折后月价 | 折算小时价 | 购买 |
| --- | --- | --- | --- | --- | --- |
| 4 物理核 · 16 GB | 1×2TB SATA HDD + 1 IPv4 | $232/月 | **$139.2/月** | $0.1933/h（估算） | [开通 4 核 16GB](https://console.zenlayer.com/bmc/server/create?utm_source=cloud-website&utm_medium=cta&utm_campaign=plans-page&utm_content=customize-in-console&utm_source_secondary=cloud-website&utm_medium_secondary=cta&utm_campaign_secondary=plans-page&utm_content_secondary=customize-in-console&referralCode=yCQu4S3U) |
| 4 物理核 · 32 GB | 1×2TB SATA HDD + 1 IPv4 | $172/月 | **$103.2/月** | $0.1433/h（估算） | [开通 4 核 32GB](https://console.zenlayer.com/bmc/server/create?utm_source=cloud-website&utm_medium=cta&utm_campaign=plans-page&utm_content=customize-in-console&utm_source_secondary=cloud-website&utm_medium_secondary=cta&utm_campaign_secondary=plans-page&utm_content_secondary=customize-in-console&referralCode=yCQu4S3U) |
| 6 物理核 · 64 GB | 4×600GB SAS HDD + 1 IPv4 | $722/月 | **$505.4/月** | $0.7008/h（估算） | [开通 6 核 64GB](https://console.zenlayer.com/bmc/server/create?utm_source=cloud-website&utm_medium=cta&utm_campaign=plans-page&utm_content=customize-in-console&utm_source_secondary=cloud-website&utm_medium_secondary=cta&utm_campaign_secondary=plans-page&utm_content_secondary=customize-in-console&referralCode=yCQu4S3U) |
| 10 物理核 · 128 GB | 2×480GB SSD + 2×960GB SSD + 1 IPv4 | $562/月 | **$393.4/月** | $0.5452/h（估算） | [开通 10 核 128GB](https://console.zenlayer.com/bmc/server/create?utm_source=cloud-website&utm_medium=cta&utm_campaign=plans-page&utm_content=customize-in-console&utm_source_secondary=cloud-website&utm_medium_secondary=cta&utm_campaign_secondary=plans-page&utm_content_secondary=customize-in-console&referralCode=yCQu4S3U) |
| 16 物理核 · 192 GB | 6×960GB SSD + 1 IPv4 | $622/月 | **$435.4/月** | $0.6036/h（估算） | [开通 16 核 192GB](https://console.zenlayer.com/bmc/server/create?utm_source=cloud-website&utm_medium=cta&utm_campaign=plans-page&utm_content=customize-in-console&utm_source_secondary=cloud-website&utm_medium_secondary=cta&utm_campaign_secondary=plans-page&utm_content_secondary=customize-in-console&referralCode=yCQu4S3U) |

## $8.72 不是到手总价

官方 FAQ 写得很直白：带宽不含在价格里，公网流量单独计费，用多少付多少。弹性计算按 GB 计量，裸金属要另外选承诺带宽或按用量付费。

把 $8.72 拆开看会更清楚。按某区域的资源明细，1 vCPU / 1 GiB 的计算约 $0.007/h，弹性 IPv4 约 $0.004/h，20 GiB NVMe 启动盘约 $0.001/h，三项相加约 $0.012/h，乘以 720 小时约 $8.64，和官方的 $0.0121/h 基本吻合。换成月金额：计算约 $5.04，IPv4 约 $2.88，磁盘约 $0.72。

也就是说，$8.72 买的是一台能开机、带公网 IP、带 20 GB 盘的机器，流量账单是另一笔。跑静态小站、API 转发、监控探针这类出网很少的用途，流量费可以忽略；做下载站、视频中转、数据采集出口，流量很可能比机器本身贵。下单前先估一下每月出网多少 GB。

## 按秒计费和按月预付，怎么算更省

弹性计算按秒计费，随时可删，删除即停止计费，也没有取消费用。跑几小时的批处理、临时压测、还不确定要不要长期用的项目，选它，用多少算多少。

裸金属按月订阅，月价就是实付金额，计费按订阅周期结算，释放的当刻不会停止计费。要长期常驻、要独享物理核、要固定带宽，才值得上裸金属。

分界线大致是这样：同一个配置如果一个月只跑十几天，弹性计算更省；跑满整月而且需要物理隔离，裸金属的单价更低。短期任务不要误买按月订阅的机器，因为释放之后，当个周期已经付出去的钱不会退。

👉 [按秒计费开通弹性计算实例](https://console.zenlayer.com/zec/virtualMachine/create?utm_source=cloud-website&utm_medium=cta&utm_campaign=plans-page&utm_content=customize-in-console&utm_source_secondary=cloud-website&utm_medium_secondary=cta&utm_campaign_secondary=plans-page&utm_content_secondary=customize-in-console&referralCode=yCQu4S3U)

## 价目表里的两处倒挂

官方页面原文数据里有两处：4 物理核 16 GB 折后 $139.2，比 4 物理核 32 GB 的 $103.2 贵；6 物理核 64 GB 的 $505.4，比 10 物理核 128 GB 的 $393.4 贵。配置低的反而价格高，这个列表不按配置高低线性定价。

折扣档位也不统一。弹性计算里 1 vCPU / 1 GB 打 5.6 折（英文页写 -44%），其余四档都是 7 折；裸金属两个 4 核档 6 折，另外三档 7 折。

两件事叠在一起，下单时只能逐档核对折后价。按内存折算更直观：1 vCPU / 1 GB 折后相当于每 GB 内存 $8.72，16 vCPU / 32 GB 折合每 GB 内存 $4.64。最低档的单位内存价格是最高档的近两倍，只是绝对支出最少，适合预算优先、确实只需要 1 GB 的场景。

👉 [进控制台逐档核对裸金属折后价](https://console.zenlayer.com/bmc/server/create?utm_source=cloud-website&utm_medium=cta&utm_campaign=plans-page&utm_content=customize-in-console&utm_source_secondary=cloud-website&utm_medium_secondary=cta&utm_campaign_secondary=plans-page&utm_content_secondary=customize-in-console&referralCode=yCQu4S3U)

## 第三方报价为什么和官网对不上

getdeploying 在 2026 年 12 月 1 日更新的数据里，小型 VM（1 vCPU、1 GB）记 $11.50/月，4 vCPU / 8 GB 记 $52.00/月，8 vCPU / 16 GB 记 $104.00/月。这三个数字既不等于官方标准价（$15.5 / $56 / $108），也不等于折后价（$8.72 / $39.2 / $75.6）。它自己的说明是“取各家最接近的通用配置估算，因区域和用量而异，开通前请核实”。拿它去和官网比价，只会得出错误结论。

同一家还记了出网流量约 $4.50/TB、T4 GPU 按需 $0.56/GPU/hr。GPU 官方价格页没有展示具体报价，这个数字只能当参考，实际以下单页为准。

lumvard 记录的“最低 $77/月”是裸金属 S 系列的促销价，和官方价格页那 5 档不是同一口径，同样不能直接对比。

## 常见问题

**弹性计算能随时删吗？**
可以。删除后即停止计费，没有取消费用。裸金属不同，按月预付，计费跟着订阅周期走，释放的当刻不会停。

**支持哪些付款方式？**
信用卡、支付宝、Google Pay、Klarna、ACH、USDC（加密货币），都通过 Stripe 处理。电汇也可以，线下转账最多需要 2 天到账。付款会充入控制台余额，用量从余额里扣。

**不同区域价格一样吗？**
不一样。各地的基础设施、带宽和电力成本不同，套餐卡片上的百分比角标反映该区域当前的促销力度。官方没有列出各区域的差价表，准确价格要进控制台选定区域之后才看得到。

**续费会不会涨价？**
官方价格页只写了折扣“自动作用于该账号的每一笔订单”，没有单独说明续费价。能确认的是折扣绑定在账号上，而不是只对首单生效。

**促销是长期的吗？**
不是，折扣角标会随区域和时间调整，看到的价格以进控制台那一刻为准。

## 下单前按用途对号

- 只跑一个小站或轻量服务 → 2 vCPU / 4 GB，$21/月
- 预算优先、1 GB 内存够用 → 1 vCPU / 1 GB，$8.72/月
- 要 8 核以上跑并发 → 8 vCPU / 16 GB，$75.6/月
- 要独享物理核、长期常驻 → 4 物理核 / 32 GB，$103.2/月
- 要更大内存和全 SSD → 10 物理核 / 128 GB，$393.4/月，比 6 核 64 GB 还便宜

下单前确认两件事。一是区域，同一配置在不同市场的价格和促销力度不同，选定区域后的报价才算数。二是流量，套餐价不含公网流量，先估每月出网多少 GB，再决定要不要配流量包或固定带宽。

👉 [从这个入口注册，价格页折后价自动生效](https://console.zenlayer.com/referral?referralCode=yCQu4S3U)
