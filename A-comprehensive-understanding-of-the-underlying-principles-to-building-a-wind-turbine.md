
## Core topics:

1. Basic Physics and Energy Concepts
   - Wind energy principles
   - Energy conversion
   - Basic fluid dynamics
   - Power calculations

2. Mechanical Components
   - Rotor blade design
   - Hub and shaft systems
   - Generator basics
   - Structural considerations

3. Electrical Components
   - Generator types
   - Power conversion
   - Storage systems
   - Basic circuitry

### Energy Concepts

1. Energy and power:
   - Energy is the ability to do work (like moving something or generating electricity)
   - Power is the rate at which energy is transferred (how quickly we can use that energy)
   - The basic unit for energy is Joules (J)
   - Power is measured in Watts (W), which is Joules per second (J/s)

2. Kinetic Energy (Energy of Motion):
   - This is the energy that moving air (wind) has
   - The formula is: KE = ½ × mass × velocity²
   - Notice how velocity is squared - this means wind speed is VERY important
   - If wind speed doubles, the energy increases by FOUR times!

```python
# Example calculation of wind's kinetic energy
mass_of_air = 1  # kg
wind_speed = 5   # meters per second

kinetic_energy = 0.5 * mass_of_air * (wind_speed ** 2)
print(f"Kinetic Energy: {kinetic_energy} Joules")

# Now with double the wind speed
wind_speed_doubled = 10  # meters per second
kinetic_energy_doubled = 0.5 * mass_of_air * (wind_speed_doubled ** 2)
print(f"Kinetic Energy with doubled speed: {kinetic_energy_doubled} Joules")
```

### Wind Energy Principles

Now, for wind turbines specifically, we need to understand:
- Wind turbines capture this moving energy and convert it to rotational energy
- Not all of this energy can be captured (there's a theoretical limit called the Betz Limit - about 59.3%)
- The power available in wind can be calculated using this formula:
  P = ½ × air density × swept area × wind speed³

Let's break down these important concepts that directly affect how much power we can get from wind.

1. Air density:
- Air density (ρ) is how much air mass exists in a given volume
- Standard air density at sea level is about 1.225 kg/m³
- But air density changes based on:
  1. Altitude (density decreases as you go higher)
  2. Temperature (warmer air is less dense)
  3. Humidity (more humid air is actually less dense than dry air)

Let me show you how altitude affects air density:
```python
# Approximate air density at different altitudes
sea_level_density = 1.225    # kg/m³
denver_density = 1.0         # kg/m³ (Denver, ~5,280 ft)
everest_density = 0.7        # kg/m³ (Mt. Everest height)

# This means a wind turbine in Denver would produce about 18% less power 
# than the same turbine at sea level, just due to air density!
```

2. Swept Area:
- This is the total area that your turbine blades cover when spinning
- For a typical horizontal axis wind turbine, it's a circle
- The formula is: A = π × r², where r is the blade length
- This is HUGELY important because doubling your blade length QUADRUPLES your power output!

Let me show you why blade length matters so much:

```python
import math

def calculate_swept_area(blade_length):
    return math.pi * (blade_length ** 2)

# Compare different blade lengths
small_blade = 0.5  # meters
medium_blade = 1.0 # meters
large_blade = 2.0  # meters

print(f"Small blade swept area: {calculate_swept_area(small_blade):.2f} m²")
print(f"Medium blade swept area: {calculate_swept_area(medium_blade):.2f} m²")
print(f"Large blade swept area: {calculate_swept_area(large_blade):.2f} m²")
```

Let's put this together with a real example:
- Imagine you're designing a small wind turbine
- Your blades are 1 meter long
- You're at sea level
- The wind speed is 5 m/s

The power available would be:
P = ½ × air density × swept area × wind speed³
P = 0.5 × 1.225 × (π × 1²) × 5³


### Power Calculations

<iframe src="https://codesandbox.io/embed/tm4te?view=preview&module=%2Fsrc%2FApp.js"
     style="width:100%; height: 500px; border:0; border-radius: 4px; overflow:hidden;"
     title="eager-meadow-tm4te"
     allow="accelerometer; ambient-light-sensor; camera; encrypted-media; geolocation; gyroscope; hid; microphone; midi; payment; usb; vr; xr-spatial-tracking"
     sandbox="allow-forms allow-modals allow-popups allow-presentation allow-same-origin allow-scripts"
   ></iframe>

<a href="https://codesandbox.io/p/sandbox/eager-meadow-tm4te">
  <img alt="Edit eager-meadow-tm4te" src="https://codesandbox.io/static/img/play-codesandbox.svg">
</a>

Let me break down the power calculations and blade design concepts:

1. POWER CALCULATIONS:
The power available in wind is calculated using:
P = ½ × ρ × A × v³

Where:
- ρ (rho) = air density (kg/m³)
- A = swept area (m²)
- v = wind speed (m/s)

Let's look at a real example:
```python
# Basic wind power calculation
air_density = 1.225  # kg/m³ (at sea level)
blade_length = 1     # meters
wind_speed = 5       # m/s

# Calculate swept area
swept_area = 3.14159 * (blade_length ** 2)  # π * r²

# Calculate theoretical power
theoretical_power = 0.5 * air_density * swept_area * (wind_speed ** 3)
print(f"Theoretical Power: {theoretical_power:.2f} Watts")

# Calculate practical power (with Betz limit)
practical_power = theoretical_power * 0.593
print(f"Maximum Practical Power: {practical_power:.2f} Watts")
```

2. KEY FACTORS AFFECTING POWER:
- Wind Speed (v³): Doubling wind speed increases power by 8 times!
- Blade Length (r²): Doubling blade length increases power by 4 times
- Air Density: Decreases with altitude and temperature

3. BLADE DESIGN PRINCIPLES:
The key aspects of blade design are:

a) Airfoil Shape:
- Similar to airplane wings
- Creates lift force that turns the turbine
- Common profiles: NACA 4412, NACA 4415

