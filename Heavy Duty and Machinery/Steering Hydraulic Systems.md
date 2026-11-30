# Introduction
> 440 Backhoe Loader

![[Pasted image 20261105002424.png]]

- In this example of a 440 Backhoe Loader, the **implement and** **steering pump (1)** draws oil from the **hydraulic oil tank (2)** and sends the oil to the **backhoe control valve (3)**, where the oil is distributed to the **HMU (4)** at the base of the steering column.
- When the **steering wheel (5)** is turned, the HMU directs oil to the **steering cylinder (6)**, which turns the front wheels via linkages.
- In an emergency situation, such as a loss of engine or hydraulic power, the HMU acts like a metering pump, allowing the operator to maintain steering inputs without assistance from the engine-driven hydraulic system.

# HMU Components
The HMU meters the amount of oil sent to the steering cylinders or a steering directional valve _(if equipped)_ by the speed at which the steering wheel is turned.

![[Pasted image 20261105002657.png|300]]

- The HMU consists of a **control section (1)** and a **metering section (2)**. The two sections are hydraulically and mechanically connected.
- The control section of the HMU includes a **spool (3)** in a **sleeve (4)**, and a **pin (5)**, which connects the **drive (6)** to the spool and sleeve through a **hole (7)**. The shaft of the steering column is splined to the spool.
- In the metering section of the HMU the drive is splined to the **rotor (8)**, which turns inside the **stator (9)**.
- The HMU ensures a metered amount of oil flow. This is what allows precise steering movements. Turning the wheel rotates a metering gerotor inside the unit, and each bit of rotation sends out a fixed, measured volume of oil.
- If there is no steering wheel input from the operator, the **metering section** _(rotary spool)_ **(3)** does not rotate and the HMU is in the HOLD position.

---
![[Pasted image 20261105003231.png|400]]

- **Supply oil (1)** flows into the **HMU (2)**. If there is no steering wheel input from the operator, the **metering section** _(rotary spool)_ **(3)** does not rotate and the HMU is in the HOLD position. The passages in the spool provide an orificed drain path to the tank for the **signal oil (4)**.
- This steering signal drain strategy creates a slight steering signal pressure sent to the pump compensator when the steering system is in HOLD, to ensure pump flow and system pressure in the STANDBY condition is sufficient to provide full steering functionality.
- The oil in the **steering cylinders (5)** is trapped, which keeps the wheels pointing in the same direction as last commanded and prevents external forces from deflecting their direction.
- The HMU also contains two **crossover relief and** **makeup valves (6)** used to dampen the shock on the steering cylinders and prevent cavitation in the system when the steering cylinders reach the end of each stroke.

- Sometimes, machines are equipped with a steering control valve, oil from the **HMU (1)** is directed to the ends of the **steering control valve spool (2)** rather than directly to the steering cylinders.
# Special Steering Types

## Command Control Steering
- The Command Control Steering (CCS) system can be found on some medium wheel loaders and uses a **steering pilot control valve (1)** in place of an HMU.
	- The steering pilot control valve directs low pressure pilot oil, which acts as the main steering unit

## STIC Lever Steering
- It's a load sensing system

## Electro-Hydraulic Steering
Here, electrical signals from the control lever/joystick along with other sensor data is sent to an ECM. The ECM sends output signals to an EH steering control valve to provide primary and secondary steering.

- The hydraulic valve:
	1. Meters oil to the steering valve
	2. Direct supply oil to the cylinders
- The electronic system:
	1. Contains a Steering control module
	2. Has an LED for troubleshooting purposes


# Secondary Steering Systems
1. Electric motor driven pump
	- ![[Pasted image 20261105005639.png|300]]
	- If a low steering system pressure is sensed, the **ECM (1)** sends power to the **steering motor relay (2)** to turn ON the **secondary steering motor (3)**. The motor powers the **secondary steering pump (4)**, which then draws oil from the main hydraulic oil **tank (5)** through a **suction line (6)**. Pump discharge is directed to the main steering valve through another **line (7)**.
	- The secondary steering pump contains a **load sensing valve (8)** and a **relief valve (9)**. A **resolver valve (10)** in the main steering valve sends load sensing **signal pressure (11)** back to the load sensing valve to control the amount of flow from the secondary steering pump. The relief valve limits the maximum steering system pressure from the secondary pump
2. Ground driven pump
	- ![[Pasted image 20261105005714.png|300]]
	- In a secondary steering system with a ground driven pump, this **secondary pump (1)** is attached to the **transmission**  **output gears (2)** and rotates whenever the machine is moving. Since the secondary steering pump rotates regardless of need, **check valves (3)** and a **diverter valve (4)** are required to direct the oil flow to the correct location.
	- As the secondary pump turns, it draws oil from the hydraulic tank and directs it to the diverter valve. When the primary steering pump provides appropriate oil flow, the check valve directs **main pump oil (5)** to keep the diverter valve open. With the diverter valve open, the secondary steering pump oil is directed straight back to the **tank (6)**. When the primary steering pump fails to provide sufficient oil flow _(pump fails or the engine stops while the machine is moving)_, the diverter valve closes _(shown)_ and the secondary steering pump oil is directed to the **steering control valve (7)**.
	- The **relief valve (8)** limits the maximum steering system pressure from the secondary pump.
3. Steering accumulators
	- ![[Pasted image 20261105005826.png|300]]
	- In a steering system using **accumulators (1)**, the **steering pump (2)** sends oil through a one-way **check valve (3)** to the **manifold (4)** to charge the accumulators. The accumulators are nitrogen charged and provide the energy for all steering operations. During typical operation, the steering pump flow maintains the accumulators' charge pressure at a predetermined setting. The accumulators' pressurized oil is discharged through the manifold to provide **supply oil (5)** for the steering system. If there is a loss of steering pump oil flow, the accumulators continue to discharge until depleted to provide a secondary steering capability.
	- The manifold contains a **bleed down solenoid (6)** and a **relief valve (7)**. The bleed down drains pressure oil from the accumulators when the machine is not in operation. The relief valve limits the maximum steering system pressure sent from the manifold.
4. 


