# 1. Input Parameters Reference

These are the variables you configure in the user interface.

### A. Motor Configuration
* **Motor:** The specific motor curve used for simulation.
    * *Options:* Falcon 500, Kraken X60, NEO, etc.
    * *Code reference:* `MOTORS` array. Uses Free Speed, Stall Torque, Stall Current, and Free Current.
* **Voltage:** The operating voltage of the motor.
    * *Default:* 12V. (Note: In FRC, battery voltage often sags to 10-11V under load, so calculations at 12V are "best case").
* **# of Motors:** The number of motors mechanically linked to drive the same shaft.
    * *Effect:* Doubles/Triples the torque, reducing spin-up and recovery times. Does *not* increase maximum speed.

### B. Efficiency Factors
* **Gearbox Efficiency (%):** Represents mechanical loss due to friction in gears, grease, and bearings.
    * *Typical:* 90-95% for single stage, 85-90% for multi-stage.
    * *Math:* Multiplies available torque by `(Efficiency / 100)`.
* **Shot Efficiency (%):** Represents energy transfer loss when the wheel hits the ball (compression heat, slip, vibration).
    * *Math:* Used to calculate how much rotational energy is removed from the wheel to launch the ball.

### C. Mechanical & Projectile Geometry
* **Shooter Style:**
    * **Hood (1):** One active wheel against a static wall/hood.
    * **Dual Wheel (2):** Two active wheels spinning in opposite directions.
    * *Math:* Dual Wheel doubles the System Moment of Inertia (MOI) and doubles the available motor torque (assuming you mirror the motor setup).
* **Wheel Mass (lbs):** Weight of the main launching wheel.
* **Wheel Diameter (inches):** Diameter of the main launching wheel.
* **Projectile Mass (lbs):** Weight of the ball/object being fired.
* **Projectile Diameter (inches):** Diameter of the ball/object.

### D. Control Logic
* **Wheel Target Speed (RPM):** The speed you *want* the wheel to spin at.
    * *Note:* The calculator clamps this. If your gearing cannot physically reach this speed, the calculator uses the `MaxRotationalSpeed` instead.
* **Wheel Speed Variation (%):** The acceptable error margin for the "Recovery" phase.
    * *Usage:* If you target 5000 RPM with 1% variation, the system is considered "Recovered" when it spins back up to 4950 RPM (99% of target).

### E. Advanced: Flywheel & Custom Inertia
These allow you to simulate adding extra weight (like a steel disk) to keep the wheel spinning steady.
* **Flywheel Mass (lbs):** Mass of the additional weight.
* **Flywheel Mass Diameter (in):** Diameter of the additional weight.
* **Flywheel Ratio:** Gear ratio between the main shooter wheel and this extra weight. (e.g., if the weight spins twice as fast as the shooter wheel, Ratio = 2).
* **Custom MOI (lb-in²):** Manual override to add specific rotational inertia calculated in CAD software.
* **Custom MOI Ratio:** Gear ratio for the custom MOI component.

### F. Gearing Stages
* **Output Gear:** The "Driven" gear.
* **Input Gear:** The "Driving" gear (motor side).
* *Logic:* You can stack multiple stages. The code multiplies them to get the total reduction.

---

# 2. Output Results Reference

These are the values displayed in the results column and the CSV export.

### A. Main Results
* **Overall Gear Ratio:** The total mechanical reduction. $>1$ means Torque increases/Speed decreases. $<1$ means Speed increases (Overdrive).
* **Projectile Speed:** The estimated linear velocity of the ball as it leaves the shooter.
* **Max Shot Rate:** Theoretical maximum shots per second based on how fast the wheel recovers speed.
* **Peak Current per Motor:** The highest electrical current draw expected (usually occurs during the instant of the shot or immediately upon recovery start).

### B. Speed Results
* **Rotational Speed:** The actual RPM used for calculation (Target RPM, unless Max RPM is lower).
* **Max Rotational Speed:** The physical limit of the motor/gearbox combo (Free Speed / Gear Ratio).
* **Speed Overhead:** Safety margin. $100\% \times (1 - \frac{\text{Target}}{\text{Max}})$. If this is 0%, the motor is maxed out and cannot govern speed effectively.
* **Surface Speed:** Tangential velocity of the wheel's edge.
* **Speed Transfer:** The percentage of Surface Speed imparted to the ball (usually 40-80% depending on grip and mass ratios).
* **Speed After Shot:** The RPM of the wheel immediately after the ball leaves (due to energy transfer).

### C. Time Results
* **Spin Up Time:** Seconds required to go from 0 RPM to Target RPM.
* **Recovery Time:** Milliseconds required to go from `Speed After Shot` back to `Target Speed * (1 - Variation)`.

### D. Energy Results
* **System Energy:** Kinetic energy stored in the rotating masses (Flywheels + Gears).
* **Projectile Energy:** Kinetic energy (Linear + Rotational) of the fired ball.
* **Energy Lost Per Shot:** The percentage of the System Energy drained to fire one ball. Lower is better for consistency.

