Two types of Pumps
# 1. Dynamic (Non-Positive) pumps
- Used for low pressure (250-300 psi), high volume flow rate applications
- They cant withstand high pressure, hence we dont use them in fluid power applications
- Generally used to transport fluids from one location to another
# 2. Positive Displacement pumps
- Fixed amount of fluid is pushed through the system per revolution of pump shaft, neglecting small internal leakage
	- Hence it's very precise
- Can stand high pressures -- upto 800 bar
- Small, and has high volumetric efficiency
- Usually a pressure relief valve is used to protect the pump against overpressure
- Two types, by type of motion
	1. Rotary
	2. Reciprocating

- By design, 
	1. Gear pumps
	2. Vane pumps
	3. Piston pumps

## 2.1 Gear Pumps
- Gear pumps are rotary positive displacement pumps that move fluid by trapping it between gear teeth as they rotate inside a close-fitting casing.
- Fixed displacement only by geometrical necessity
### 2.1.1 External gear pumps
- Two identical gears mesh and rotate side by side in opposite directions
- ![[External pumps.png|400]]
- *Volumetric displacement per revolution* of this pump is calculated as follows:
	- $$V_{D}=\frac{\pi}{4}(\underbrace{ D_{o}^{2} }_{ \text{Tip Diameter} }-\overbrace{ D_{i}^{2} }^{ \text{Root Diameter} })\times \underbrace{ w }_{ \text{Gear width }} \text{ }(m^{3}/\text{rev})$$
- *Theoretical flow rate* is determined as follows:
	- $$Q_{th}=V_{D} \times \underbrace{ N }_{\text{Rotational Speed in rpm}}$$
- As there is clearance at the tip of the gear teeth oil can leak back towards the suction line, thus reducing the actual volume flow rate.  This internal leakage called _**pump slippage**_ is identified by volumetric efficiency $\eta_{v}$ defined as $\large{\eta_{v}=\frac{Q_{act}}{Q_{th}}}$
- Therefore, actual flow rate:
	- $$Q_{act}=Q_{th} \times \underbrace{ \eta_{v} }_{ \text{Volumetric efficiency of pump} }$$
### 2.1.2 Internal Gear Pumps
- Utilizes an inner externally cut gear (idler) meshing inside a larger outer internally cut rotor gear.
- ![[Internal pumps.png|400]]

### 2.1.3 Lobe Pumps
- A **lobe pump** is a rotary positive displacement pump that transfers fluid using synchronized lobed rotors turning inside a close-fitting housing
- --- start-multi-column: ID_6u47
```column-settings
Number of Columns: 2
Largest Column: standard
```

![[2 lobe pump.png|300]]

--- column-break ---

![[3 lobe pump.png|300]]

--- end-multi-column
## 2.2 Vane Pumps
![[Vane pump.png|400]]
- Freely moving (radial) vanes are located on the slots of the cylinder.
- Eccentricity is given by: $\Large{e=\frac{{\overbrace{ D_{c} }^{ \text{Cam Ring } }-\overbrace{ D_{r} }^{ \text{Rotor Ring }}}}{2}}$
- Volumetric Displacement per revolution: $\Large {Q=\frac{\pi}{4}(D_{c}^{2}-D_{r}^{2})L}$ where $L$ is width of rotor
- They're good for Low Viscosity Fluids at High Pressures, and develop good vacuum
- They're complex and not fit for high pressure applications

### 2.2.1 Unbalanced Vane Pumps
- Fixed OR variable displacement (by shifting the eccentricity between the circular housing and rotor to alter fluid output)
- Features a circular cam ring (housing) with a central rotor mounted **eccentrically** (offset from the ring's center). This eccentricity creates expanding and contracting volume chambers as the rotor turns.
- Has **one inlet port and one outlet port**.

### 2.2.2 Balanced Vane Pumps
- Fixed displacement only
- Features an **elliptical (cam-shaped) housing** with the rotor mounted directly in the geometric center.
- Has **two inlet ports and two outlet ports**, mounted directly opposite of each other

## 2.3 Piston Pumps
- It is the reciprocating motion that gives rise to the pumping process. 
- A series of reciprocating pistons are involved in this.   
- Normally used for pressures in excess of 200 bar.

Of two types:
1. Axial Design: Pistons parallel to cylinder block
	- In-line Piston
	- Swash plate
		- ![[swash-plate axial pump 1.png|300]]
		- ![[swash-plate axial pump 2.png|300]]
		- ![[swash-plate axial pump 3.png|300]]
2. Radial Design
	- The pistons are in constant contact due to the centrifugal force.
	- The pumping action is due to the eccentricity of the rotor with respect to the reaction ring
	- 

# 3. Pump Performance
$$
\text{Volumetric Efficiency }(\eta_{v})=\frac{{\text{actual flow (rate produced by pump)}}}{\text{theoretical flow (rate pump should produce)}} =\frac{\dot{Q}_{actual}}{\dot{Q}_{th}}
$$

| Type   | Efficiency |
| ------ | ---------- |
| Gear   | 80% to 90% |
| Vane   | 82 to 92%  |
| Piston | 90 to 98%  |
$$
\text{Mechanical Efficiency }(\eta_{m})=\frac{{\text{Pump at the impeller }}}{{\text{Actual power delivered to pump at the shaft}}}=\frac{{P\times \dot{Q}_{th}}}{T_{a}\times \omega }=\frac{T_{th}}{T_{a}}
$$

where:
$P=\text{Pressure rise across pump in Pa}$
$\dot{Q}_{th}=\text{Pump theoretical flow rate in } m^3/s$
$T_{a}=\text{Actual Torque delivered to pump in N.m}$
$T_{th}=\text{Theoretical torque input in N.m}$
$\omega=\text{Pump speed in rad/s}$

$$
\text{Overall efficiency } (\eta_{o})=\frac{\text{Actual power delivered by pump
}}{\text{Actual power delivered to pump}} = \eta_{v} \times \eta_{h}
$$



# 4. Pumping Theory
- All pumps operate on the princinple whereby a partial vacuum is created at the pump inlet due to internal operation of the pump.
- 
