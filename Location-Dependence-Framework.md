# Overview: From Planning to Showcase
Based on the Designing for Location Dependenence Framework:

![DesignForLocation](http://designforlocation.org/images/diagram.png)


However, for appliactions of other frameworks see: [FrameWork Analysis by Saafwaan](https://github.com/sahajdeep31/DECO3500-balanced-Bites/wiki/FrameWork-Analysis)


# 🧱 Foundation

## People: *Who was to engage with our experience?*
1. Primary Stakeholders - For us, it was clear who would be the key target demographic and domain for our experience - university students who lived away from family. 
2. Secondary Stakeholders - Facilitators for our experience would be centrally the development team (us at Balanced Bites).
3. Ther was no clear tertiary stakeholder for our project. Tutors *may* be additionally involved as tertiary stakeholders in providing feedback and being able to experience of prototype during the showcase.

The primary stakeholders would be able to be enagged through conversation, surveys, and most importantly, interviews. This is as our experience is primarily about how people work together and the potential friction that arises from this.

## Site: *Where would the experience take place?*
As we wanted to take advantage of the physical space (instead of simply creating an app), the key site was the kitchen. This was for 3 main reasons:
1. The kitchen is a central space within a living area - most people who live in a house will pass it multiple times;
2. As the focus is on collaborative cooking, it seemed obvious most of the interactions happen were cooking is done (kitchen); and
3. The prototype itself takes advantage of the fact that the fridge (in particular) is a key part of the kitchen and is already used commonly for reminders - we sought to develop our concept based on this cultural norm.

## Motivation: The key *motivation* for pursuing the experience stemmed from one main pain point.
We observed the difficulty for many univeristy students to maintain healthy eating habits. This observation stemmed, not just from our personal experiences and annecdotes, but also seen through research. 

For example:
- [Shi et al (2022)](https://www.mdpi.com/2072-6643/14/21/4522) stated that "Diet Quality among Students Attending an Australian University Is Compromised by Food Insecurity and Less Frequent Intake of Home Cooked Meals";
- About 31% of students do not have a fixed meal schedule and 60% say university course arrangement disrupts their proper eating habits [(Avram et al, 2025)](https://www.mdpi.com/3103092)
- For many the young adult (18-25) stage of life "appears increasingly characterized by a shift towards less healthy dietary intakes, a disruption of eating behavior patterns and weight gain. Rates of food insecurity, defined as a lack of access to adequate food to support a healthy and active lifestyle, are also high in higher education students, with potential detrimental consequences on academic achievement as well as physical and emotional health." [(Assilian et al, 2024)](https://ijbnpa.biomedcentral.com/articles/10.1186/s12966-024-01613-7)
- Interviews of peers undertaken by team members also reflected the sentiment that many interviewees thought eating out or even skipping meals was preferred over cooking especially during busy times.

## Aims: Through our experience, we wishes to achieve:
1.  **For us (Balanced Bites):** experience and an increased knowledge in both the struggles students have with maintaining proper eating habits, and how to integrate social and mobile computing to increase the quality of life. (...and also getting praise and a high mark for our efforts)
2. **For the users/participants:** A way to be able to promote and further physical and social wellbeing, by using food (especially the process of cooking) to help.
3. **For others (Ben and Tutors)**: To be able to see the team's understanding of social and mobile computing concepts by the way they are applied in conceptualising, prototyping, and presenting the experience.

## Inspirations: What came before?
On a base level, there were many intiatives to try promote healthier eating for university students:
From [Yumeng et al (2022):](https://www.mdpi.com/2072-6643/14/21/4522)
1. **Smart Student Meal Hub** – A mobile app that creates budget-friendly, healthy weekly meal plans tailored to students’ cooking skills, schedules, and available equipment. It would include step-by-step recipes, integrate local supermarket discounts, and map on-campus kitchen facilities.
2. **Campus Cooking Pods** – On-campus shared kitchen spaces equipped with basic appliances, recipe screens, and ingredient kits. Students could book short time slots to cook quick, affordable meals, promoting both cooking skills and social connection.
3. **Meal Match Platform** – A social platform that matches students with similar dietary preferences to cook together or share bulk meal prep, reducing costs and food waste while promoting healthier eating through peer support.
From [Assilian et al (2024):](https://ijbnpa.biomedcentral.com/articles/10.1186/s12966-024-01613-7)
4. **Participatory Meal-Sharing Platforms** - Instead of cooking alone, students can collaborate on meal planning, assign roles, and share costs. This participatory structure empowers them to feel ownership over their eating habits, making nutritious and affordable meals both accessible and social.
5. **Cooking workshops and food provision schemes**


## Outcomes
1. As a result of *designing* the experience, we were seeking to practically apply the mobile and (mainly) social computing principles discussed in the studios.
2. As a result of *participating* the experience, we sought to incentivise working with others to ensure healthy and consistent eating habits.

These metrics would be primarily be measured through surveys and interviews as the experience (especially in relation to accountability) cannot be measured only with participation levels and numerical data as the use case for everyone will vary. However, numerical data could be measured in terms of the:
1. Consistency of meals after using the magnets;
2. Duration of time required from each person (i.e., how long did each person have to spend dividing the task as opposed to if everything was done alone?)
 
## Resources: 
1. Participants: University students (especially within our domain) would have access to:
   - Smart devices that can notify them and allow them to communicate with others
   - For some, applications that can track others (with consent)
   - Access to online resources for cooking and meal prep

2. Location: What would the site (kitchen) have that could be utilised?
   - A fridge (which is both a key part of the kitchen and a giant magnet)
   - The open space of the kitchen itself could be utilised - brighter colours may stand out more
   - Everything is indoors so there is no need to be concerned with any external damage

3. What new things will be introduced?
   - For the Fruit Basket Magnets, a new element on the fridge would be introduced - however, the size will not be major as to block anything on the fridge or impede access to the fridge.
   - There will be enough support from the tutors alongside the staff in the lab
   - Costs for development will be low and manageable as the prototype that will be presented will be present in a playful physical item and also as a digital prototype.

4. Front-end and Back-end?
   - For the front-end, users will have to possess: 
      - access to a mobile device (or even a PC)
      - batteries as the magnets require power (although it will drain very slowly as the digital functionality is intentionally kept minimal)
   - For the back-end:
      - As the magents will have to communicate through a server, server infrastructure (and costs) will have to be present
      - As a result, cybersecurity measures would have to be implemented and maintained to protect user information

# 🏃 The Experience Itself 
## Theme/Narrative
The use of the Fruits Basket Magnets are best represented through a narrative. The following is a storyboard (by Gary) for the typical usecase:
<img width="263" height="370" alt="image" src="https://github.com/user-attachments/assets/50067130-887d-4541-8e36-189d17e096cc" />

This depicts a scenario in which a group uses the Magnets to create a burger, with each person being assigned a task throughout the day.

## Nodes
Nodes describe the individual interactions points - 

> [!NOTE] 
> Description of each individual node [here.](http://designforlocation.org/nodes.html#)

### Trigger
The 'trigger' for the Fruits Basket Magnet would be the desire to prep and cook food for everyone involved (not just one person)

### Type/Theme
The type of interaction would be a mix of instruction (as each fruit assigns and instructs a task) alongside holding accountability (as the main functionality of the fruit is the punishment for not doing the task in time).

### Site
Although the main site would be the kitchen (particularly in front/on the fridge), the magnets can be activated (start blaring) anywhere it is taken. However, the **start and stop** points will always be the kitchen.

### Inner Trajectory
1. Assign a task to each 'fruit'
2. Complete the task within the specified timeframe
   - If the task is not completed and the 'fruit' is not returned in time, punishment.
3. Return the 'fruit' to the 'basket'

### Outcomes:
- Right: No punishment and notification to others acknowledging the success
- Wrong: Loud blaring and vibrating 

### Tools
- The magnets
- Mobile device or personal computer for assigning and also being made known when a task is met
- Fridge (or any otehr magnetic surface where the basket can be placed)
- A server to host the data

### Public face
- The magnet itself serves as the biggest indicator of progress (of a task being finished or not finished)
- Mobile device notification is also sent (but is supplementary to the magnet itself)

### Relationships
- Relates to the collaboration of the meal preparation process as it facilitates wordless communication

