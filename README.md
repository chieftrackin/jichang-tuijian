# 机场推荐，按预算、月流量和用途选出适合自己的套餐

每月预算 20 元，手机和电脑一起用，选 50GB、100GB 还是 150GB？先翻一下过去一个月的用量。如果上个月已经用掉 95GB，100GB 套餐只剩 5GB 余量。要是平时只用 25GB，选一个 50GB 的月付套餐可能就够了。

这份机场推荐按三种用量列出 10 个选择。表里每一行只取一个具体档位，方便把同一笔预算能买到的流量、设备数和线路放在一起看。

> 表中为公开套餐示例。价格、续费规则和设备限制可能调整，以服务商实际条款为准。

## 预算不超过 20 元，先看最忙的那个月

| 服务商 | 月付 | 每月流量 | 适合谁 |
| --- | ---: | ---: | --- |
| [边缘节点 Edge](https://aff.kitdude.com/bianyuan?utm_source=github.com%2Fchieftrackin%2Fjichang-tuijian&utm_content=article_inline) | ¥15 | 50GB | 以网页、邮件为主，手头有多台设备，想先试 IPLC 线路 |
| [光年梯](https://aff.kitdude.com/guangnian?utm_source=github.com%2Fchieftrackin%2Fjichang-tuijian&utm_content=article_inline) | ¥18 | 110GB | 常在几台设备间切换，希望不限客户端数量 |
| [寰宇云](https://aff.kitdude.com/huanyu?utm_source=github.com%2Fchieftrackin%2Fjichang-tuijian&utm_content=article_inline) | ¥18 | 150GB | 平时用量约 100GB，旅行或出差时偶尔增加 |
| [飞天猪](https://aff.kitdude.com/feizhu?utm_source=github.com%2Fchieftrackin%2Fjichang-tuijian&utm_content=article_inline) | ¥20 | 120GB | 想按 1 倍流量估算用量，同时需要不限设备的方案 |
| [全球云](https://aff.kitdude.com/quanqiu?utm_source=github.com%2Fchieftrackin%2Fjichang-tuijian&utm_content=article_inline) | ¥20 | 120GB | 已有支持 Shadowsocks 的客户端，想沿用现有配置习惯 |

假设过去三个月分别用了 65GB、80GB 和 125GB，平均只有 90GB。照平均值买 110GB，在最忙的月份还差 15GB。两个 ¥18 的方案里，可以先试 150GB 那档。如果经常用的地区只有另一家提供，再看它加购流量的成本。

只想把月费控制在较低水平，也可以从[便宜机场](https://www.jichangtuijian.blog/pianyi-jichang/)里挑几个候选，把年付折算价和实际月付分开记。

## 同时在线的设备多，先检查套餐上限

| 服务商 | 月付与流量 | 设备上限 | 速率与限制 |
| --- | --- | ---: | --- |
| [尔湾云](https://aff.kitdude.com/erwan?utm_source=github.com%2Fchieftrackin%2Fjichang-tuijian&utm_content=article_inline) | ¥24.99 / 100GB | 2 台 | 标称 50Mbps，适合手机和电脑两端轻量使用 |
| [疾风云 JFCLOUD](https://aff.kitdude.com/jifeng?utm_source=github.com%2Fchieftrackin%2Fjichang-tuijian&utm_content=article_inline) | ¥24.99 / 100GB | 3 台 | 标称 60Mbps，多一台平板时可优先比较 |
| [可可云](https://aff.kitdude.com/keke?utm_source=github.com%2Fchieftrackin%2Fjichang-tuijian&utm_content=article_inline) | ¥40 / 300GB | 4 台 | IEPL 档，标称 500Mbps，资料注明不支持退款 |

两款同价套餐相差一个设备名额。手机、电脑和平板常常同时开着，就先确认后台按在线设备、连接数还是出口 IP 计数。还要问清楚设备休眠后，多久会释放名额。

准备在电脑上使用 Clash 的读者，可以对照 [clash订阅](https://www.clashdoor.com/clash-subscription/)核对导入方式。手机端如果换了客户端，也要单独确认它能读懂服务商提供的格式。

## 每月用到 400GB 以上，值得加 10 元吗？

- **[扬帆云](https://aff.kitdude.com/yangfan?utm_source=github.com%2Fchieftrackin%2Fjichang-tuijian&utm_content=article_inline)** 的 ¥39.99/月档含 400GB，支持 4 台设备，部分节点为 IEPL。适合月用量约 300GB、常用地区在该档列表内的人。
- **[优信云](https://aff.kitdude.com/youxin?utm_source=github.com%2Fchieftrackin%2Fjichang-tuijian&utm_content=article_inline)** 的 ¥49.99/月档含 700GB，支持 6 台设备，标注 IPLC。每月经常超过 400GB，或需要第五、第六台设备时，再考虑这笔差价。

按每月 320GB 算，两个套餐都够用，连续 12 个计费周期相差 120 元。按 480GB 算，前者还缺 80GB，得把额外流量费算进去。想比较其他容量档，可以用[性价比机场](https://www.jichangtuijian.blog/xingjiabi/)的套餐做同样的计算。

## 一个月后，怎样判断值不值得续费？

第一周保留两条常用地区的线路，分别在家里宽带和手机网络上试。白天打开常用网页，晚间看一段固定清晰度的视频，第二天再重复一次。对比 [clash节点](https://www.clashdoor.com/clash-jiedian/)时，把需要手动重连的次数也记下来。

地区、运营商、时段和节点负载都会改变体验。先小额月付，等到第一个结算周期结束，看剩余流量、断线次数和实际续费价，再决定保留、降档或更换。
