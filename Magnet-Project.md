# 🧲 Magnet Project: Fruits in a Basket

> [!NOTE]
Purpose:
This page details the final concept and prototype direction for our project — the Magnet System.
It explains the interaction design, hybrid hardware–software functionality, and how the system fosters collaboration, accountability, and awareness among students who share cooking spaces.

## ❕Concept Overview + Justification
Cooking in shared student spaces is often fragmented and asynchronous — some prepare ingredients earlier, others cook later, and cleaning responsibilities are easily forgotten.

The Magnet System addresses this by introducing a tangible, playful way to coordinate cooking and meal-related tasks without needing another screen or app.
Each magnet represents a task — an object that students can see, touch, and move — turning the kitchen itself into a shared, interactive communication hub.

## 💭 Design Rationale 
- Promotes collaboration and shared ownership in communal kitchens
- Encourages awareness of what others are doing or need help with
- Reduces reliance on apps and screens, which both Rosti and Ben pointed out should be the case
- Provides a multi-user, multi-context experience — bridging physical action and digital feedback
- Supports **asynchronous** coordination, allowing users to contribute at different times of day

## 🔌 The System
The Magnet System is a hardware-software hybrid, where the physical magnets are supported by a central notification system (an app)

### 🧱 Hardware
- Fruit-shaped magnets: Represents each task - the larger the fruit, the more important the task
- Basket Magnet: The central 'home' for the fruit - automatically marks and disables magnets once returned to the basket

### ⚡ Software
- Mobile/Web Application - allows assigning of task (name + time) and notifies when task is:
   - completed,
   - assigned, and
   - overdue.

## ⚙️ How does this look like in practice?
**1. Task assignment**
- Choose a magnet (size represents importance)
- Assign a task name and deadline  - e.g., Buy onions by 6 PM
- Task appears on the application for all members and is visible in the physical space as the fruit will be missing from the fridge

**2. Progress Tracking**
- When a user finishes their task, they place the magnet back on the 'basket'
- System detects this, and notifies all users the task is done and magnet is disabled

**3. Overdue Alarm**
- IF a task is not completed by a set time, the magnet buzzes and vibrates loudly 
- Alert continues until the magnet is returned to the basket
- Social pressure to finish the task (or at least a major annoyance until its done)

## 🌊 Interaction Flowchart ##
**1. Create Task** → User picks a magnet and assigns a description + time
**2. Perform Task** → Task is visible to everyone; others can offer help
**3. Complete Task** → Magnet returned → System notifies group
**4. Miss Deadline** → System alarm triggers until magnet is replaced

## 💭 Prototyping Plan ## 
### Pre-technology prototype ###
- Use real fridge magnets to simulate task creation and completion
- Observe user behaviour and group coordination patterns
- Collect feedback on visibility, motivation, and engagement

### Technology Prototype ###
- Implement larger size prototype which allows a phone to be inserted to simulate the microcontroller and sensor
- Simple web interface for assigning and displaying tasks
- Evaluate usability and social impact in shared kitchens

>[!TIP]
The system’s strength lies in keeping the kitchen the central medium of communication, not the phone.
The tangible magnets ensure collaboration is visible, immediate, and inclusive — even for those not using digital devices.

## 🧭 Meeting DECO3500 Goals ##
| Criteria | How the 'Fruit Basket' Responds |
| -------- | ------------------------------- |
| Social Computing | Promotes coordination, awareness, and shared responsibility in group cooking without to need for direct communication. | 
| Mobile Computing | Connects the physical presence of the magnet with the tasks - the fridge (and kitchen) is a key point of meeting and common area, so it takes advantage of this facrt to provide a mobile experience |
| Multi-User Interaction | Multiple users can assign, complete, and respond to tasks |
| Tangible Interaction | Moves away from app-based UX toward embodied, real-world interaction |

## 🔔 Summary
**Problem:** Students struggle with coordination in shared cooking spaces\
**Insight:** Digital solutions fail to capture social spontaneity\
**Design:** Tangible, hybrid system that blends play, accountability, and awareness\
**Outcome:** The Magnet Project — a proof-of-concept prototype for social and mobile computing in shared kitchens

>[!IMPORTANT]
Conduct user testing with prototype magnets to evaluate engagement, effectiveness, and how playfulness affects collaboration.
Insights from these sessions will guide refinements for the Week 12 tradeshow demonstration.