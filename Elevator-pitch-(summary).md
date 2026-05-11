# Distributional Effects of Wage Dispersion in a Small Open Economy: A HANK Approach

> **Research Proposal Summary**

---

## Table of Contents

- [Motivation](#motivation)
- [Contribution and Model](#contribution-and-model)
  - [Production Structure](#production-structure)
  - [Labor Market](#labor-market)
  - [Households and Monetary Policy](#households-and-monetary-policy)
- [Objectives and Expected Results](#objectives-and-expected-results)
- [References](#references)

---

## Motivation

Commodity and terms-of-trade cycles are a defining feature of business fluctuations in emerging small open economies (SOEs). A large body of macroeconomic research has documented their aggregate effects on output, the current account, and monetary conditions (Aguiar & Gopinath, 2007; Schmitt-Grohé & Uribe, 2017). Yet these frameworks share a common blind spot: they are built around a representative household and therefore have nothing to say about how the gains and losses from external shocks are distributed across workers.

The distributional dimension matters because trade shocks hit different workers very differently:

- When global commodity prices rise — lifting the relative price of a country's exportable goods — firms in the **export sector** expand employment and bid up wages.
- Workers in **import-competing industries** face the reverse: contraction in demand, wage pressure, and job losses.
- **Non-tradable workers** are affected only indirectly, through general equilibrium spillovers in factor and goods markets.

The income distribution therefore shifts endogenously with the terms of trade in ways that neither representative-agent models nor the existing open-economy HANK literature fully captures. Mello & Martinez (2023) document precisely these patterns at the local labor-market level, showing that trade shocks generate substantial dispersion in both average earnings and higher-order earnings risk across exposed workers.

---

## Contribution and Model

This project builds a quantitative **Heterogeneous-Agent New Keynesian (HANK) model** for a small open emerging-market economy that places the *sectoral labor-income channel* at the center of the analysis.

### Production Structure

The model features three production sectors — **exportable**, **importable**, and **non-tradable** — following Schmitt-Grohé & Uribe (2017, Ch. 7), which allows terms-of-trade shocks to shift labor demand asymmetrically across sectors and generate endogenous wage dispersion.

This stands in contrast to the two main predecessors in the open-economy HANK literature:

| Framework | Production Side | Redistributive Channel |
|---|---|---|
| **Galí & Monacelli (2005)** — adopted by Auclert et al. (2021) | Single domestic composite good; wages set uniformly by a representative union à la Calvo | Real income channel (expenditure shares on traded goods) |
| **Guo et al. (2023)** | Tradable vs. non-tradable sectors, but tradable block undivided | Primarily financial channel (heterogeneity in asset/liability positions) |
| **This paper** | Three sectors: exportable, importable, non-tradable | **Sectoral labor-income channel** (endogenous wage reallocation across sectors) |

The CES aggregation of domestic goods in Galí–Monacelli is particularly problematic for our purposes: since the same composite good is both consumed internally and exported. Hence, an increase in domestic wages, common to all firms, would accrue equally across workers. 

### Labor Market

On the labor market side, the model should borrow extensively from Ruhe (2025), whose **search-and-matching** framework, allows for endogenous wage dispersion across sectors.

Sectoral wages and employment emerge **endogenously** from the equilibrium of directed-search markets, fluctuating with the commodity and trade conditions that drive sectoral labor demand. Inter-sectoral wage differentials can therefore persist along the business cycle transition path — a quantitatively important feature given the large and time-varying sectoral wage gaps observed in Brazilian labor market data.

### Households and Monetary Policy

- Households are **heterogeneous** in their sector of employment and face **uninsurable idiosyncratic income risk**.
- A monetary authority sets interest rates according to a standard rule.

---

## Objectives and Expected Results

### Primary Objective

Trace how terms-of-trade and commodity price shocks alter the **joint distribution of income and welfare** across households — not just aggregate output and the trade balance.

### Expected Results

**1. Distributional dispersion from commodity shocks**

Terms-of-trade shocks are expected to generate meaningful dispersion in income growth across households over and above their aggregate effects. Workers in the export sector gain during commodity booms while import-competing workers lose. With incomplete markets, the resulting precautionary-saving responses feed back into aggregate dynamics, potentially amplifying or dampening the response relative to a representative-agent benchmark.

**2. Richer monetary policy and exchange rate incidence**

The distributional implications of monetary policy and exchange rate movements are expected to look qualitatively different once the sectoral labor-income channel is operative. A depreciation, for instance, raises export-sector wages while simultaneously increasing the domestic cost of importables — a redistributive combination that the real income and financial channels of Auclert et al. (2021) and Guo et al. (2023) alone cannot fully capture.

---

## References

- Aguiar, M. & Gopinath, G. (2007). Emerging market business cycles: The cycle is the trend. *Journal of Political Economy*, 115(1), 69–102.
- Auclert, A., Rognlie, M., Souchier, M. & Straub, L. (2021). Exchange rates and monetary policy with heterogeneous agents: Sizing up the real income channel. *NBER Working Paper 28282*.
- Galí, J. & Monacelli, T. (2005). Monetary policy and exchange rate volatility in a small open economy. *Review of Economic Studies*, 72(3), 707–734.
- Gopinath, G., Boz, E., Casas, C., Díez, F. J., Gourinchas, P.-O. & Plagborg-Møller, M. (2020). Dominant currency paradigm. *American Economic Review*, 110(3), 677–719.
- Guo, X., Ottonello, P. & Perez, D. J. (2023). Monetary policy and redistribution in open economies. *Journal of Political Economy Macroeconomics*, 1(1), 191–241.
- Kaplan, G., Moll, B. & Violante, G. L. (2018). Monetary policy according to HANK. *American Economic Review*, 108(3), 697–743.
- Mello, M. & Martinez, I. (2023). Trade shocks and higher-order earnings risk in local labor markets. *Working Paper*.
- Ruhe, A. P. (2025). Informality, heterogeneity, and the business cycle. *Working Paper, FGV EPGE*.
- Schmitt-Grohé, S. & Uribe, M. (2017). *Open Economy Macroeconomics*. Princeton University Press.
