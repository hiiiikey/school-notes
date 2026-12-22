- Valves are used to perform a large variety of governing and controlling functions like:
	- Conditioning
	- Regulating
	- Restricting
	- Directing
	- Deciding
- Three basic types of valves
	1. Direction control
	2. Pressure control
	3. Flow control

# 1. Direction Control Valves
- Used to control direction of flow in hydraulic/pneumatic circuit.
- Types:
## 1. Check Valve
- The purpose of check valve is to permit free flow in one direction and prevent any flow in the opposite direction.
- ![[Check valve|200]] Symbol for check valves
## 2. Two-way valves
- Pilot-operated check valve
- Permits flow in the normally blocked opposite direction only if pilot pressure is applied at the pilot pressure port of the valve.
- A pilot piston has a larger area than the seat, so the pilot pressure needed is much lower than the load pressure it is overcoming. This is called the pilot ratio.
- ![[Pasted image 20261109220341.png|350]]
- Pilot lines can be internal (taken from within the valve) or external (drawn coming from elsewhere in the circuit). Either way, they’re dashed.
- ![[Pilot Operated Check Valve|300]] Symbol for a POCV
## 3. Three-way valve
- A 3-way valve is a directional control valve that has a single working port (A) and uses it for two jobs, alternately.
	1. **Pressurize it:** connect A to the pump (P), so oil goes out to the load.
	2. **Exhaust it:** connect A to the tank (T), so oil comes back and drains.
- That is where the three ports come from: P (pressure), A (working), and T (tank). You also see it written as a 3/2 valve (3 ports, 2 positions). 
- Because it has only one working port, it is usually used to run a **single-acting cylinder**, which is pushed out by oil and returned by a spring or by the load.
- Used to operate cylinder or motor in one direction.  Single acting cylinders retracted by spring or other means
--- start-multi-column: ID_1gsh
```column-settings
Number of Columns: 2
Largest Column: standard
```

![[Pasted image 20261109222323.png|300]]

--- column-break ---

![[Pasted image 20261109222337.png|300]]


--- end-multi-column 
## 4. Four Way Valvesl
- Has four ports (from functional point of view) and four internal passages.
- Can actuate double acting cylinder, rotary or sliding
- ![[four_three_valve_symbol.svg|500]]
- ![[Pasted image 20261109223330.png|400]]
	- **Closed center:** All ports are blocked. The cylinder is locked in place because oil is trapped on both sides. The pump has nowhere to send oil, so a relief valve must open or the oil heats up. Good for holding position, bad for efficiency.
	- **Open center:** All ports connect, so the pump flows freely to tank at low pressure and the cylinder can drift or be moved by hand. It’s used when you want zero holding force.
	- **Tandem center:** P connects to T, while A and B are blocked. This is the best of both. The cylinder stays locked and the pump unloads to tank at low pressure, which saves energy and avoids heat.
	- **Float center:** A and B connect to T, and P is blocked. The cylinder is free to be pushed by an outside force, with no pump flow wasted.

> A 4/2 valve is the same idea with only two positions (P to A and B to T, or P to B and A to T) and no center, so the actuator is always being driven one way or the other.


## 5. Shuttle Valve
- Shuttle valve provides a means for connecting two lines to one output 
- It permits a system to operate from either of two fluid power sources.
- ![[Shuttle Valve|300]]


# 2. Pressure Control Valvles

## 1. Pressure Relief Valves
- A relief valve is a normally closed valve that limits the maximum pressure in the system.
- **Cracking pressure** - Pressure which initially lifts the valve
- ![[Pasted image 20261109231512.png|400]]
	1. Simple (Direct acting)
		- One stage, spring does everything
	2. Compound (Operated by pilot)
		- This is two valves in one: a large main valve that actually passes the flow, held shut by only a light spring, and a small pilot valve that decides when the main one opens.
		- It increases the pressure sensitivity by reducing the pressure override.
		- Two stages, a small valve controlling a big valve through a pilot signal.