b) Blade Twist:
- Blades are twisted from root to tip
- Optimizes angle of attack along blade length
- Typically 10-20 degrees of total twist

c) Blade Number:
- Most small turbines use 3 blades
- Compromise between efficiency and cost
- More blades = smoother operation but more cost

4. PRACTICAL DESIGN CONSIDERATIONS:
- Tip Speed Ratio (TSR) = blade tip speed / wind speed
  - Optimal TSR for small turbines: 4-7
  - Higher TSR = more efficiency but more noise
- Material selection:
  - Small turbines often use:
    - Wood (cheap, easy to work with)
    - Fiberglass (durable, moderate cost)
    - 3D printed materials (for prototypes)

5. POWER OPTIMIZATION:
To maximize power output:
1. Choose optimal blade length for your needs
2. Design for local average wind speeds
3. Consider altitude effects on air density
4. Use efficient airfoil profiles
5. Implement proper blade twist


I'll break down all three aspects in detail. Let's start with visualizing blade profiles and understanding the calculations.

<iframe src="https://codesandbox.io/embed/z4hmgj?view=editor+%2B+preview&module=%2Fsrc%2FApp.js"
     style="width:100%; height: 500px; border:0; border-radius: 4px; overflow:hidden;"
     title="stupefied-shaw"
     allow="accelerometer; ambient-light-sensor; camera; encrypted-media; geolocation; gyroscope; hid; microphone; midi; payment; usb; vr; xr-spatial-tracking"
     sandbox="allow-forms allow-modals allow-popups allow-presentation allow-same-origin allow-scripts"
   ></iframe>


<a href="https://codesandbox.io/p/sandbox/z4hmgj">
  <img alt="Edit stupefied-shaw" src="https://codesandbox.io/static/img/play-codesandbox.svg">
</a>

1. DETAILED BLADE DESIGN:

a) Airfoil Profiles for Small Turbines:
- NACA 4412 (shown in diagram):
  * 4% maximum camber at 40% chord
  * 12% maximum thickness
  * Good for wind speeds 4-8 m/s
  
- NACA 4415:
  * Similar to 4412 but thicker (15%)
  * More robust, good for larger blades
  * Better for turbulent conditions

b) Optimal Chord Length Calculation:
```python
def calculate_chord_length(r, R, TSR):
    """
    r = radius at point of calculation
    R = total blade length
    TSR = tip speed ratio (typically 4-7)
    """
    B = 3  # number of blades
    CL = 1.0  # lift coefficient
    
    chord = (16 * math.pi * r) / (B * CL * TSR)
    return chord
```

2. BLADE TWIST CALCULATION:

The optimal twist angle varies along the blade length. Here's how to calculate it:

```python
import math

def calculate_twist_angle(r, R, TSR):
    """
    Calculate twist angle at any point along blade
    r = radius at point of calculation
    R = total blade length
    TSR = tip speed ratio
    """
    # Local speed ratio
    local_TSR = (r * TSR) / R
    
    # Optimal angle of attack (typically 5-8 degrees)
    alpha = 6  # degrees
    
    # Calculate twist angle
    phi = math.degrees(math.atan(2/3 / local_TSR))
    twist_angle = phi - alpha
    
    return twist_angle
```

