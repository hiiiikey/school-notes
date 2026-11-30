N.B - I wrote all of this by hand, and I will definitely be able to show proof of this on our class
# 1. 

Given:
- $T_{1}=-10\degree C=263K$
- $P_{1}=\text{1 bar}=P_{4}$
- $T_{2}=50\degree C=323K$
- $P_{2}=\text{10 bar}=P_{3}$
- n=1.3
- $\gamma=1.4$
- $C_{p}=1.00kJ/kg.K$

Required: Theoretical C.O.P

Solution:
$R=C_{p}\frac{(\gamma-1)}{\gamma}=1.00\times \frac{0.4}{1.4}=0.2857kJ/kg.K$

$T₂ = T₁ (P₂/P₁)^((n−1)/n) = 263 × 10^(0.3/1.3) = 263 × 1.701 = 447.4 K$
$T₄ = T₃ / 1.701 = \frac{323}{1.701} = 189.9 K$ ... since pressure ratio $r_p$ is the same for this cycle

Polytropic Compressor Work -> $W_{c}=\frac{n}{n-1}(P_{2}V_{2}-P_{1}V_{1}) \implies W_{c}=\frac{n}{n-1} \times R \times (T_{2}-T_{1})$

Therefore, compressor work becomes $W_{c}=228.3kJ/kg$

Polytropic Expander Work -> $W_{e}=\frac{n}{n-1}\times R\times (T_{3}-T_{4})=164.8kJ/kg$

Net work input -> $W_{c}-W_{e}=228.3-164.8=63.5kJ/kg$

$Q_{R}=C_{P}(T_{1}-T_{4})=1.00 \times (263-189.9)=73.1kJ/kg$

$COP=Q_{R}/W_{net}=\frac{73.1}{63.5}=\boxed{1.15}$

# 2.

**Given:** 
- T₁ = −10°C = 263 K, 
- T₃ = 40°C = 313 K, 
- pressure ratio r = 10/1 = 10, 
- $ṁ = 1 kg/s$
- $η_c = 0.80, η_e = 0.90$ 


First, find the ideal (isentropic) temperature $T_{2s}$ at the compressor outlet:
$$T_{2s} = T_1 \left(\frac{P_2}{P_1}\right)^{\frac{\gamma - 1}{\gamma}} = 263 \times \left(\frac{10}{1}\right)^{\frac{1.4 - 1}{1.4}} = 263 \times 10^{0.2857} \approx 507.77\text{ K}$$

Now use the compressor's isentropic efficiency to find actual outlet temperature

$$\eta_c = \frac{T_{2s} - T_1}{T_2 - T_1} \implies T_2 - T_1 = \frac{507.77 - 263}{0.80} = 305.96\text{ K}$$
$$T_2 = 263 + 305.96 = 568.96\text{ K}$$
Now for $T_{4}$:

$$T_{4s} = T_3 \left(\frac{P_4}{P_3}\right)^{\frac{\gamma - 1}{\gamma}} = 313 \times \left(\frac{1}{10}\right)^{\frac{1.4 - 1}{1.4}} = \frac{313}{1.9307} \approx 162.12\text{ K}$$
$$\eta_e = \frac{T_3 - T_4}{T_3 - T_{4s}} \implies T_3 - T_4 = 0.90 \times (313 - 162.12) = 135.79\text{ K}$$
$$T_4 = 313 - 135.79 = 177.21\text{ K}$$

