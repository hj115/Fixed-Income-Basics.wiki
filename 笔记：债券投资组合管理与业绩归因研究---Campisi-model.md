（from 中债资信债券组合管理研究团队&）
# 债券组合管理与业绩归因分析的必要性
1. 债券市场存量大。随着债券市场的发展，债券投资组合管理的能力将成为区分债券投资业务竞争优势的关键因素。
2. 随着大资管新规净值化管理的要求落地，商业银行产品体系将面临转型，债券投资组合的管理对商业银行有着越来越重要的意义。
3. 组合管理最终目的是通过增强主动管理能力来提高收益，因此，搭建债券组合管理的业绩归因分析框架，有利于更好地评估债券投资机构的投资收益来源，从而有针对性地强化组合投资能力。
# 债券投资组合管理框架
债券市场分析框架中，基本面、资金面、政策面、债券供需和情绪都会对债券市场形成影响，将上述因素结合起来展现出来的就是收益率曲线水平、形态和利差变化，这是组合管理的基础和顶层要求。
通常通过债券市场分析，能大致确定投资组合的久期杠杆操作方向，比如：
* 收益率曲线高位适合买入并加长久期，低位适合卖出并缩短久期；
* 陡峭和水平的曲线适合延长久期，倒挂的曲线适合缩短久期；
* 向上平移适合卖出并缩短久期，向下平移适合买入并延长久期；
* 看涨加杠杆，看跌减杠杆；看平，如果曲线陡峭，可以加杠杆，如果曲线平坦，最好减杠杆。
第一，基于投资指导方针，确定投资目标，设定限制条件。
第二，选取合适的交易工具，利用不同类别的资产实现进行组合，基于宏观形势和市场时机进行择时操作。bond fx deposit note derivatives such as ABS
第三，构建投资组合，对于不同组合进行比较分析，加以优化调整 -> expected yield and volatility -> asset class matrix -> weight & portfolio -> higher Sharpe ratio + lower correlation => risk hedge => higher return
  1) what to invest: asset class/type + industry -> interest rate + credit (e.g. Chengtou, financial etc) + option-embedded
  2) how much to invest: leverage duration strategy + credit strategy
第四，实施动态风险管理，应用风险计量、情景分析、压力测试等工具进行动态监测，实行合规检查。duration, exposures, DV01, VAR etc
第五，开展业绩归因，分析收益来源。客观分析法和主观分析法。 e.g.bond portfolio -> coupon rate + capital gains

# 债券组合业绩归因分析模型原理
1. Models: 
* Brinson 分解模型：资产配置贡献；择股能力贡献；交互贡献
* W-T duration, Breukelen , Campisi


2. Campisi:
* income return
* price return: treasury effect; spread effect; selection effect
* 总收益＝利息收入＋价格变动收益
*      ＝利息收入＋基准曲线变动收益＋个券选择效应
*      ＝利息收入＋国债效应＋信用利差效应＋个券选择效应
*      ＝利息收入＋国债效应(平移＋扭动＋蝶形)＋信用利差效应＋个券选择效应
～ benchmark 

inputs:
* bond portfolio market value weight
* total return
* duration at t0
* yield curve at t0 & t1
* nominal weight
* industry --> treasury yield changes (matching average duration) 
* industry --> spread changes

3.
* yield curve:
1. shift effect
2. twist effect
* excess
1. allocation effect
2. selection effect

[Reference](http://zxfile.tdx.com.cn/yb/201812/309D1637F643932F238E27CA1A03B501_%E9%95%BF%E6%B1%9F%E8%AF%81%E5%88%B8-%E9%87%91%E8%9E%8D%E5%B7%A5%E7%A8%8B%E4%B8%93%E9%A2%98%E6%8A%A5%E5%91%8A%EF%BC%9AFOF%E7%B3%BB%E5%88%97%E4%B9%8B%E5%80%BA%E5%9F%BA%E7%BB%A9%E6%95%88%E5%BD%92%E5%9B%A0%E4%BD%93%E7%B3%BB%EF%BC%88%E4%B8%8B%EF%BC%89-181226.pdf)
[Reference - 中信建投债基简介＋归因模型](http://pdf.dfcfw.com/pdf/H3_AP201905311333096742_1.pdf)