# 1. Rotating Basket Motor Selection

## Step 1: Load Calculation

Given:

m = 1.5 kg
g = 9.81 m/s²
Basket diameter = 20 cm
Basket radius = 10 cm = 0.1 m

Weight:

F = m × g

F = 1.5 × 9.81

F = 14.715 N

Note: This is the vertical weight of the basket and vegetables. It is not the rotational resistance force.

## Step 2: Rotational Resistance Force Calculation

The rotating basket experiences resistance due to:

Bearing friction

Mechanical friction

Water drag

Friction between rotating and stationary components

Let:

Fr = Total tangential rotational resistance force.

The actual resistance force must be measured experimentally using a force gauge or estimated from the mechanical design.

## Step 3: Required Torque Calculation

Basket radius:

r = 0.1 m

Torque formula:

T = Fr × r

T = Fr × 0.1

T = 0.1 Fr Nm

Including safety factor of 2:

T_required = T × 2

T_required = 0.2 Fr Nm

## Step 4: RPM and Motor Selection

Proposed motor specifications:

Supply voltage = 12 V DC
Selected speed = 60 RPM
Rated torque = 3.6 kg.cm

Torque conversion:

1 kg.cm = 0.0980665 Nm

T_motor = 3.6 × 0.0980665

T_motor = 0.353 Nm

## Step 5: Torque Verification

Safety factor = 2

Maximum allowable load torque:

T_load = T_motor / Safety Factor

T_load = 0.353 / 2

T_load = 0.1765 Nm

Maximum allowable resistance force:

Fr = T_load / r

Fr = 0.1765 / 0.1

Fr = 1.765 N

Therefore, the actual rotational resistance force should not exceed 1.765 N.

## Step 6: Power Calculation

Mechanical power formula:

P = (2 × π × N × T) / 60

Where:

N = Motor speed in RPM
T = Motor torque in Nm

Substituting:

P = (2 × 3.14 × 60 × 0.353) / 60

P = 2.22 W

Final Motor Selection

A 12 V DC geared motor is proposed for rotating the basket.

### Specifications:

Supply voltage = 12 V DC

Speed = 60 RPM

Rated torque = 0.353 Nm

Mechanical power = 2.22 W

Safety factor = 2

Drive mechanism = Direct coupling

Quantity = 1

### Conclusion:

A 12 V DC geared motor operating at 60 RPM with a rated torque of 0.353 Nm and mechanical power of 2.22 W is proposed for rotating the basket carrying a 1.5 kg load. The motor must be verified experimentally to ensure that it can overcome the actual rotational resistance.

# 2. Water Pump Selection

## Step 1: Given Data

Supply voltage = 12 V DC
Water density (ρ) = 1000 kg/m³
Gravitational acceleration (g) = 9.81 m/s²
Assumed vertical height (H) = 2 cm
Number of spray nozzles = 2
Pump quantity = 1

## Step 2: Height Conversion

H = 2 cm / 100

H = 0.02 m

## Step 3: Static Pressure Calculation

Formula:

P = ρ × g × H

Substituting:

P = 1000 × 9.81 × 0.02

P = 196.2 Pa

Required static pressure = 196.2 Pa

## Step 4: Water Flow Rate Calculation

Flow rate formula:

Q = V / t

Where:

Q = Water flow rate
V = Volume of water
t = Time taken

For two spray nozzles:

Q_total = Q1 + Q2

If both nozzles have equal flow rates:

Q_total = 2 × Q1

The required flow rate depends on the spray nozzle specifications and the desired washing performance.

## Step 5: Hydraulic Power Calculation

Formula:

Ph = ρ × g × Q × H

Substituting:

Ph = 1000 × 9.81 × Q × 0.02

Ph = 196.2 × Q W

Where Q is expressed in m³/s.

## Step 6: Pump Input Power Calculation

Formula:

P_input = Ph / η

Where:

Ph = Hydraulic power
η = Pump efficiency

The pump efficiency must be obtained from the manufacturer's datasheet.

## Step 7: Current Calculation

Electrical power formula:

P = V × I

Therefore:

I = P_input / V

I = P_input / 12

The actual current must be verified using the pump datasheet.

Final Water Pump Selection

A 12 V DC mini water pump is proposed for supplying water to the two spray nozzles.

### Specifications:

Supply voltage = 12 V DC

Pump type = Mini DC water pump

Vertical height = 2 cm (provisional)

Number of nozzles = 2

Quantity = 1

Flow rate = To be determined

Maximum head = To be verified

Current rating = To be verified

### Conclusion:

A 12 V DC mini water pump is proposed for the washing system. Final selection depends on the required flow rate, nozzle pressure, pipe losses and pump datasheet specifications.

# 3. Air Pump Selection

## Step 1: Given Data

Supply voltage = 12 V DC (provisional)
Air pump quantity = 1
Air delivery requirement = To be determined
Operating pressure = To be determined
Pump efficiency = To be obtained from manufacturer datasheet

## Step 2: Air Flow Rate Calculation

Formula:

Q_air = V_air / t

Where:

Q_air = Air flow rate
V_air = Volume of air delivered
t = Time taken

The required airflow depends on the purpose of the air pump and the number of air outlets.

## Step 3: Air Power Calculation

Formula:

P_air = Δp × Q_air

Where:

Δp = Required air pressure difference in Pa
Q_air = Air flow rate in m³/s

## Step 4: Air Pump Input Power Calculation

Formula:

P_input = P_air / η

Where:

η = Air pump efficiency

## Step 5: Current Calculation

Electrical power formula:

P = V × I

Therefore:

I = P_input / V

For a 12 V supply:

I = P_input / 12

The actual current must be verified using the manufacturer's datasheet.

Final Air Pump Selection

A suitable 12 V DC air pump is proposed for the washing system, subject to confirmation of its intended function and required airflow.

### Specifications:

Supply voltage = 12 V DC (provisional)

Pump type = Mini DC air pump

Quantity = 1

Air flow rate = To be determined

Operating pressure = To be determined

Current rating = To be verified

### Conclusion:

A suitable DC air pump will be selected based on the required airflow, operating pressure, power consumption and manufacturer datasheet specifications.