i) To find refrigeration capacity:
$$\dot{Q}_R = \dot{m} C_p (T_1 - T_4)$$
$$\dot{Q}_R = 1 \times 1.00 \times (263 - 177.21) = {85.79\text{ kW}}\text{ or 24.39 TR}$$
ii) C.O.P of the system, given $\gamma = 1.4$, and Cp = 1.00 kJ/kg·K
$$\dot{W}_c = \dot{m} C_p (T_2 - T_1) = 1 \times 1.00 \times 305.96 = 305.96\text{ kW}$$
$$\dot{W}_e = \dot{m} C_p (T_3 - T_4) = 1 \times 1.00 \times 135.79 = 135.79\text{ kW}$$
$$\dot{W}_{\text{net}} = \dot{W}_c - \dot{W}_e = 305.96 - 135.79 = 170.17\text{ kW}$$
$$\text{C.O.P.} = \frac{\dot{Q}_R}{\dot{W}_{\text{net}}} = \frac{85.79}{170.17} =\boxed{0.504}$$
# 3. 
Given:
* Lower (cold space) temperature: $T_L = -20^\circ\text{C} = 253\text{ K}$
* Higher (atmosphere) temperature: $T_H = 45^\circ\text{C} = 318\text{ K}$
* Heat extracted ($\dot{Q}_L$): $150\text{ kJ/min} = \frac{150}{60} = 2.5\text{ kJ/s} = 2.5\text{ kW}$

For a reversible Carnot refrigerator, the Coefficient of Performance depends only on the absolute temperatures:
$\text{C.O.P.} = \frac{T_L}{T_H - T_L} = \frac{253}{318 - 253} = \frac{253}{65} \approx 3.892$

Finding the work required:
$\dot{W} = \frac{\dot{Q}_L}{\text{C.O.P.}}=\frac{2.5}{3.8923} ={0.642\text{ kW}}$

# 4. 

Given:
* Mass of fish: $m = 50\text{ tons} = 50,000\text{ kg}$
* Initial (supply) temperature: $T_1 = 35^\circ\text{C} = 308\text{ K}$
* Freezing point: $T_f = -5^\circ\text{C}$
* Final (storage) temperature: $T_2 = -10^\circ\text{C} = 263\text{ K}$
* Specific heats: $C_{p,\text{above}} = 2.94\text{ kJ/kg}^\circ\text{C}$, $\quad C_{p,\text{below}} = 1.26\text{ kJ/kg}^\circ\text{C}$
* Latent heat of freezing: $L = 250\text{ kJ/kg}$
* Cooling time: $t = 43,200s$

a. Capacity of the Refrigerating Plant
	The total heat removed from the fish consists of three stages:
	1. Sensible heat above freezing $35^\circ\text{C}{\text{ to }} -5^\circ\text{C}$
	$Q_1 = m \cdot C_{p,\text{above}} \cdot (T_1 - T_f) = 50,000 \times 2.94 \times [35 - (-5)] = 5,880,000\text{ kJ}$
	2. Latent heat of freezing (at $-5^\circ\text{C}$)
	 $Q_2 = m \cdot L = 50,000 \times 250 = 12,500,000\text{ kJ}$
	 3. Sensible heat below freezing ($-5^\circ\text{C}$ to $-10^\circ\text{C}$)
	 $Q_3 = m \cdot C_{p,\text{below}} \cdot (T_f - T_2) = 50,000 \times 1.26 \times [-5 - (-10)] = 315,000\text{ kJ}$

So, total heat removed becomes:
	$Q_{\text{total}} = Q_1 + Q_2 + Q_3 = 5,880,000 + 12,500,000 + 315,000 = 18,695,000\text{ kJ}$

Therefore, refrigeration capacity $\dot{Q}$
	$\dot{Q} = \frac{Q_{\text{total}}}{t} = \frac{18,695,000}{43,200} = {432.75\text{ kW}}$

b. Carnot C.o.P:
	$\text{C.O.P.}_{\text{Carnot}} = \frac{T_L}{T_H - T_L} = \frac{263}{308 - 263} = \frac{263}{45} = {5.84}$

c. Power Required to Run the Plant
	$\text{C.O.P.}_{\text{actual}} = \frac{\text{C.O.P.}_{\text{Carnot}}}{2.5} = \frac{5.8444}{2.5} \approx 2.338$
	$\dot{W} = \frac{\dot{Q}}{\text{C.O.P.}_{\text{actual}}} = \frac{432.75}{2.338} = {185.11\text{ kW}}$

