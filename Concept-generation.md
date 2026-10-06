# 4.1 Establishing Functions
| TEAM5 | **Functions from User Perspective** | **Functions from Designer Perspective** |
| :---: | :---: | :---: |
| 1 | Start the washing process | Provide a start button and control system |
| 2 | Know how much food is loaded | Add a sensor to measure the food load |
| 3 | Wash the food properly | Design water jets/nozzles and water circulation |
| 4 | Know the machine status | Provide LED indicators/display |
| 5 | Avoid damaging the food | Control water pressure and washing intensity |
| 6 | Set the washing time | Provide an adjustable timer |
| 7 | Reduce water wastage | Use controlled water flow and an optimized washing cycle |
| 8 | Use the machine easily | Use simple buttons and automatic operation |
| 9 | Load the food easily | Provide a wide basket for loading food |
| 10 | Know the amount of food loaded | Install a weight-sensing system |
| 11 | Know when washing is complete | Provide a buzzer to indicate washing completion |
| 12 | Stop the machine during an emergency | Provide an emergency-stop button |
| 13 | Use different washing modes | Provide Mode 1 for salt-water washing and Mode 2 for fresh-water rinsing |
| 14 | Stop the machine automatically | Program automatic shutdown after the washing cycle |
| 15 | Observe the washing process easily | Provide a transparent chamber |
| 16 | Place the food safely in the basket | Provide a basket and lid with a safety lock |
| 17 | Wash food automatically | Use an Arduino for automatic washing and control |
| 18 |Move the food smoothly| Provide a motorized food-grade conveyor roller |
| 19 | Empty water easily after washing | Add a drain valve for removing used water |

## 4.2 Function Tree – Food Washing Machine

```mermaid
flowchart TB

    A["FOOD WASHING MACHINE"]

    A --> B["Loading Of Food"]
    A --> C["Control Washing"]
    A --> D["Supply Of Water"]
    A --> E["Washing Of Food"]
    A --> F["Indications"]
    A --> G["Ensure Safety"]

    %% Loading Of Food
    B --> B1["Place the Food in basket"]
    B1 --> B2["Sense the weight of food placed"]
    B2 --> B3["Display the weight on screen"]

    %% Control Washing
    C --> C1["Start when start button is pressed"]
    C1 --> C2["Indicate if overloaded"]
    C2 --> C3["Adjust the washing time"]
    C3 --> C4["Automatic shutdown after washing"]

    %% Supply Of Water
    D --> D1["Supply water through nozzles"]
    D1 --> D2["Circulate water in basket"]
    D2 --> D3["Remove water after washing"]

    %% Washing Of Food
    E --> E1["Mode 1: Wash with salt water"]
    E1 --> E2["Mode 2: Wash with freshwater"]
    E2 --> E3["Use air pressure to wash"]

    %% Indications
    F --> F1["Indicate if overloaded"]
    F1 --> F2["Indicate through buzzer after completing"]
    F2 --> F3["Indicate mode of washing"]

    %% Ensure Safety
    G --> G1["Emergency button to stop washing"]
    G1 --> G2["Check lid is closed before starting"]
```
# 4.3 Morphological Chart

| **Serial No.** | **Subfunctions** | **Concept 1** | **Concept 2** | **Concept 3** | **Concept 4** |
|:---:|:---|:---:|:---:|:---:|:---:|
| 1 | **To hold fruits and vegetables** | <img src="images/rotating-basket.jpg" width="120"><br>Rotating Basket | <img src="images/fixed-basket.jpg" width="120"><br>Fixed Basket | <img src="images/rotating-drum.jpg" width="120"><br>Rotating Drum | <img src="images/mesh-conveyor.jpg" width="120"><br>Mesh Conveyor Belt |
| 2 | **To wash the food items** | <img src="images/rotating-water.jpg" width="120"><br>Rotating Basket + Water | <img src="images/air-bubble.jpg" width="120"><br>Air Bubble Wash | <img src="images/spray-nozzle.jpg" width="120"><br>Spray Nozzles | <img src="images/water-spray.jpg" width="120"><br>Water Sprays |
| 3 | **To store water** | <img src="images/dual-tank.jpg" width="120"><br>Dual Tank | <img src="images/plastic-tank.jpg" width="120"><br>Plastic Tank | <img src="images/steel-tank.jpg" width="120"><br>Stainless Steel Tank | <img src="images/collector-tank.jpg" width="120"><br>Collector Tank |
| 4 | **Mechanism for moving food** | <img src="images/rotary-paddle.jpg" width="120"><br>Rotary Paddle | <img src="images/conveyor-roller.jpg" width="120"><br>Conveyor Roller | <img src="images/water-pump.jpg" width="120"><br>DC Water Pump | <img src="images/circular-blade.jpg" width="120"><br>Circular Saw Blade |
| 5 | **Motor mechanism** | <img src="images/servo-motor.jpg" width="120"><br>Servo Motor | <img src="images/stepper-motor.jpg" width="120"><br>Stepper Motor | <img src="images/gear-motor.jpg" width="120"><br>Gear Motor | <img src="images/dc-motor.jpg" width="120"><br>DC Motor |
| 6 | **Lid Type** | <img src="images/acrylic-lid.jpg" width="120"><br>Transparent Acrylic Lid | <img src="images/removable-lid.jpg" width="120"><br>Removable Lid | <img src="images/hinged-lid.jpg" width="120"><br>Hinged Lid | <img src="images/sliding-lid.jpg" width="120"><br>Sliding Lid |
| 7 | **Indication after completion** | <img src="images/alarm.jpg" width="120"><br>Alarm | <img src="images/lcd.jpg" width="120"><br>LCD Display | <img src="images/led.jpg" width="120"><br>LED | <img src="images/buzzer.jpg" width="120"><br>Buzzer |

## 4.4 Concept Design

| **Serial No.** | **Subfunctions** | **Concept 1** | **Concept 2** | **Concept 3** | **Concept 4** |
|:---:|:---|:---|:---|:---|:---|
| 1 | **To hold fruits and vegetables** | Rotating basket | Fixed basket | Rotating drum | Mesh conveyor belt |
| 2 | **To wash the food items** | Rotating basket + water | Air bubble wash | Spray nozzles | Water sprays |
| 3 | **To store water** | Dual tank | Plastic tank | Stainless steel tank | Collector tank |
| 4 | **Mechanism for moving food** | Rotary paddle switch | Conveyor roller | DC water pump | Circular saw blade |
| 5 | **Motor mechanism** | Servo motor | Stepper motor | Gear motor | DC motor |
| 6 | **Lid Type** | Transparent acrylic lid | Removable lid | Hinged lid | Sliding lid |
| 7 | **Indication after completion** | Alarm | LCD display | LED | Buzzer |