## 2. Pressure Reducing Valves
- A pressure reducing valve gives you a lower, steady pressure in one branch of a circuit that’s fed from a higher-pressure supply.
- The pump and main circuit may run at, say, 200 bar. But a clamp holding a delicate part might only be allowed 60 bar, or it would crush the part. A reducing valve in the clamp’s branch keeps that branch at 60 bar no matter how the main pressure moves.
- It only reduces pressure, not flow. Think of it as a regulator, like the one on a gas cylinder.
- Because it is normally open, it can’t protect the branch from a pressure spike caused by the load pushing back on the actuator. A relief valve is usually added in the branch for that.
- The reduced branch needs the main pressure to be higher than its setting, otherwise the valve just stays open and does nothing.
- ![[reducing valve.png]]![[Pasted image 20261110115606.png|400]]
- Why does a pressure reducing valve need a separate drain line to the tank?
	- Since the outlet side of the PRV is pressurized, oil tends to **leak past the spool or poppet and into the spring chamber**. If this leakage is allowed to accumulate, it creates pressure behind the spool. That pressure resists spool movement and interferes with the valve’s ability to close properly.
	- If the spool can’t move, the valve can’t control pressure accurately.
	- So, their **outlets remain pressurized**, and leakage must be properly managed.

## 3. Pressure Unloading Valve
- PUVs permit a pump to operate at minimum load
- The pump keeps turning but runs against almost no pressure, so it takes very little power and makes very little heat. Remember power = pressure × flow, so if the pressure is near zero, the power drawn is tiny.
- Difference between Relief Valves:
	- **Relief valve:** opens when its own inlet pressure gets dangerously high. It’s a safety limit.
	- **Unloading valve:** opens when a pilot signal from somewhere else in the circuit tells it to. It’s a regular working part of the circuit.
- The unloading valve gives oil an easy exit to tank
- it looks like a relief valve (offset arrow, spring on one side), but the pilot line comes from a different point in the circuit rather than from its own inlet, and a check valve sits on the pump side. Those two clues tell you it’s an unloading valve.
- ![[two_pump_unloading_circuit.svg|600]]
## 4. Sequencing Valve
- A sequence valve makes one branch of a circuit wait until another has finished.
- Normally closed, opens when pressure line reaches its setting.
- ![[sequence_valve_clamp_and_drill_circuit.svg|600]]
- ![[Pasted image 20261222200855.png]]
- The sequence of events:
	1. Pressure arrives at the junction. Cylinder 1 has an open path and moves first, because the sequence valve is closed (offset arrow).
	2. Cylinder 1 reaches the end of its stroke and stalls. Oil has nowhere left to go, so line pressure rises. This is the “stalling increases the pressure” from your text.
	3. At the valve’s setting, the pilot (from its own inlet, the dashed line on the left) overcomes the spring and the valve opens.
	4. Oil now flows through to cylinder 2, which starts moving while cylinder 1 stays clamped.
- Why does the pilot have to be drained externally?
	- A sequence valve’s outlet goes to a working actuator (instead of the tank in the case of a relief valve), which is under real pressure.
	- If the spring chamber drained into that outlet, the cylinder’s pressure would build up behind the spool and upset the setting. So the leakage gets its own dashed line straight to the tank.

## 5. Counterbalancing Valve
- A counterbalance valve is placed in the line leaving the side of the cylinder that the load is squeezing, and it holds back pressure there so the load can’t run away.
![[counterbalance_valve_vertical_cylinder.svg|600]]



# 3. Flow Control Valves
- They control 
	- flow rate 
	- velocity of cylinders
	- speed control of hydraulic motors

## 3.1 Needle Valve
- Designed to give fine control of flow in small-diameter piping
- ![[Pasted image 20261222221959.png]]
- $Q=C_{v}\sqrt{ \Delta P /\underbrace{ S_{g} }_{ \text{Specific gravity of the liquid} }}$

## 3.2 Non-Pressure Compensated Valve
- System pressures are relatively constant and motoring speeds arent too critical
- Flow rate ($\bar{Q}$) through a simple orifice depends on two factors: the orifice cross-sectional area ($\bar{A}$) and the **pressure differential** ($\Delta P$)
- They work on the principle that flow through an orifice will be constant if pressure drop remains constant

## 3.3 Pressure-Compensated Valve
- Combines a standard adjustable metering orifice with an internal, spring-loaded **compensator spool (hydrostat)** placed in series.
- **Best Used For**: Machine tools, feed drives, conveyors, and winches where uniform movement speed must be maintained even as mechanical resistance varies.

# Methods of Actuating Valves
![[Pasted image 20261109230758.png|500]]
![[solenoid-actuated valve.png|500]]