# 5. 
Take $\gamma = 1.4$ and $C_p = 1.005\text{ kJ/kg}\cdot\text{K}$ for air, and $1\text{ TR} = 3.5\text{ kW}$:
* Cooling load: $\dot{Q} = 10\text{ tons} = 10 \times 3.5 = 35\text{ kW}$
* Ambient conditions: $P_1 = 0.9\text{ atm}$, $\quad T_1 = 20^\circ\text{C} = 293\text{ K}$
* Pressures: $P_2 = 1.1\text{ atm}$ (after ramming), $P_3 = P_4 = 3\text{ atm}$ (main compressor), $P_5 = P_6 = 4\text{ atm}$ (auxiliary compressor), $P_7 = 1.02\text{ atm}$ (cabin)
* Efficiencies: $\eta_c = 0.85$ (compressors), $\quad \eta_t = 0.80$ (turbine)
* Cabin exit temperature: $T_8 = 25^\circ\text{C} = 298\text{ K}$

Isentropic Ramming (Process 1–2)
$$T_2 = T_1 \left(\frac{P_2}{P_1}\right)^{\frac{\gamma - 1}{\gamma}} = 293 \times \left(\frac{1.1}{0.9}\right)^{0.2857} = 293 \times 1.0590 = 310.29\text{ K}\text{ (or } 37.29^\circ\text{C)}$$

Main Compressor (Process 2–3)
Find the isentropic outlet temperature $T_{3s}$:
$$T_{3s} = T_2 \left(\frac{P_3}{P_2}\right)^{0.2857} = 310.29 \times \left(\frac{3}{1.1}\right)^{0.2857} = 310.29 \times 1.3320 = 413.30\text{ K}$$

Use compressor efficiency ($\eta_c = 0.85$) to find the actual temperature $T_3$:
$$T_3 = T_2 + \frac{T_{3s} - T_2}{\eta_c} = 310.29 + \frac{413.30 - 310.29}{0.85} = 431.48\text{ K}\text{ (or } 158.48^\circ\text{C)}$$
First Heat Exchanger (Process 3–4)
Since $50\%$ of the total heat (enthalpy measured above $0^\circ\text{C}$) is removed in the first heat exchanger using ram air:
t_4 = 0.50 \times t_3 = 0.50 \times 158.48^\circ\text{C} = 79.24^\circ\text{C}$
$T_4 = 79.24 + 273 = 352.24\text{ K}$

Auxiliary Compressor (Process 4–5)
Find the isentropic outlet temperature $T_{5s}$:
$T_{5s} = T_4 \left(\frac{P_5}{P_4}\right)^{0.2857} = 352.24 \times \left(\frac{4}{3}\right)^{0.2857} = 352.24 \times 1.0857 = 382.42\text{ K}$

Use compressor efficiency ($\eta_c = 0.85$) to find the actual temperature $T_5$:
$T_5 = T_4 + \frac{T_{5s} - T_4}{\eta_c} = 352.24 + \frac{382.42 - 352.24}{0.85} = 387.75\text{ K}\text{ (or } 114.75^\circ\text{C)}$

Second Heat Exchanger (Process 5–6)
Since $30\%$ of the total heat (above $0^\circ\text{C}$) is removed in the second heat exchanger, $70\%$ remains:
$t_6 = 0.70 \times t_5 = 0.70 \times 114.75^\circ\text{C} = 80.32^\circ\text{C}$
$T_6 = 80.32 + 273 = 353.32\text{ K}$

Cooling Turbine (Process 6–7)
Find the isentropic outlet temperature $T_{7s}$:
$T_{7s} = T_6 \left(\frac{P_7}{P_6}\right)^{0.2857} = 353.32 \times \left(\frac{1.02}{4}\right)^{0.2857} = 353.32 \times 0.6770 = 239.21\text{ K}$

Use turbine efficiency ($\eta_t = 0.80$) to find the actual temperature $T_7$:
$T_7 = T_6 - \eta_t (T_6 - T_{7s}) = 353.32 - 0.80 \times (353.32 - 239.21) = 262.03\text{ K}\text{ (or } -10.97^\circ\text{C)}$

