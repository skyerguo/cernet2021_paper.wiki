# Paper
## DNS
### network centralization

+ Giovane C. M. Moura, Sebastian Castro, Wes Hardaker, Maarten Wullink, Cristian Hesselman. **Clouding up the Internet: how centralized is DNS traffic becoming?** in Proc. of IMC'20.
### 总结：
文章收集了两个国家代码顶级域（ccTLD）的DNS根服务器流量来计算DNS集中度。对两个 ccTLD 的所有查询中，超过30%来自5家大型云提供商。其中集中化的一个积极方面：一旦云提供商部署了一项安全功能，例如QNAME最小化，它就会迅速使大量用户受益。文章还分析和比较来自一些大的云提供商的查询模式及其解析器基础架构。结果表明，尽管规模很大，但可以看到它们在采用最新协议方面远非同质，并且在 IPv6、DNSSEC 和 QNAME 最小化部署方面表现出很大的多样性。
### 论文要点：
文章先介绍了两类DNS服务器，第一类是国家和地区顶级域（ccTLD）。文章将权威DNS traﬃc传入查询分析为.nl 和 .nz。 从每个ccTLD，评估过去三年的其中一周数据。在评估期间，.nz 有 140-141K 二级域名和 569-580K 三级域名。第二类是DNS 根服务器位于DNS基础架构的顶部。

文章总共研究了557亿次DNS查询和响应（.nl 约为 300 亿，.nz 约为 120 亿，B-Root 约为 140 亿）。可以观察到ccTLD和B-Root 在观察到的年份中都出现了traﬃc 增长。.nz 在此期间保持相同数量的权威服务器，查询量增长了 55%。.nl 同期增长了 88%。文章将垃圾流量定义为任何不产生 NOERROR RCODE 的查询。对于大多数查询.nl(∼ 86%)和.nz(71%)都是有效的。根服务器通常会有大量的垃圾查询，11个查询分布中约只有百分之三十左右的查询对数据集有效。

接着文章分析了云供应商（CP），其中5 个 CP > ccTLD 流量的 30%。对于 .nz，五个提供商的流量集中度略小，仅20个AS的DNS 查询显着集中。B-Root 仅从 CP 接收到 8.7% 的流量。根服务器从更广阔的世界范围内看到查询，因此可能会从世界上 CP 可能没有那么多渗透的地区接收更多流量。

DNS 存储多种类型的资源记录 (RR)。 A 和 AAAA 记录分别将域名映射到 IPv4 和 IPv6 地址。2018 年，ccTLD 和 B-Root 最受欢迎的记录类型是 A。2018 年，大多数查询类型针对 A 和 AAAA 记录的 ccTLD。在2020年，对于5个CP中的3个，两个ccTLD（以及亚马逊的.nz）的NS查询数量急剧增加。一个根本原因可能是 QNAME 最小化（Q-min）的部署，这是一种通过仅将请求中的必要数据发送到权威服务器来提高隐私的技术。

接下来文章分析了IPv4和IPv6使用情况的对比。可以看到 IPv4 与 IPv6 的使用存在很大差异：亚马逊和微软大致通过 IPv4 发送所有查询。Cloudflare 和 Google 更均匀地使用 IPv4 和 IPv6。每个 IP 版本的解析器数量与流量之间存在直接相关性：对于 .nl，亚马逊只有 1.8% 的解析器是 IPv6，并且它们发送了 3% 的查询（w2020）,所以亚马逊和微软很少使用 IPv6。文章根据嵌入在返回的 PTR 名称中的机场代码识别了 13 个不同的站点。对于其中 12 个站点，PTR 记录名称还包括主机的 IPv4 地址——即使查询的 IP 地址是 IPv6。通过对所有接收到的 IPv4 和 IPv6 地址进行反向查找，我们可以识别出多个 PTR 记录引用同一个解析器的 IP 地址，从而将它们归类为双栈解析器。对于每个双栈识别的解析器，挑出 2020年的TCP查询占总数的14%，并计算 TCP 握手的中值 RTT。文章显示了Facebook的每个解析器位置及其在 IPv4 和 IPv6 上的各自查询分布。

除了Facebook，所有CP都通过TCP发送很少的DNS查询， DNS协议实现很少需要TCP，除非传输较大的数据集。对于w2020，Facebook 截断 UDP 答案的比例为 17.16%，而 Google 为 0.04%，Microsoft 为 0.01%。 传输协议的这些不同用法再次显示了 CP 解析器基础结构的变化。
+ Trinh Viet Doan, Justus Fries, Vaibhav Bajpai. **Evaluating Public DNS Services in the Wake of Increasing Centralization of DNS**. in Proc. of IFIP'21.

### DNS analysis

+ Peter B. Danzig, Katia Obraczka, Anant Kumar. **An Analysis of Wide-Area Name Server Traffic: A Study of the Internet Domain Name System**. in Proc. of SIGCOMM'92.
+ Matteo Dell'Amico, Leyla Bilge, Ashwin Kumar Kayyoor, Petros Efstathopoulos, Pierre-Antoine Vervier. **Lean On Me: Mining Internet Service Dependencies From Large-Scale DNS Data**. in Proc. of ACSAC'17.
+ Donghui Yang, Zhenyu Li, Gareth Tyson. **A Deep Dive into DNS Query Failures**. in Proc. of ATC'20.
M. Nawrocki, M. Jonker, T. C. Schmidt, and M. Wählisch. 2021. The Far Side of DNS Amplification: Tracing the DDoS Attack Ecosystem from the Internet Core. In Proceedings of ACM Internet Measurement Conference (IMC ’21). ACM, New York, NY, USA, 16 pages. https://doi.org/10.1145/3487552.3487835

### "CNAME" analysis

## Traffic
### Traffic monitor

### IPv6 evolving

+ Enric Pujol, Philipp Richter, Anja Feldmann. **Understanding the Share of IPv6 Traffic in a Dual-Stack ISP**. in Proc. of PAM'17.
+ Shize Zhang, Hui Zhang, Jiahai Yang, Guanglei Song, Jianping Wu. **Measurement and Analysis of Adult Websites in IPv6 Networks**. in Proc. of APNOMS'19.
+ Qiang Li, Tao Qin, Xiaohong Guan, Qinghua Zheng. **Empirical analysis and comparison of IPv4-IPv6 traffic: A case study on the campus network**. in Proc. of ICON'12.

### Traffic + Event(Covid-19)

+ Anja Feldmann, Oliver Gasser, Franziska Lichtblau, Enric Pujol, Ingmar Poese, Christoph Dietzel, Daniel Wagner, Matthias Wichtlhuber, Juan Tapiador, Narseo Vallina-Rodriguez, Oliver Hohlfeld, Georgios Smaragdakis. **Implications of the COVID-19 Pandemic on the Internet Traffic**. in Proc. of IMC'20.
+ Andra Lutu, Diego Perino, Marcelo Bagnulo, Enrique Frías-Martínez, Javad Khangosstar. **A Characterization of the COVID-19 Pandemic Impact on a Mobile Network Operator Traffic**. in Proc. of IMC'20.

### Time-series prediction

+ Noemi Pinto, Luciano da Silva Figueiredo, Ana Cristina Garcia. **Automatic Prediction of Stock Market Behavior Based on Time Series, Text Mining and Sentiment Analysis: A Systematic Review**. in Proc. of CSCWD'21.