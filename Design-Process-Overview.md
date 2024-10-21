The visual aids of our design are available on this [poster](https://drive.google.com/file/d/1qaiWf6iXGB_O9KXABK5ihoDeOeRTtxRo/view?usp=sharing) and [video](https://youtu.be/Ig_84dFAPGA).

We provide a [link to our prototype](https://github.com/madhul-chand/food-designers), including the instructions for deployment and usage.

***

# Summary
This project addresses international students' challenges in meal planning, ingredient management, and food waste, particularly in shared kitchens within student accommodation. Many international students struggle with irregular meals and unhealthy dietary patterns [1, 2, 7], exacerbated by a lack of recipes, grocery planning, and efficient ingredient use.
An online survey and interviews with international UQ students highlighted these issues, emphasising the impact on meal planning and motivation. While previous solutions have focused on monitoring eating habits [3, 4, 5, 6], only some have considered the social and mobile contexts or the unique environment of shared kitchens. Additionally, cultural factors, particularly among Asian students, significantly influence meal choices and preparation styles [6].
To address these problems, our solution integrates pantry management, recipe selection, and ingredient tracking into one seamless experience. This design leverages social and mobile computing concepts to provide a time-efficient, culturally aware solution for international students, helping them manage their eating habits more effectively in shared living spaces.

# Process
## 1st Stage: Design Proposal
Our first proposal introduced our domain and its background and proposed design opportunities. Then, we conceptualised a platform that brings together students with a shared interest in cooking and meal preparation. This platform allows students who love cooking to share their recipes, which can be filtered by cuisine, diet, or cooking skill level.
From our proposal, we received feedback as follows:
* Specify the target users rather than general international students.
* It can be related to food habits and meal planning, but what's important is that it impacts this domain.
* In the design opportunities, consider the concepts of social and mobile.

## 2nd Stage: Research and Design
In this stage, we specified our target users as international university students living in student accommodation with a shared kitchen. The initial concept was refined into a sharing recipe platform with a device implemented in each kitchen throughout the accommodation. Students can also use their devices to engage with the platform for social interaction.

![First iteration concept](https://github.com/madhul-chand/food-designers/blob/main/wiki_images/First%20iteration.jpeg)

In this stage, we presented the results of our user research, including the online survey and interviews with our target users, with the key findings:
* Students' ways of planning meals and cooking depend significantly on their tastes, cultural backgrounds, and where they live. 
* The common problems are time constraints and needing help finding recipes that fit their diet.
* Most wanted a platform that could offer essential recipes to their culture, make meal planning easier, cut down on food waste, and provide recipes according to the available ingredients.

![Initial sketch on paper](https://github.com/madhul-chand/food-designers/blob/main/wiki_images/Initial%20sketch%20paper.jpeg)

The figure above is our initial sketch based on the current idea at this stage. We received feedback on our design's social and mobile concepts, and the domain's too broad. We reflected on the input and resulted on these points:
* We need to emphasise the mobile concept more.
* Social concepts for international university students might be beyond traditional social media.
* Focusing on the entire user experience, not just individual elements, is crucial. Also, consider how the data can be entered into/stored in the system to proceed to the next task.

## 3rd Stage: Design and Evaluate
After thoroughly considering the social and mobile concepts, we refined our design ideas and focused on a more specific problem.

![Second iteration concept](https://github.com/madhul-chand/food-designers/blob/main/wiki_images/Second%20iteration.jpeg)

Through several iterations to firming our concept, we conclude the design to be:
* Use only the kitchen table display.
* For the pantry, we use a sensor. For now, the user flow is:
* After the user interacts with the kitchen display, it will show a colour (representing students' room cards as their identity to gain access to the pantry)
* The colour will be scanned/detected to open the pantry → use the Arduino Circuit Playground as the sensor and reactor, turning on the light and making a sound.

# Design Requirements
* A website is used as the system interface for the kitchen table display.
* A sensor is used to secure the storage of ingredients in the community pantry.
To understand the interaction flow, we developed interaction flow by considering the location dependence design framework trajectory's section. Here is an example of interaction flow for the kitchen display.

![Interaction flow of the kitchen display](https://github.com/madhul-chand/food-designers/blob/main/wiki_images/Display%20on%20Kitchen%20Table%20-%20Finale.png)

This flow helped us to construct our prototype by considering the user interaction and functionality of the design.

## Kitchen display
This design incorporates a website that was initially designed using Figma. We conducted an initial user test using user tasks and think-aloud to understand our users' preferences and challenges from the initial design. Based on the results, we improved our design to accommodate better user flow and experience to our users. 

![Interface improvement](https://github.com/madhul-chand/food-designers/blob/main/wiki_images/Before%20after%20interface.png)

After finalising the design, the website was built on the system using programming languages. This is to provide the functional prototype in our design, where the core function is mainly on the website.

## Community pantry
This element exists as a physical object where the users store the ingredients they want to share. To access this pantry, students must tap their room card into the sensor attached. We developed the design using Arduino Circuit Playground to detect colour, which represents the students' room card, and using colour and sound to indicate that the pantry is accessible now.

# Task Allocation
## Roles
1. Madhul Chand: Leader, Engineer, Designer, Developer, User tester
1. Anabelle Emma Nardy: Engineer, Designer, Developer
1. Sri Indriyani Diartiwi: Designer, Archivist
1. YiLiang SUN: Designer

## Contribution
Based on each stage, we listed our contribution, as shown in the image below.

![Task Allocation](https://github.com/madhul-chand/food-designers/blob/main/wiki_images/Task%20Allocation.jpeg)
