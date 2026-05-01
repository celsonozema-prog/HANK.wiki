Small open economy version of a model with Calvo-type staggered price-setting:
[GALI_MONACCELLI 2005.pdf](https://github.com/user-attachments/files/27253625/GALI_MONACCELLI.2005.pdf)

**Goal:** Use this framework to analyze properties and macroeconomic implications of alternative monetary policy regimes: 1) Taylor-rule with PPI; 2)Taylor-rule with CPI; 3) Exchange rate peg;

### Model
#### Environment
* Continuum of identical small-open economies (SOEs)
* **Different economies are subject to imperfectly correlated productivity shocks** 

> [NDC HANK:](https://github.com/celsonozema-prog/HANK/wiki/Main#Ideas) one easy way of implementing our NDC-HANK is by imposing imperfectly correlated external demand and supply shocks)
#### Households
Preferences: Each SOE is inhabited by a **representative household** who maximizes

$$\mathbb{E}_0 \sum_{t=0}^{\infty} \beta^t \left( \frac{C_t^{1-\sigma}}{1-\sigma} - \frac{N_t^{1+\varphi}}{1+\varphi} \right)$$

where $N_t$ denotes hours and $\mathbf{C_t}$ **is a composite consumption index** defined by

$$C_t \equiv \left[ (1-\alpha)^{\frac{1}{\eta}} C_{Ht}^{\frac{\eta-1}{\eta}} + \alpha^{\frac{1}{\eta}} C_{Ft}^{\frac{\eta-1}{\eta}} \right]^{\frac{\eta}{\eta-1}}$$

$C_{Ht}$ and $C_{Ft}$ are consumption indexes of domestic and imported goods

$$C_{Ht} \equiv \left[ \int_0^1 C_{Ht}(j)^{\frac{\varepsilon-1}{\varepsilon}} dj \right]^{\frac{\varepsilon}{\varepsilon-1}}, \quad C_{Ft} \equiv \left[ \int_0^1 C_{it}^{\frac{\gamma-1}{\gamma}} di \right]^{\frac{\gamma}{\gamma-1}}, \quad C_{it} \equiv \left[ \int_0^1 C_{it}(j)^{\frac{\varepsilon-1}{\varepsilon}} dj \right]^{\frac{\varepsilon}{\varepsilon-1}}$$

$\mathbf{C_{it}}$ **is an index of the quantity of goods $j$ imported from country $i$** and consumed by domestic households.

The allocation of expenditures between domestic and imported goods follows

$$C_{Ht} = (1-\alpha) \left(\frac{P_{Ht}}{P_t}\right)^{-\eta} C_t, \qquad C_{Ft} = \alpha \left(\frac{P_{Ft}}{P_t}\right)^{-\eta} C_t,$$

where $P_t \equiv \left[(1-\alpha)P_{Ht}^{1-\eta} + \alpha P_{Ft}^{1-\eta}\right]^{\frac{1}{1-\eta}}$ is the **consumer price index**
 
> [NDC HANK:](https://github.com/celsonozema-prog/HANK/wiki/Main#Ideas) **Notice how the home bias $(1-\alpha)$ enters the composite consumption index. I could use a similar device to artifically impose that imports supply and exports demand where different. This way, we would have import-heavy tradables (MT) and export-heavy tradables (XT) and external demand/supply curves would have conveniente multiplying factors**
> [NDC HANK:](https://github.com/celsonozema-prog/HANK/wiki/Main#Ideas) Alternatively, I can play with the elasticites of substitution among goods to get output skewed towards certain goods

