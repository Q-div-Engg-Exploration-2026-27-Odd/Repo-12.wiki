# 5. CONCEPT EVALUATION AND PRODUCT ARCHITECTURE

## PUGH CHART

The Pugh Chart is used to compare different food washing machine concepts based on important design criteria such as washing efficiency, cost, safety, automation, water usage and ease of operation.

| Criteria | Concept 1 | Concept 2 | Concept 3 | Selected Design |
|---|---:|---:|---:|---:|
| Washing Efficiency | + | + | + | + |
| Automation | 0 | + | + | + |
| Water Efficiency | 0 | + | + | + |
| Cost | + | 0 | - | + |
| Safety | 0 | + | + | + |
| Ease of Operation | + | + | + | + |
| Overall Performance |  |  |  | **Selected** |

---

# 5.1 JUSTIFICATIONS FOR SCORE GIVEN

The scores in the Pugh Chart are based on the following design considerations:

### Washing Efficiency
The selected design uses a combination of:
- Air Pump
- Spray nozzles
- Water circulation
- horizontal linkage mechanism of pipes

This provides mechanical and water-based cleaning of fruits and vegetables.

### Automation
The system uses an **ESP32 controller** to coordinate the motor, pumps, sensors, display, timer and buzzer.

### Water Efficiency
Water can be circulated through the system using a water pump and nozzles and collected through the drain system.

### Cost
The design uses commonly available components such as:
- ESP32
- DC motor
- Water pump
- Sensors
- Buzzer
- Display
- Control buttons

### Safety
The design includes:
- Transparent lid
- Emergency stop
- Overload sensing
- Water-level monitoring
- Controlled operation using ESP32

### Ease of Operation
The user can operate the machine through the control panel using buttons and a display.

---

# 5.2 SELECTED DESIGN

## Final Selected Design –Semi Automated Food Washing Machine

The final selected design is a semi-automated food washing machine designed for washing fruits and vegetables efficiently and hygienically.

![Final Selected Design](
<img width="899" height="1599" alt="WhatsApp Image 2026-10-07 at 12 00 42 AM" src="https://github.com/user-attachments/assets/05534779-8ee1-44a9-bb1a-072eb2f801bf" />.jpg)

### Main Components

| Component | Function |
|---|---|
| Transparent Lid | Covers the washing chamber and allows observation |
| Basket | Holds fruits and vegetables during washing |
| DC Motor | Rotates the brushes |
| Spray Nozzles | Spray water onto fruits and vegetables |
| Weight Sensor | detects overload |
| Water Level Sensor | Monitors the water level |
| Air Pump | creates air bubbles to help wash the food items | 
| Water Pump | Circulates water to the spray nozzles |
| Drain Pump | Removes used water |
| ESP32 | Main controller of the system |
| Display | Displays washing time and system status |
| Buttons | To control user input |
| Buzzer | Provides alerts |
| Emergency Stop | Stops the machine during an emergency |


### Working Principle

1. Fruits and vegetables are placed inside the basket.
3. Weight sensor detects overloading and a buzzer rings if the basket is over loaded.
4. The transparent lid is closed.
5. The user selects the washing time using the control buttons.
6. Salt Water is sprinkled on the food items through the nozzles until half of selected time.
7. The pipe containing nozzles move horizontally with the help of linkage mechanism to sprinkle the salt water on all food items.
8. The water-level sensor checks the water level.
9. The ESP32 controls the motor to rotate the brushes present at the bottom.
10. Air bubbles are created using air pump to wash the food items
11. Then the salt water sprinkling is stopped and normal water is sprinkled.
12. Again the water level sensor checks the water level.
13. After the selected time, the washing cycle stops.
14. The drain pump removes the used water.
15. The buzzer indicates completion.
16. In case of emergency ,there will be a manual stop button

---

# 5.3 PRODUCT ARCHITECTURE

The product is divided into different subsystems that work together to perform the washing operation.

### Product Architecture Diagram

```text
                    AUTOMATED FOOD WASHING MACHINE
                              │
              ┌───────────────┼───────────────┐
              │               │               │
              ▼               ▼               ▼
       Mechanical        Water System     Control System
         System             System            │
              │               │               │
        ┌─────┴─────┐    ┌────┴─────┐    ┌───┴──────────┐
        │           │    │          │    │              │
        ▼           ▼    ▼          ▼    ▼              ▼
     Basket      DC Motor Pump    Nozzles ESP32       User Interface
                                      │       │              │
                                      │       │       ┌──────┼──────┐
                                      │       │       │      │      │
                                      ▼       ▼       ▼      ▼      ▼
                                Water Level Sensor Display Buttons Buzzer
                                        │
                                        ▼
                                Ultrasonic System

                         Drain System
                              │
                              ▼
                         Drain Pump