Mass Flow Rate of Air ($\dot{m}$)
Air absorbs the $35\text{ kW}$ cabin load as it warms from $T_7$ to $T_8$:
$\dot{m} = \frac{\dot{Q}}{C_p (T_8 - T_7)} = \frac{35}{1.005 \times (298 - 262.03)} = \frac{35}{36.15} \approx 0.968\text{ kg/s}$

Step 9: Find (a) Power Required and (b) C.O.P.
a) Power required:
  $$\dot{W} = \dot{m} C_p (T_3 - T_2) = 0.9682 \times 1.005 \times (431.48 - 310.29) ={117.92\text{ kW}}$$
  b) C.O.P. of the system:
   $\text{C.O.P.} = \frac{\dot{Q}}{\dot{W}} = \frac{35}{117.92} \approx \mathbf{0.297}$

# 6.

Given:
* Cooling load: $\dot{Q} = 10\text{ tons} = 10 \times 3.5 = 35\text{ kW}$
* Ambient conditions: $P_1 = 0.9\text{ atm}$, $\quad T_1 = 25^\circ\text{C} = 298\text{ K}$
* Ram pressure: $P_2 = 1\text{ atm}$
* Compressor outlet pressure: $P_3 = P_4 = P_5 = 3.5\text{ atm}$
* Cabin pressure: $P_6 = 1.03\text{ atm}$
* Efficiencies: $\eta_c = 0.75$ (compressor), $\quad \eta_t = 0.70$ (turbine)
* Cabin exit temperature: $T_7 = 25^\circ\text{C} = 298\text{ K}$

Isentropic Ramming (Process 1–2)
$$T_2 = T_1 \left(\frac{P_2}{P_1}\right)^{\frac{\gamma - 1}{\gamma}} = 298 \times \left(\frac{1}{0.9}\right)^{0.2857} = 298 \times 1.0306 = 307.11\text{ K}\text{ (or } 34.11^\circ\text{C)}$$
$$T_{3s} = T_2 \left(\frac{P_3}{P_2}\right)^{0.2857} = 307.11 \times \left(\frac{3.5}{1}\right)^{0.2857} = 307.11 \times 1.4304 = 439.28\text{ K}$$
$$T_3 = T_2 + \frac{T_{3s} - T_2}{\eta_c} = 307.11 + \frac{439.28 - 307.11}{0.75} = 483.33\text{ K}\text{ (or } 210.33^\circ\text{C)}$$
Air-Cooled Heat Exchanger (Process 3–4)
$$t_4 = 0.50 \times t_3 = 0.50 \times 210.33^\circ\text{C} = 105.17^\circ\text{C}$$
$$T_4 = 105.17 + 273 = 378.17\text{ K}$$

Evaporator Cooling (Process 4–5)
$$T_5 = T_4 - 10 = 378.17 - 10 = 368.17\text{ K}\text{ (or } 95.17^\circ\text{C)}$$

Cooling Turbine (Process 5–6)
$$T_{6s} = T_5 \left(\frac{P_6}{P_5}\right)^{0.2857} = 368.17 \times \left(\frac{1.03}{3.5}\right)^{0.2857} = 368.17 \times 0.7051 = 259.58\text{ K}$$
$$T_6 = T_5 - \eta_t (T_5 - T_{6s}) = 368.17 - 0.70 \times (368.17 - 259.58) = 292.15\text{ K}\text{ (or } 19.15^\circ\text{C)}$$

Mass Flow Rate of Air ($\dot{m}$)
$$\dot{m} = \frac{\dot{Q}}{C_p (T_7 - T_6)} = \frac{35}{1.005 \times (298 - 292.15)} = \frac{35}{5.879} \approx 5.955\text{ kg/s}$$
a) Power required:
$\dot{W} = \dot{m} C_p (T_3 - T_2) = 5.955 \times 1.005 \times (483.33 - 307.11) ={1054.7\text{ kW}}$

b) C.O.P. of the system:
$\text{C.O.P.} = \frac{\dot{Q}}{\dot{W}} = \frac{35}{1054.7} = {0.0332}$