### E. MOI (Moment of Inertia) Results
* **Wheel / Flywheel / Custom MOI:** The inertia contributions of each component.
* **Total MOI:** The sum of all inertia components. Higher MOI = Slower spin up, but less speed drop per shot.

---

# 3. Mathematical Documentation (The Physics Engine)

Here is the exact step-by-step logic used inside the `calculateShootingPhysics` function.

### Step 1: Gear Ratio
The total ratio ($G$) is the product of all stages.
$$G = \frac{\prod \text{Output Gears}}{\prod \text{Input Gears}}$$

### Step 2: Speed Limits & Surface Speed
1.  **Max Speed:** $\omega_{max} = \frac{\text{Motor Free Speed}}{G}$
2.  **Operating Speed:** $\omega_{op} = \min(\text{Target Input}, \omega_{max})$
3.  **Surface Speed ($V_s$):** Converted from RPM to ft/s.
    $$V_s = \frac{\omega_{op} \times \pi \times d_{wheel}}{12 \times 60} = \frac{\omega_{op} \times \pi \times d_{wheel}}{720}$$

### Step 3: Moment of Inertia (MOI) Calculation
The code treats all masses as solid disks. The formula for a solid disk is $I = \frac{1}{2}mr^2$.
*Note:* Inertia reflects through gear ratios by the square of the ratio.

1.  **Wheel MOI:** $J_{wheel} = 0.5 \times m_{wheel} \times (\frac{d_{wheel}}{2})^2$
2.  **Flywheel MOI:** $J_{fw} = 0.5 \times m_{fw} \times (\frac{d_{fw}}{2})^2 \times (\text{Ratio}_{fw})^2$
3.  **Custom MOI:** $J_{custom\_eff} = J_{custom} \times (\text{Ratio}_{custom})^2$
4.  **Style Multiplier:** If "Dual Wheel" is selected, the multiplier is 2. If "Hood", it is 1.
5.  **Total MOI ($J_{total}$):**
    $$J_{total} = \text{Multiplier} \times (J_{wheel} + J_{fw} + J_{custom\_eff})$$

### Step 4: Speed Transfer (The Ball Physics)
This calculates the `SpeedTransfer` coefficient ($\epsilon$). This uses a physics model that relates the inertia of the wheel to the mass of the ball.

$$Term_1 = 2$$
$$Term_2 = \frac{m_{proj} \times (r_{wheel})^2}{J_{total}}$$
$$Term_3 = \frac{0.4 \times m_{proj} \times (r_{proj})^2}{J_{total}} \times (\frac{d_{wheel}}{d_{proj}})^2$$

$$V_{projectile} = V_s \times \text{Multiplier} \times \frac{1}{Term_1 + Term_2 + Term_3}$$

* *Note:* `Term 3` accounts for the rotational energy imparted to the ball (assuming the ball is a solid sphere, coefficient 0.4).

### Step 5: Energy Calculations
The code uses a conversion factor $k_E = 0.00029264$ to convert $lb \cdot in^2$ and $RPM$ into Joules.

1.  **Flywheel Energy:** $E_{fw} = 0.5 \times J_{total} \times (\omega_{op} \times \frac{\pi}{30})^2 \times k_E$
2.  **Projectile Energy:**
    $$E_{proj} = (0.5 \times m_{proj} \times V_{proj}^2 + E_{rotational\_ball}) \times 0.04214$$
    *(0.04214 converts lbs/ft/s to Joules)*
3.  **Speed Drop:** The energy required to fire the ball is removed from the flywheel.
    $$E_{remaining} = E_{fw} - (\frac{E_{proj}}{\text{ShotEfficiency}})$$
    $$\omega_{after} = \sqrt{\frac{E_{remaining} \times 2}{J_{total} \times k_E}} \times \frac{30}{\pi}$$

### Step 6: Motor Torque & Integration (Time)
This calculates how long it takes to change speed using a DC motor model. The torque of a DC motor is linear with speed: $\tau = \tau_{stall} \times (1 - \frac{\omega}{\omega_{free}})$.

1.  **System Torque:**
    $$\tau_{sys} = \tau_{motor\_stall} \times \text{NumMotors} \times G \times \text{Efficiency}$$
2.  **Time Formula (Logarithmic Integration):**
    This is the integral of Newton's 2nd Law for rotation ($T = I\alpha$) applied to a linear torque curve.
    $$Time = \frac{-J_{total\_SI} \times \omega_{max\_rads}}{\tau_{sys}} \times \ln\left( \frac{\omega_{max} - \omega_{target}}{\omega_{max} - \omega_{start}} \right)$$

    * **Spin Up:** $\omega_{start} = 0$, $\omega_{target} = \text{Target RPM}$.
    * **Recovery:** $\omega_{start} = \omega_{after}$, $\omega_{target} = \text{Target RPM} \times (1 - \text{Variation})$.

### Step 7: Electrical Current
Current is calculated based on the load at the moment of recovery (when speed is lowest).

$$I_{motor} = (I_{stall} - I_{free}) \times (1 - \frac{\omega_{after}}{\omega_{max}}) + I_{free}$$
