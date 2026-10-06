
# Food Washing Machine – Team 12

## 3. Problem Definition

### Problem Statement

Design a food washing machine which is able to wash food cleanly. The machine should be user-friendly. It should wash the items in 2 modes: a) using salt water, b) using pure water *(text cut off in photo, please verify)*.

- Salt water must be used as a method of sanitization.
- The machine must hold up to 1.5 kg of food items.
- When too many items are loaded, the machine should sense it and give a warning.
- Cleaning should take place using a rotating brush and also using the air bubble method.
- The rotating brush must be driven by a motor, and the air bubbles by an air pump.
- The machine should indicate completion of the process using a buzzer (controlled by Arduino).
- The time of one washing cycle must be controlled by the user.
- The weight of the model should be under 4 kg and the size around 1.5 cubic feet.
- The budget of making this project must be under Rs. 3500.
- There should be a button to stop the process manually in case of emergencies.

---

## 3.1 Question and Answer

| No. | Question | Answer |
|---|---|---|
| 1 | What is the main objective of this machine? | To provide a simple, low cost and efficient method for washing food items |
| 2 | What sanitization method is used to wash the food items? | Salt water is used as a method of sanitizing food items |
| 3 | How does the machine handle situations when too many vegetables are loaded? | The system will sense it and show warning |
| 4 | What mechanism is used to clean the vegetables? | Air bubble forming mechanism (using air pump) and a rotating brush (using motor) |
| 5 | What is used for emergency stop? | Manual emergency stop button |
| 6 | What is the size of the machine? | 1.5 cubic feet |
| 7 | Is it semi-automatic? | Yes, the machine is semi-automatic |
| 8 | What is the time duration to complete one wash cycle? | Can be altered according to the user |
| 9 | What is the budget? | Rs. 3500 |
| 10 | Does it remove pesticides completely? | No, it can reduce some surface contaminants but cannot completely remove pesticides |
| 11 | Does it indicate the completion of one wash cycle? | Yes, it will indicate using a buzzer |
| 12 | Are the materials used safe? | Yes |
| 13 | What is the volume of water required for washing the vegetables? | *(answer not filled in yet)* |
| 14 | How is it better than washing by hand? | It can reduce manual effort and provide more consistent washing |
| 15 | Who are the target users? | Households, small food businesses and similar users |
| 16 | What is the weight of the machine? | 4 kg |
| 17 | What is the maximum load the machine can hold? | Machine can hold up to 1.5 kg |
| 18 | Is water prevented from reaching the electrical components? | Yes |
| 19 | How are the pump and motor controlled? | They are controlled by Arduino |
| 20 | Will the machine indicate if overloaded? | Yes |

---

## 3.2 Basic Survey and Requirements

Each answer classified as an Objective, Function or Constraint.

| No. | Answer | Objective | Function | Constraint |
|---|---|---|---|---|
| 1 | Simple, low cost and efficient washing | ✅ | | |
| 2 | Salt water sanitization | | ✅ | |
| 3 | Senses overload and shows warning | | ✅ | |
| 4 | Air bubbles (air pump) and rotating brush (motor) | | ✅ | |
| 5 | Manual emergency stop button | | ✅ | |
| 6 | Size 1.5 cubic feet | | | ✅ |
| 7 | Semi-automatic | ✅ | | |
| 8 | Wash time set by user | | | ✅ |
| 9 | Budget Rs. 3500 | | | ✅ |
| 10 | Reduces surface contaminants, not pesticides completely | | ✅ | |
| 11 | Buzzer indicates completion | | ✅ | |
| 12 | Safe materials | ✅ | | |
| 13 | Water volume required | ✅ | | |
| 14 | Reduces manual effort, consistent washing | ✅ | | |
| 15 | Target users: households, small food businesses | ✅ | ✅ | |
| 16 | Weight 4 kg | | | ✅ |
| 17 | Maximum load 1.5 kg | | | ✅ |
| 18 | Water kept away from electrical parts | ✅ | | |
| 19 | Pump and motor controlled by Arduino | | ✅ | |
| 20 | Overload indication | | ✅ | |

---
## 3.3 Identifying Client's Objectives



## Problem Definition Version 1.1

Design a simple, low-cost and efficient semi-automatic food washing machine for households and small food businesses. The machine should be user-friendly, use safe materials, and reduce manual effort while giving more consistent washing than hand washing. Water must be kept away from all electrical components.

---

## 3.4 Identify Constraints


## Problem Definition Version 1.2

Design a simple, low-cost and efficient semi-automatic food washing machine for households and small food businesses. The machine should be user-friendly, use safe materials, and reduce manual effort while giving more consistent washing than hand washing. Water must be kept away from all electrical components.

The design must meet these constraints:

- Budget: under Rs. 3500
- Weight: under 4 kg
- Size: around 1.5 cubic feet
- Maximum load: 1.5 kg of food items
- Wash cycle time: set by the user

---

## 3.5 Establish Functions



## Problem Definition Version 1.3

Design a simple, low-cost and efficient semi-automatic food washing machine for households and small food businesses. The machine should be user-friendly, use safe materials, and reduce manual effort while giving more consistent washing than hand washing. Water must be kept away from all electrical components.

The design must meet these constraints:

- Budget: under Rs. 3500
- Weight: under 4 kg
- Size: around 1.5 cubic feet
- Maximum load: 1.5 kg of food items
- Wash cycle time: set by the user

The machine must perform these functions:

- Sanitize food using salt water
- Clean food using a rotating brush (driven by a motor) and air bubbles (from an air pump)
- Sense overloading and show a warning
- Let the user set the duration of one wash cycle
- Indicate completion of the cycle with a buzzer
- Control the pump, motor and buzzer using an Arduino
- Provide a manual emergency stop button
- Reduce surface contaminants (it will not completely remove pesticides)