Typical distribution:
- Root (25% radius): 15-20°
- Mid (50% radius): 8-12°
- Tip (90% radius): 3-5°

3. MATERIAL SELECTION GUIDE:

Let me create a detailed comparison table for materials:

| Material | Advantages | Disadvantages | Best For | Cost/m² |
|----------|------------|---------------|----------|---------|
| Wood (Pine/Cedar) | - Easy to work with<br>- Low cost<br>- Good fatigue resistance | - Requires sealing<br>- Limited shapes<br>- Weather sensitive | Blades < 1.5m | $20-30 |
| Fiberglass | - Excellent strength<br>- Complex shapes possible<br>- Weather resistant | - Requires molds<br>- More skill needed<br>- Toxic during layup | Blades 1-3m | $50-100 |
| 3D Printed PLA/PETG | - Rapid prototyping<br>- Complex shapes<br>- Easy iteration | - Limited strength<br>- UV sensitive<br>- Size limitations | Prototypes < 1m | $30-40 |
| Carbon Fiber | - Highest strength<br>- Very lightweight<br>- Excellent fatigue resistance | - Very expensive<br>- Difficult to work with<br>- Requires expertise | High-performance > 2m | $150-300 |

Material Selection Process:
1. Determine blade length needed from power calculations
2. Consider local wind conditions:
   - High turbulence → more durable material
   - Steady winds → lighter material okay
3. Assess manufacturing capabilities:
   - Basic tools → stick with wood
   - Access to molds → consider fiberglass
   - 3D printer → good for prototyping
4. Calculate expected loads:
   - Centrifugal force = m × ω² × r
   - Bending moments from wind load
5. Apply safety factor (typically 1.5-2.0)

For a typical small wind turbine project (1-2m blade length), I recommend:
1. Start with 3D printed prototypes to test design
2. Move to wood for first functional version
3. Upgrade to fiberglass if more performance needed

I'll break this down into three comprehensive parts. Let's start with the force calculations since this will inform our design and printing parameters.

1. BLADE FORCE CALCULATIONS:

<iframe src="https://codesandbox.io/embed/5rgjkq?view=editor+%2B+preview&module=%2Fsrc%2FBladeForceCalculator.jsx"
     style="width:100%; height: 500px; border:0; border-radius: 4px; overflow:hidden;"
     title="cool-bardeen-5rgjkq"
     allow="accelerometer; ambient-light-sensor; camera; encrypted-media; geolocation; gyroscope; hid; microphone; midi; payment; usb; vr; xr-spatial-tracking"
     sandbox="allow-forms allow-modals allow-popups allow-presentation allow-same-origin allow-scripts"
   ></iframe>


<a href="https://codesandbox.io/p/sandbox/5rgjkq">
  <img alt="Edit cool-bardeen-5rgjkq" src="https://codesandbox.io/static/img/play-codesandbox.svg">
</a>


2. 3D PRINTING CONSTRUCTION STEPS:

Printing Parameters:
```python
# Recommended 3D printing parameters
settings = {
    "material": "PETG",  # More durable than PLA
    "nozzle_temp": "235-245°C",
    "bed_temp": "75-85°C",
    "layer_height": "0.2mm",
    "wall_thickness": "2.4mm",  # At least 6 perimeters
    "infill": "30-40%",
    "infill_pattern": "gyroid",  # Good for torsional loads
    "print_speed": "40-50mm/s",
    "fan_speed": "50%"
}
```

Construction Steps:

1. Blade Segmentation:
   - Split blade into sections if longer than printer bed
   - Design interlocking joints between sections
   - Add alignment pins for assembly

2. Print Orientation:
   - Print blade lying flat
   - Leading edge facing up
   - Support material only where necessary

3. Post-Processing:
   - Sand surfaces smooth (120, 240, 400 grit)
   - Apply UV-resistant clear coat
   - Balance blades to within 1g of each other

3. OPTIMIZED BLADE DESIGN FOR 5-10 M/S WIND RANGE:

```python
import math
import numpy as np

def design_optimal_blade(wind_speed_range=(5, 10), blade_length=1.0):
    """
    Design an optimal blade for given wind speed range
    Returns dimensions for 3D printing
    """
    # Design parameters
    avg_wind_speed = sum(wind_speed_range) / 2
    TSR = 6  # Tip Speed Ratio
    B = 3    # Number of blades
    
    # Calculate optimal RPM
    optimal_rpm = (TSR * avg_wind_speed * 60) / (2 * math.pi * blade_length)
    
    # Generate blade sections
    sections = 10
    r_positions = np.linspace(0.2 * blade_length, blade_length, sections)
    
    blade_design = []
    for r in r_positions:
        # Local speed ratio
        local_TSR = (r * TSR) / blade_length
        
        # Calculate chord length
        chord = (16 * math.pi * r) / (B * 1.0 * TSR)  # 1.0 is lift coefficient
        
        # Calculate twist angle
        phi = math.degrees(math.atan(2/3 / local_TSR))
        twist = phi - 6  # 6° angle of attack
        
        # Calculate thickness
        thickness = max(0.02, 0.15 * chord)  # Minimum 2mm for printability
        
        blade_design.append({
            'radius': r,
            'chord': chord,
            'twist': twist,
            'thickness': thickness
        })
    
    return {
        'design_wind_speed': avg_wind_speed,
        'optimal_rpm': optimal_rpm,
        'blade_length': blade_length,
        'sections': blade_design
    }

# Generate design for example conditions
design = design_optimal_blade()
print("\nBlade Design Specifications:")
print(f"Design Wind Speed: {design['design_wind_speed']} m/s")
print(f"Optimal RPM: {design['optimal_rpm']:.0f}")
print(f"Blade Length: {design['blade_length']} m")
print("\nBlade Sections:")
for i, section in enumerate(design['sections']):
    print(f"\nSection {i+1}:")
    print(f"Radius: {section['radius']:.3f} m")
    print(f"Chord: {section['chord']:.3f} m")
    print(f"Twist: {section['twist']:.1f}°")
    print(f"Thickness: {section['thickness']:.3f} m")

```

Key Design Features:
1. Root Section (20% radius):
   - Thicker airfoil (18% thickness)
   - Reinforced mounting points
   - Gradual transition to main blade section

2. Main Blade Section:
   - NACA 4412 profile
   - Variable twist (calculated in code)
   - Internal support structures
   - Lightweight but strong

3. Tip Section:
   - Tapered thickness
   - Upwind curve to reduce noise
   - Optional winglet for efficiency

Print Assembly Tips:
1. Add 2mm alignment pins between sections
2. Design 30° scarf joints for strength
3. Use metric M5 bolts for assembly
4. Apply thread inserts in mounting holes


Let me break down these fundamental concepts. Some of these were touched on earlier, but I'll provide a comprehensive overview to ensure we have all bases covered.

1. WIND ENERGY PRINCIPLES:

Basic Concept: Wind energy comes from the sun!
- Sun heats Earth's surface unevenly
- Hot air rises, cool air moves in to replace it
- This creates wind (air movement)

Wind Energy Chain:
```
Sun's Heat → Air Movement → Kinetic Energy → Mechanical Energy → Electrical Energy
```

2. ENERGY CONVERSION:

A. Types of Energy in Wind Power:
- Kinetic Energy (moving air) → KE = ½ × mass × velocity²
- Mechanical Energy (rotating blades)
- Electrical Energy (generator output)

B. Conservation of Energy:
```python
# Energy is conserved but with losses at each step
initial_wind_energy = 1000  # Joules
mechanical_energy = initial_wind_energy * 0.593  # Betz limit
electrical_energy = mechanical_energy * 0.85    # Generator efficiency

print(f"From {initial_wind_energy}J of wind energy:")
print(f"Maximum mechanical energy: {mechanical_energy}J")
print(f"Final electrical energy: {electrical_energy}J")
```

3. BASIC FLUID DYNAMICS:

A. Key Concepts:
- Air Pressure: Force per unit area
- Air Density: Mass per unit volume
- Flow Rate: Volume of air moving per time
- Bernoulli's Principle: As speed increases, pressure decreases

B. Important Equations:
```python
def calculate_flow_rate(velocity, area):
    """Calculate volume flow rate"""
    return velocity * area  # m³/s

def calculate_mass_flow_rate(flow_rate, air_density):
    """Calculate mass flow rate"""
    return flow_rate * air_density  # kg/s
```

C. Reynolds Number (measures flow turbulence):
```python
def reynolds_number(velocity, characteristic_length):
    air_density = 1.225  # kg/m³
    air_viscosity = 1.81e-5  # kg/(m·s)
    
    Re = (air_density * velocity * characteristic_length) / air_viscosity
    return Re
```

