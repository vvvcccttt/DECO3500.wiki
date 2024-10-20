Welcome to the DECO3500 wiki!

**Conference poster & Promotional Material:**
![Poster](https://github.com/vvvcccttt/DECO3500/blob/main/Exhibition%20Materials/Poster_1.png)


## Design Process Overview ## 

Planning a family road trip is very different from self-guided tours and group tours. This is because individual preferences within a family can vary, making it challenging to create a specific plan that satisfies all family members' travel preferences. Our project aims to address this issue. Our target audience includes family groups of all ages, such as newlyweds, families with young children, multi-generational families, and camping enthusiasts. The team hopes to ensure that every type of family can enjoy a tailored and satisfying road trip experience by designing a family trip planning app.

In the initial phase of the project, the team primarily used interviews and probe-based research methods. Each team member participated in this process, and a total of 11 members from different families were interviewed. From the interviews, we found that users are concerned about many aspects of a travel planning app. These include whether the app supports personalized route planning, whether it provides budget management and control features, and whether it can adjust routes flexibly based on real-time traffic conditions. Additionally, the app needs to offer good visual support and have a simple, user-friendly interface. It should also be child-friendly and include comprehensive recommendations for attractions and dining. Ideally, the app would have built-in navigation and safety alerts, as well as features that allow family members to prioritize preferences and vote on route changes during the trip. Based on the data collected from the interviews, the team also successfully created some personas and developed two user stories centered on Mike and David. In terms of culture probes, the team invited three families to mark the places they visited during their trips. By analyzing their routes, we further validated some of the conclusions from the interviews (flexible route planning, personalized recommendations, and meeting diverse user needs).

Before starting the app design, the team carefully considered ethics to ensure the project aligns with the interaction design ethics framework (Loke & Matthews, 2020). After reading relevant literature and discussing it, the team identified five main ethical issues and corresponding mitigation strategies. These five ethical issues are Data Security and Privacy, Transparency and Informed Consent, Bias in Recommendation Features, Impact on Decision-Making Autonomy, and Impact on Social Relationships. The mitigation strategies include implementing strict data encryption measures to ensure the security of data transmission and storage, providing clear explanations of service terms and privacy policies, regularly reviewing the recommendation system, ensuring users retain final decision-making authority, and encouraging family members to participate in the decision-making process.

In the initial design phase of the app, the team combined the results from research methods and insights from the literature to design features for the project and sketched low-fidelity prototypes. The earliest features of the prototype included personalized route planning, budget management and control, real-time traffic conditions with flexible adjustments, multilingual support, and communication tools, visual decision-making support, child-friendly features, a simple and user-friendly interface, comprehensive attraction and dining recommendations, built-in navigation and safety alerts, priority ranking among family members, and a voting function.

Inspired by the paper "Fusing Traffic Sensor Data for Real-time Road Conditions" (Bouillet et al., 2013), the team’s app can provide more accurate personalized route planning for family members by integrating and analyzing data, including weather and traffic conditions. This enables real-time updates of the itinerary and offers suggestions for the best routes. Drawing on insights from "The Pit Stop Problem: How to Plan Your Next Road Trip," the app can recommend stopovers (such as restaurants or gas stations) for family trips, optimizing routes to ensure users can enjoy services without frequently interrupting the journey. Based on the paper "Dense Retrieval with Continuous Explicit Feedback for Systematic Review Screening Prioritisation," the app can offer a feature that prioritizes preferences among family members. This helps different family members rank various attractions based on their needs, allowing for dynamic adjustments to the trip plan.

Additionally, inspired by "Research on Satisfaction of Rural Homestay Tourism in Enshi Autonomous Prefecture of Hubei Province based on IPA Analysis Model," which indicates that users often want to see reviews and perceive good value, the app can develop a review feature. Through an analysis of service quality, this feature would help users find better attractions and dining options, enhancing the overall satisfaction of the trip.


 **Low-Fidelity Prototype**
![Description of the image](https://github.com/vvvcccttt/DECO3500/blob/main/prototype/sketch.png)

After further refinement and iteration of the low-fidelity prototype, the team developed two versions of a mid-fidelity prototype. The first set of prototypes included the following interfaces: "Login," "Home," "Input," "Voting," "Overview," "Recommendation" (1), "Recommendation" (2), "Search," "Profile," "Family Chat," and "Plan." By interacting with these interfaces, users could complete registration or login, create a plan, share information with family members, vote on attractions (fostering collaboration between family members via voting or group chat, incorporating concepts of Collaboration and Conversation from social computing), view the overall trip schedule broken down by day, access recommendations for attractions and restaurants (utilizing location-aware knowledge from mobile computing), search and filter information, view personal details and history, communicate with different family members, and list activities scheduled for specific times each day.

Compared to the first set, the second set of prototypes introduced additional content. This included the "Road" interface, "Location" interface (1), and "Location" interface (2). These new interfaces provided features for displaying real-time traffic information, allowing family members to view the distance between shared attractions and their location, as well as displaying more detailed distance information.

**Mid-Fidelity Prototype** 
**Version 1**
![74460c68c87c1129e712432c3c4fad0](https://github.com/user-attachments/assets/64402a90-0945-41fe-90f5-57241eeb6693)

**Version 2**
![pro2](https://github.com/user-attachments/assets/bd8e6fa2-61bf-44ab-89bd-b07c1c21eb6f)

Subsequently, the team invited three members from different families to participate in evaluating the prototypes. Based on the feedback from the evaluation, the team made adjustments and developed a high-fidelity prototype. For the high-fidelity prototype, several key modifications were made:

Travel Plan Creation Process: The flow was improved by adding prompts to help users select destinations more easily.
Preference Input Method: The text input was replaced with selectable options to make it more user-friendly and efficient.
Priority Sorting System: A more intuitive priority ranking system was implemented to streamline the decision-making process.
Visual Design Adjustments: Various visual design elements were optimized for clarity and usability.
Additionally, the team reconsidered whether the family chat and voting features were necessary to retain, based on the feedback received during the evaluation.

**High Fidelity Prototype** 
**Part A:**
![Part A](https://github.com/vvvcccttt/DECO3500/blob/main/prototype/Picture1.png)

**Part B:**
![Part B](https://github.com/vvvcccttt/DECO3500/blob/main/prototype/Picture2.png)

**Part C:**
![Part C](https://github.com/vvvcccttt/DECO3500/blob/main/prototype/Picture4.png)

**Part D:**
![Part D](https://github.com/vvvcccttt/DECO3500/blob/main/prototype/Picture3.png)

The new high-fidelity prototype is divided into four parts:

Part A consists of the "Login (Welcome)" interface, "Login" interface, "Join" interface, "Sign up" interface, and "Slogan" interface. This section primarily focuses on login methods, registration information, or joining an existing travel plan.

Part B includes the "Input1" interface, "Input2" interface, "Input Room/Food/Place" interface, "Input example" interface, "Outline" interface, and "Plan Home" interface. Part B mainly covers the itinerary setup process for users. Based on the inputted destination and travel preferences (such as budget and accommodation style), the system creates a personalized travel plan for the user.

Part C contains the "Chat Manage" interface, "Family Chat 1" interface, "Family Chat 2" interface, "Vote" interface, "Family Chat 3" interface, "Family Chat 4" interface, and "Position" interface. Family members can collaborate on or adjust the travel plan through chatting, and voting, and can communicate or check each other's location at any time.

Part D is made up of the "Road" interface, "Recommend" interface, and "Place Recommend" interface. This section allows users to navigate to attractions and get recommendations for nearby restaurants and attractions based on their location and navigation information. If time permits, users can visit additional attractions suggested by the system.

The team placed the high-fidelity prototype in different family environments and conducted tests using the think-aloud method. Most users were able to smoothly switch between different functions, navigate the various interaction interfaces without confusion, and quickly complete family travel plans and make decisions about travel destinations.

                                                       Reference List

Bouillet, E., Chen, B., Cooper, C., Dahlem, D., & Verscheure, O. (2013). Fusing traffic sensor data for real-time road conditions. _Proceedings of First International Workshop on Sensing and Big Data Mining, 571,_ 1–6. 

https://doi.org/10.1145/2536714.2536722 


Gollapudi, S., Kollias, K., & Panigrahi, D. (2022). The pit stop problem. _Proceedings of the 30th International Conference on Advances in Geographic Information Systems, 150, _1–9. 

https://doi.org/10.1145/3557915.3560982 


Mao, X., Zhuang, S., Koopman, B., & Zuccon, G. (2024). Dense retrieval with continuous explicit feedback for systematic review screening prioritisation. _Proceedings of the 47th International ACM SIGIR Conference on Research and Development in Information Retrieval, 2125,_ 2357–2362. 

https://doi.org/10.1145/3626772.3657921 



Liang, S., & Hu, H. (2023). Research on satisfaction of rural homestay tourism in Enshi Autonomous Prefecture of Hubei Province based on IPA Analysis Model. _Proceedings of the 2023 6th International Conference on E-Business, Information Management and Computer Science, 2022,_ 42–49.

 https://doi.org/10.1145/3644479.3644487 



Loke, L., & Matthews, B. (2020). Scaffolding of Interaction Design Education Towards Ethical Design Thinking. Available 
via 

https://link.springer.com/chapter/10.1007/978-981-15-5780-4_8#citeas.


## Responsibility ##

| Name       | Responsibilities                                                                                                    |
|------------|---------------------------------------------------------------------------------------------------------------------|
| Wei Liu  |    Wei Liu completed part of the interviews, contributed to the workflow documentation, conducted literature reviews, and handled user evaluation tasks. He also provided many creative ideas and revisions for the entire team and was the primary leader of the group.                 |
| Yao Xiao |      Yao Xiao completed part of the interviews and handled the majority of the prototype design (she was the primary designer of the group). She also created posters and other promotional materials for the team.                            |
| Weiduo Lin | Weiduo Lin completed part of the interviews and literature review and was responsible for the project’s interview summary. He was also the main technical lead for the "road" interactive interface. |
| He Zong | He Zong completed part of the interviews and literature review and was the main technical lead for the interactive interface of Part C of the prototype (specifically the "Family Chat" and "Vote" functions). |
| Jiawen Li | Jiawen Li completed part of the interviews and literature review, created the textual content for the interaction storyboards, and was the main web development lead for Part A and Part B of the prototype. |
| Yuqing Zhang | Yuqing Zhang completed part of the interview tasks, the culture probes task, the operation introduction and instructions for the prototype, the initial draft of the design overview, the prototype Sketch, the creation of the project Persona, partial workflow documentation, the description of Ethics, and was responsible for managing the entire GitHub page. |

