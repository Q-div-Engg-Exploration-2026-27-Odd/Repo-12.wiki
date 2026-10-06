
# Food Washing Machine – Team 12

## 3. Problem Definition



Design a food washing machine which is able to wash food cleanly. The machine should be user-friendly. It should wash the items in 2 modes: a) using salt water, b) using pure water 
Salt water must be used as a method of sanitization.
 The machine must hold up to 1.5 kg of food items.
When too many items are loaded, the machine should sense it and give a warning.
Cleaning should take place using a rotating brush and also using the air bubble method.
The rotating brush must be driven by a motor and the air bubbles by an air pump.
 The machine should indicate completion of the process using a buzzer (controlled by Arduino).
The time of one washing cycle must be controlled by the user.
 The weight of the model should be under 4 kg and the size around 1.5 cubic feet.
The budget of making this project must be under Rs. 3500.
 There should be a button to stop the process manually in case of emergencies.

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
| 13 | What is the volume of water required for washing the vegetables? | 2 to 5 liters of water |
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
| 13 | Water volume required |  | |✅ |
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

Design a simple, low-cost and efficient semi-automatic food washing machine for households and small food businesses. The machine should be user-friendly,  made using use safe materials and reduce manual effort while giving more consistent washing than hand washing. Water must be kept away from all electrical components.

---

## 3.4 Identify Constraints


## Problem Definition Version 1.2


The design must meet these constraints:

 Budget: under Rs. 3500
Weight: under 4 kg
 Size: around 1.5 cubic feet
Maximum load: 1.5 kg of food items
Wash cycle time: set by the user

---

## 3.5 Establish Functions



## Problem Definition Version 1.3




The machine must perform these functions:

- Sanitize food using salt water
- Clean food using a rotating brush (driven by a motor) and air bubbles (from an air pump)
- Sense overloading and show a warning
- Let the user set the duration of one wash cycle
- Indicate completion of the cycle with a buzzer
- Control the pump, motor and buzzer using an Arduino
- Provide a manual emergency stop button
- Reduce surface contaminants (it will not completely remove pesticides)

3.3 Identify Client's Objectives

No.| Client's Objectives
1| To provide a simple, low-cost and efficient method for washing food items.
2| To reduce manual effort involved in washing food items.
3| To provide consistent and effective washing.
4| To make the machine user-friendly and semi-automatic.
5| To use safe materials for washing food items.
6| To provide the machine for households, small food businesses and similar users.
7| To reduce surface contaminants from food items through the washing process.

---

3.4 Identify Functions

No.| Functions
1| To wash food items using salt water.
2| To wash food items using pure water.
3| To sense excessive loading and provide a warning.
4| To clean food items using a rotating brush.
5| To clean food items using an air-bubble mechanism.
6| To control the rotating brush using a motor.
7| To control the air bubbles using an air pump.
8| To allow the user to adjust the washing time.
9| To indicate completion of the washing cycle using a buzzer.
10| To allow the user to stop the machine manually during an emergency.
11| To control the motor and pump using Arduino.
12| To prevent water from reaching the electrical components.
13| To indicate when the machine is overloaded.

---

3.5 Identify Constraints

No.| Constraints
1| The machine should have a maximum food capacity of 1.5 kg.
2| The size of the machine should be approximately 1.5 cubic feet.
3| The weight of the machine should be approximately 4 kg or less.
4| The total manufacturing cost should be within ₹3500.
5| The washing cycle duration should be adjustable according to the user's requirement.
6| The machine should operate in two washing modes: salt water and pure water.
7| The machine should use a rotating brush and an air pump for cleaning.
8| Electrical components must be protected from water.
9| A manual emergency stop button must be provided.
10| Materials used for the washing chamber should be safe for food contact.