4. POWER CALCULATIONS:

A. Available Wind Power:
```python
def available_wind_power(air_density, swept_area, wind_speed):
    """
    Calculate available power in wind
    P = ½ × ρ × A × v³
    """
    return 0.5 * air_density * swept_area * (wind_speed ** 3)
```

B. Practical Power Extraction:

The Betz Limit explains why we can only extract about 59.3% of wind's power:
```python
def extractable_power(available_power):
    betz_limit = 0.593
    return available_power * betz_limit
```

C. Real-World Efficiency Chain:
```python
def total_system_efficiency(wind_speed):
    # Start with available power
    available_power = available_wind_power(1.225, 10, wind_speed)
    
    # Apply losses
    betz_limit = 0.593
    blade_efficiency = 0.85
    mechanical_efficiency = 0.95
    generator_efficiency = 0.90
    
    # Calculate final power
    final_power = available_power * betz_limit * blade_efficiency * \
                  mechanical_efficiency * generator_efficiency
    
    return final_power
```

D. Power Curve Analysis:
- Cut-in speed: Minimum wind speed to generate power (typically 3-5 m/s)
- Rated speed: Wind speed for maximum power output
- Cut-out speed: Maximum safe operating wind speed

Example Power Curve:
```python
def power_curve(wind_speeds):
    powers = []
    for speed in wind_speeds:
        if speed < 3:  # Cut-in speed
            power = 0
        elif speed < 12:  # Rated speed
            power = total_system_efficiency(speed)
        elif speed < 25:  # Cut-out speed
            power = total_system_efficiency(12)  # Constant rated power
        else:
            power = 0  # Turbine stops
        powers.append(power)
    return powers
```

Key Relationships to Remember:
1. Power increases with the CUBE of wind speed
2. Power increases with the SQUARE of blade length
3. Power decreases linearly with air density
4. Total efficiency is typically 30-45% of available wind power



```tsx
import React, { useState } from 'react';
import { Card, CardHeader, CardTitle, CardContent } from '@/components/ui/card';
import { LineChart, Line, XAxis, YAxis, CartesianGrid, Tooltip, Legend } from 'recharts';

const TurbinePowerCurve = () => {
  const [bladeLength, setBladeLength] = useState(1.5);
  const [cutInSpeed, setCutInSpeed] = useState(3);
  const [ratedSpeed, setRatedSpeed] = useState(12);
  const [cutOutSpeed, setCutOutSpeed] = useState(25);
  const [turbineType, setTurbineType] = useState('HAWT');

  // Constants
  const airDensity = 1.225; // kg/m³
  const betzLimit = 0.593;
  
  const getEfficiency = (type) => {
    const efficiencies = {
      'HAWT': 0.45, // Horizontal Axis
      'VAWT': 0.35, // Vertical Axis
      'Savonius': 0.30, // Drag-based
    };
    return efficiencies[type];
  };

  const calculatePower = (speed, type) => {
    const sweptArea = type === 'HAWT' ? 
      Math.PI * Math.pow(bladeLength, 2) : // HAWT
      2 * bladeLength * (bladeLength * 1.5); // VAWT/Savonius
      
    if (speed < cutInSpeed) return 0;
    if (speed > cutOutSpeed) return 0;
    
    const theoreticalPower = 0.5 * airDensity * sweptArea * Math.pow(speed, 3);
    const actualPower = theoreticalPower * betzLimit * getEfficiency(type);
    
    if (speed > ratedSpeed) {
      return calculatePower(ratedSpeed, type); // Return rated power
    }
    
    return actualPower;
  };

  const generateData = () => {
    const data = [];
    for (let speed = 0; speed <= 30; speed += 0.5) {
      data.push({
        speed,
        HAWT: calculatePower(speed, 'HAWT'),
        VAWT: calculatePower(speed, 'VAWT'),
        Savonius: calculatePower(speed, 'Savonius')
      });
    }
    return data;
  };

  return (
    <Card className="w-full max-w-4xl">
      <CardHeader>
        <CardTitle>Wind Turbine Power Curve Comparison</CardTitle>
      </CardHeader>
      <CardContent>
        <div className="space-y-6">
          <div className="space-y-2">
            <label className="block text-sm font-medium">Blade Length (m)</label>
            <input
              type="range"
              min="0.5"
              max="3"
              step="0.1"
              value={bladeLength}
              onChange={(e) => setBladeLength(parseFloat(e.target.value))}
              className="w-full"
            />
            <div className="text-sm">{bladeLength} m</div>
          </div>

          <div className="space-y-2">
            <label className="block text-sm font-medium">Cut-in Speed (m/s)</label>
            <input
              type="range"
              min="2"
              max="5"
              step="0.5"
              value={cutInSpeed}
              onChange={(e) => setCutInSpeed(parseFloat(e.target.value))}
              className="w-full"
            />
            <div className="text-sm">{cutInSpeed} m/s</div>
          </div>

          <div className="space-y-2">
            <label className="block text-sm font-medium">Rated Speed (m/s)</label>
            <input
              type="range"
              min="8"
              max="15"
              step="0.5"
              value={ratedSpeed}
              onChange={(e) => setRatedSpeed(parseFloat(e.target.value))}
              className="w-full"
            />
            <div className="text-sm">{ratedSpeed} m/s</div>
          </div>

          <LineChart
            width={700}
            height={400}
            data={generateData()}
            margin={{ top: 5, right: 30, left: 20, bottom: 5 }}
          >
            <CartesianGrid strokeDasharray="3 3" />
            <XAxis dataKey="speed" label={{ value: 'Wind Speed (m/s)', position: 'bottom' }} />
            <YAxis label={{ value: 'Power Output (W)', angle: -90, position: 'insideLeft' }} />
            <Tooltip />
            <Legend />
            <Line type="monotone" dataKey="HAWT" stroke="#2563eb" name="Horizontal Axis" />
            <Line type="monotone" dataKey="VAWT" stroke="#16a34a" name="Vertical Axis" />
            <Line type="monotone" dataKey="Savonius" stroke="#dc2626" name="Savonius" />
          </LineChart>
        </div>
      </CardContent>
    </Card>
  );
};

export default TurbinePowerCurve;

```

1. HORIZONTAL AXIS WIND TURBINES (HAWT):
- Highest efficiency (~45% of Betz limit)
- Key characteristics:
  * Must face into wind (needs yaw system)
  * Longer blades = more power (r² relationship)
  * Typical cut-in speed: 3-4 m/s
  * Best for steady, unidirectional winds

Application of Principles:
```python
def hawt_design_parameters(wind_speed, desired_power):
    # Calculate required blade length
    efficiency = 0.45
    betz = 0.593
    air_density = 1.225
    
    # Solve for radius (r) using P = ½ρπr²v³ × betz × efficiency
    radius = math.sqrt(
        (2 * desired_power) / 
        (air_density * math.pi * wind_speed**3 * betz * efficiency)
    )
    
    return radius
```

2. VERTICAL AXIS WIND TURBINES (VAWT):
- Medium efficiency (~35% of Betz limit)
- Key characteristics:
  * Works with wind from any direction
  * Lower noise output
  * Good for turbulent winds
  * More suitable for urban environments

Application of Principles:
```python
def vawt_design_parameters(height, diameter):
    # Calculate swept area
    swept_area = height * diameter
    
    # Calculate optimal TSR (Tip Speed Ratio)
    optimal_tsr = 2.5  # Lower than HAWT
    
    # Calculate optimal rotation speed
    def get_optimal_rpm(wind_speed):
        return (optimal_tsr * wind_speed * 60) / (math.pi * diameter)
    
    return swept_area, get_optimal_rpm
```

3. SAVONIUS ROTORS:
- Lower efficiency (~30% of Betz limit)
- Key characteristics:
  * Simple drag-based design
  * Very low cut-in speed
  * High torque at low speeds
  * Good for water pumping

Application of Principles:
```python
def savonius_performance(diameter, height, wind_speed):
    # Calculate drag coefficient
    drag_coeff = 1.2
    
    # Calculate swept area
    swept_area = diameter * height
    
    # Calculate torque
    def get_torque(speed):
        return (drag_coeff * air_density * swept_area * 
                speed**2 * diameter) / 4
    
    return get_torque
```

Design Selection Guidelines:

1. For High Wind Speeds (>7 m/s average):
   - Use HAWT
   - Optimize blade length for rated power
   - Include robust brake system
   - Design for high TSR (6-8)

2. For Urban/Rooftop Installation:
   - Consider VAWT
   - Focus on low noise design
   - Plan for turbulent wind conditions
   - Use lower TSR (2-4)

3. For Remote/Simple Applications:
   - Consider Savonius
   - Design for reliability over efficiency
   - Optimize for low maintenance
   - Focus on starting torque

