Welcome to the Team--2 plus 4 wiki!

Team members: Jiawen Li(IT) 45787825, Wei Liu(Com/IT) 44575883, He Zong(IT) 46551836, Weiduo Lin（IT）46897075,Yao Xiao(ID) 48214377, Yuqing Zhang(ID) 47519655

GitHub repository link: https://github.com/vvvcccttt/DECO3500.git

## Project Outline
Our project aims to address the following issue: the planning of family road trips differs significantly from that of both self-guided and group tours. This is due to the diverse range of individual preferences within a family, which makes it challenging to develop a concrete plan that accommodates the travel preferences of all family members


## Target audience
Our target audience includes family groups of all ages, such as newlyweds, families with young children, multi-generational families, and those who love camping. The system is designed to ensure that every type of family can enjoy a tailored and satisfying road trip experience.

## Initial Paper research

In the family travel planning, because the preferences of multiple users should be taken into account to comprehensively consider the travel plan, how to provide users with accurate and suitable travel plans has become the biggest challenge.

First of all, according to the previous paper analysis, we have identified various needs of family travel planning. Existing travel planning apps tend to favour solo travel, with some focusing on attractions and landmarks while others focus on accommodation and food. Family members or groups travelling have diverse needs for accommodation. To solve this problem, we propose an application that can customise travel plans for family trips based on the dietary and accommodation preferences of each travel member. This application can be integrated into everyone's preferences, and according to the importance can also include nearby tourist attractions to meet the needs of the whole family.

We can use technology to help us solve problems. Multiple papers mentioned in the document show how different technologies can address specific challenges of family travel planning. For example, Zhang et al(Enhancing Travel Planning and Experiences with Multimodal ChatGPT 4.0.). The study uses ChatGPT 4.0 to analyse family preferences and provide personalised recommendations by integrating multimodal AI technology, not only enhancing the planning process, but also enhancing the personalization and accuracy of the experience. In addition, the study of Du et al(Travel planning problem considering site selection and itinerary making.). uses fuzzy analytic hierarchy Process (FAHP) and dynamic programming to solve the problem of destination selection and itinerary scheduling, which allows the system to comprehensively consider the priority of various travel destination schemes, so as to optimise the travel planning of the whole family.

In addition, the cost of travel is an important factor that should be taken into account when travelling. For example, the study by Lv et al(A Big Data Platform Tourism Price Strategy Method with Map/Reduce.). in this article uses Hadoop and Quartz technologies to process and analyse large amounts of data to develop a complex price comparison system that can dynamically adjust
recommendations and optimise travel budgets based on user input. Therefore, when designing the system, we can consider optimising travel costs and routes through cloud computing and big data technology.

Through research and analysis of the above papers, we noticed that user privacy is also a very
important part. When designing a travel planning system for the home user, it is important to consider not only the precision and real-time routing enabled by technology, but also how user data is handled to ensure privacy and security, and how to enhance the overall user experience through a user-friendly interface.

In summary, in travel planning systems, multimodal AI technology can bring transformative
improvements to family travel, and we can apply such technological innovations in subsequent system designs. In addition, in order to improve the efficiency and personalised level of family travel planning, we need to always follow the user-centred design principles in user privacy protection and interface design.

[Refer to Appendix D](#appendix-D)


## Persona
![Description of the image](https://github.com/vvvcccttt/DECO3500/blob/main/Persona/Persona_Mike.jpg)

## User Stories
Mike is a student in his twenties from Australia, and his family goes on road trips every two months. They always spend a lot of time discussing and deciding on their travel destinations before each trip. While road trips can be relaxing and enjoyable, they also come with challenges. They might travel a long way to a restaurant only to find it disappointing, or face road congestion along the way. These issues have been a source of frustration for Mike. However, one day, he discovered this new app, and he was thrilled. The app solved many of the problems they faced during their road trips. They no longer needed to spend extensive time planning their trips; instead, they could rely on the app to generate detailed travel plans, check real-time traffic conditions, and read genuine reviews from other users about attractions. This made their travels much more enjoyable and hassle-free.

David plans a family vacation every year with his wife, two children, and elderly parents. Before each trip, they spend amount of time coordinating everyone's needs, including choosing suitable destinations, finding activities and accommodations that cater to all age groups, and ensuring that everyone’s interests are met.  David used to spend several days ensuring every detail was perfect, but the tedious preparations often left him feeling exhausted. The most frustrating part was that despite his extensive planning, unexpected issues could still arise, such as selecting a hotel that wasn't suitable for his elderly parents or finding activities that weren’t child-friendly.
However, everything changed when he discovered our family vacation planning app. This app can generate a comprehensive travel plan for the whole family. It not only recommends the best destinations and activities based on their needs but also checks accommodations suitable for all age groups and provides real-time traffic and weather updates. Even better, the app includes genuine reviews from other users, allowing David to make informed decisions and ensure that every family member enjoys a pleasant travel experience.

## Research Papers

After the initial literature review, the team made several attempts at technical development. However, due to the complexity of implementing multimodal AI technology and cloud computing, the team decided to abandon the specific technical plans discussed in the papers. Instead, they conducted further literature research to gain inspiration for the prototype's functionality and used simulations to replace parts of the functionality that might have required actual implementation.

Inspired by the paper "Fusing Traffic Sensor Data for Real-time Road Conditions" (Bouillet et al., 2013), the team’s app can provide more accurate personalized route planning for family members by integrating and analyzing data, including weather and traffic conditions. This enables real-time updates of the itinerary and offers suggestions for the best routes. Drawing on insights from "The Pit Stop Problem: How to Plan Your Next Road Trip," the app can recommend stopovers (such as restaurants or gas stations) for family trips, optimizing routes to ensure users can enjoy services without frequently interrupting the journey. Based on the paper "Dense Retrieval with Continuous Explicit Feedback for Systematic Review Screening Prioritisation," the app can offer a feature that prioritizes preferences among family members. This helps different family members rank various attractions based on their needs, allowing for dynamic adjustments to the trip plan.

Additionally, inspired by "Research on Satisfaction of Rural Homestay Tourism in Enshi Autonomous Prefecture of Hubei Province based on IPA Analysis Model," which indicates that users often want to see reviews and perceive good value, the app can develop a review feature. Through an analysis of service quality, this feature would help users find better attractions and dining options, enhancing the overall satisfaction of the trip.


[Refer to Appendix E](#appendix-E)

## Existing Solutions
| Existing Solutions | Strengths | Weaknesses | Improvement for FamTrip | Possible Inspiration |
|---------:|------------------|------------|----------|---------|
|[The Walking Mermaid](https://thewalkingmermaid.com/)|1.The Walking Mermaid focuses on family travel, sharing personal experiences, tips, and itineraries. This personalized touch helps build trust with readers looking for authentic family travel advice.<br/>2.The blog offers extensive content on various travel destinations, activities, and packing guides specifically aimed at families, especially those with kids. It includes practical advice that families can immediately apply to their trips.<br/>3.The Walking Mermaid has a clear, user-friendly layout that makes navigation easy. Readers can quickly find relevant content like travel tips, hiking guides, or packing lists.<br/>4.The blog often emphasizes sustainable travel and outdoor activities like hiking and camping, appealing to eco-conscious families.|1.As a blog, The Walking Mermaid primarily offers static content and lacks interactive tools, such as trip planners or real-time customization options.<br/>2.Blogs like The Walking Mermaid are static and don’t offer real-time data on traffic, weather, or changes in destination availability.<br/>3.Content on the blog is general and may not always meet the specific needs of all users. It lacks the ability to customize recommendations based on individual family preferences.|1.FamTrip could differentiate itself by offering interactive and dynamic trip-planning features. This would allow users to personalize their trips in real-time and receive customized recommendations based on preferences.<br/>2.FamTrip can provide real-time updates and integrate live traffic, weather forecasts, and booking options. This would make it a more practical tool for family road trips, offering advantages over traditional blogs.<br/>3.By contrast, FamTrip can use AI to generate personalized travel plans, taking into account the preferences, budget, and specific needs of each family. This will make the experience more tailored and convenient.|1.Like The Walking Mermaid, FamTrip can include family travel stories or reviews from users. A section for real-life user experiences could foster community engagement and increase trust in the platform.<br/>2.Drawing from the simple and user-friendly design of The Walking Mermaid, FamTrip should ensure its interface is intuitive, with easy access to key features like destination recommendations, trip itineraries, and collaborative tools for families.<br/>3.FamTrip can provide practical tools such as personalized packing lists, checklists for traveling with kids, and guides for family-friendly activities, much like The Walking Mermaid's focus on helping families prepare for their trips.<br/>4.Taking inspiration from The Walking Mermaid's focus on eco-friendly travel, FamTrip could incorporate sustainability features, offering users options for environmentally conscious routes and accommodations.|
|[Don't just fly](https://dontjustfly.com/plan-family-road-trip/)|1."Don't Just Fly" offers a holistic approach to trip planning by integrating flights, accommodations, and activities into one platform. This can simplify the planning process for families by providing all necessary elements in one place.<br/>2.The platform boasts an intuitive design that makes it easy for users to navigate, select options, and customize their itineraries. This enhances user experience, especially for families who may have varying levels of tech-savviness.<br/>3.It provides personalized recommendations based on user preferences, which can help families discover suitable attractions, restaurants, and activities tailored to their interests.<br/>4.The site encourages family collaboration in the planning process, allowing multiple family members to contribute their preferences and ideas, which can lead to a more inclusive experience.<br/>5.The platform allows users to adjust their plans easily, accommodating changing preferences or unexpected circumstances, which is valuable for family trips.|1.While it offers personalized recommendations, there may be limitations in how extensively users can customize their itineraries beyond the suggestions provided by the platform.<br/>2.Over-reliance on the application could diminish the spontaneity and adventure that often accompany family road trips, as families might feel compelled to stick closely to the recommended itinerary.<br/>3.Collecting sensitive information to provide personalized recommendations may raise privacy concerns among users, especially families who prioritize data security.<br/>4.The algorithmic recommendations could unintentionally favor certain attractions or experiences, potentially leading to an exclusion of diverse options that cater to all family members’ needs.|1.Ensure "FamTrip" offers robust customization options, allowing users to create detailed itineraries tailored to their specific preferences, including the ability to add, remove, or modify activities freely.<br/>2. Design the application to encourage flexibility and spontaneity, perhaps by integrating features that allow for real-time adjustments or suggesting unplanned stops based on user interests.<br/>3.Prioritize user data privacy by implementing transparent data collection practices and giving users control over what information is shared and for what purpose.<br/>4.Incorporate diverse datasets to train recommendation algorithms, and regularly review them to minimize bias. Allow users to indicate specific needs or preferences, such as accessibility options, to tailor recommendations.<br/>5.Enhance collaboration features by introducing interactive tools like shared planning sessions, voting on activities, or commenting on suggestions to foster deeper family involvement and discussion.|1.Take inspiration from the comprehensiveness of "Don't Just Fly" but ensure "FamTrip" offers deeper customization features. Allow users to build itineraries from scratch or significantly adjust recommended plans to suit individual family needs.<br/>2.Focus on empowering users to retain decision-making autonomy. While recommendations are helpful, emphasize that the final choices should rest with the users. Incorporating features that allow users to easily accept, reject, or modify suggestions could enhance this autonomy.<br/>3.Incorporate robust collaboration tools that facilitate real-time discussion and input from all family members. Features like shared wish lists, voting systems, and discussion forums could further enhance family engagement and decision-making.<br/>4.Prioritize transparency in how user data is used, ensuring families understand what information is collected and how it is employed. This could build trust and address privacy concerns effectively.<br/>5.Implement continuous review processes for recommendation algorithms to address potential biases. Use diverse data sources to ensure that all family members, including marginalized groups, have access to suitable suggestions.<br/>6.While planning is important, consider integrating elements that encourage spontaneity, such as last-minute suggestions or nearby attractions that families can explore on a whim.<br/>|
|[ytravel](https://www.ytravelblog.com/how-to-plan-road-trip-with-kids/)|1.YTravel offers actionable advice specifically designed for families traveling with children. This includes guidance on packing efficiently, managing travel schedules, and keeping kids entertained during long journeys. Such practical tips are invaluable for parents, addressing common challenges they face and ensuring a smoother travel experience.<br/>2.The site provides detailed information about family-friendly destinations, highlighting attractions, accommodations, and activities that are suitable for kids. This insight helps families make informed decisions about where to go and what to see, catering to their specific interests and needs.<br/>3.YTravel fosters a sense of community by encouraging readers to share their own travel experiences and tips in the comments section. This interaction helps families feel connected and supported, as they gain real-world insights and suggestions from other travelers who have similar experiences.<br/>4.The platform includes a diverse range of content types, such as articles, checklists, and downloadable resources. This variety caters to different learning styles and preferences, making the trip planning process more engaging and accessible for families.<br/>|1.YTravel primarily features static content, which may lack dynamic, personalized suggestions for users. This limitation could hinder families seeking a more customized planning experience.<br/>2.The engagement on YTravel is mainly through comments, which may not facilitate active collaboration among family members during the planning process.<br/>3.YTravel does not leverage technology to streamline the planning process, potentially making it cumbersome for families to gather all necessary information and create a cohesive itinerary.<br/>4.With a wide array of tips and suggestions, users may feel overwhelmed by the information available, making it challenging to prioritize what is most relevant for their trip.<br/>5.YTravel emphasizes content, which may lead to a lack of focus on experiential aspects of travel, such as family bonding and shared experiences.|1.Implement personalized recommendations that adapt based on user preferences, trip details, and real-time data to enhance the planning experience.<br/>2.Incorporate interactive features such as collaborative itineraries, voting mechanisms, and group discussions, enabling real-time planning and decision-making among family members.<br/>3.Utilize technology to create a seamless trip planning experience, integrating tools for route optimization, real-time traffic updates, and dynamic activity suggestions based on user preferences.<br/>4.Use user-friendly interfaces and intelligent filtering options to present the most relevant information based on user profiles, ensuring families can easily find and focus on what matters most.<br/>5.Design the application to prioritize experiential elements, encouraging families to create meaningful memories together through integrated activities and collaborative planning features.|1.Ensure that recommendations evolve based on user interactions, preferences, and trip parameters.<br/>2.Develop features that encourage active participation among family members during the planning process, fostering teamwork and shared decision-making.<br/>3.Streamline the planning process through real-time updates, smart itineraries, and tech-driven recommendations.<br/>4.Provide intelligent filtering systems to help families prioritize information and avoid feeling overwhelmed.<br/>5.Focus not just on planning logistics but also on enriching family interactions and experiences during the trip.|
|[My NRMA](https://www.mynrma.com.au/travel/trip-planner)|1.My NRMA provides a comprehensive trip planning tool that integrates various travel elements, including route mapping, accommodation booking, and activity suggestions. This all-in-one functionality simplifies the planning process, making it convenient for families to organize their trips in one place.<br/>2.The platform offers real-time updates on traffic conditions, road closures, and other relevant travel information. This feature allows families to adjust their plans dynamically, ensuring a smoother travel experience and minimizing potential disruptions during their trip.<br/>3.My NRMA has a well-designed, user-friendly interface that makes it easy for families to navigate through different planning options. This accessibility is crucial for users of all ages, ensuring that everyone in the family can contribute to the planning process without difficulty.<br/>4.The platform emphasizes safety by providing information about road conditions, safety tips, and vehicle checks. This focus on safety is particularly important for families, as it helps them prepare adequately for their journey and avoid potential hazards.<br/>5.My NRMA features local insights and tips from the NRMA community, helping families discover lesser-known attractions and activities. This local knowledge can enhance the travel experience by guiding families to unique and enjoyable destinations.|1.While My NRMA offers robust planning features, it may lack the level of personalization that families seek in a trip planning tool. Users might find the recommendations too generic and not tailored to their specific preferences or needs.<br/>2.The platform's reliance on real-time data means that users need consistent internet access to fully utilize its features. This can be a limitation for families traveling in remote areas with poor connectivity.<br/>3.With the extensive information available on My NRMA, users may experience information overload, making it challenging to sift through details to find what is most relevant for their trip.<br/>4.The platform lacks features that actively engage family members in the planning process. This might lead to reduced collaboration and decision-making among family members.<br/>5.While My NRMA emphasizes practical aspects of trip planning, it may not sufficiently prioritize the experiential side of travel, such as family bonding and shared activities.|1.Implement a highly personalized recommendation system that adapts to individual family members’ preferences, interests, and past travel experiences, ensuring more relevant suggestions.<br/>2.Consider offline functionalities that allow users to download essential information and itineraries in advance, enabling families to access their plans without needing continuous internet access.<br/>3.Incorporate intelligent filtering options and user-friendly interfaces to help families focus on the most pertinent information, enhancing their overall planning experience.<br/>4.Introduce interactive planning tools that facilitate discussions and voting on itinerary choices, enabling all family members to contribute their preferences and ideas collaboratively.<br/>5.Design the application to highlight experiential features, such as shared activities and fun suggestions, which can foster family bonding and create memorable experiences during the trip.|1.Implement a sophisticated personalization system that tailors recommendations to individual family members' preferences, interests, and past travel experiences. This will ensure that suggestions are relevant and appealing to everyone in the family.<br/>2.Develop features that allow users to download itineraries, maps, and essential information for offline access. This will cater to families traveling in remote areas with limited internet connectivity, ensuring they can access their plans anytime.<br/>3.Incorporate intelligent filtering tools that help users easily navigate the wealth of information available. By allowing families to prioritize and highlight what is most relevant for their trip, the planning process can become more streamlined and less overwhelming.<br/>4.Introduce interactive features that encourage family members to engage actively in the planning process. Tools such as shared itineraries, voting mechanisms for activities, and comment sections for discussing options will promote collaboration and inclusivity.<br/>5.Design the application to emphasize the experiential aspects of travel, such as family bonding and shared adventures. Include features that suggest activities that foster interaction and connection among family members, ensuring a memorable travel experience.<br/>6.Consider incorporating community-driven features that offer local insights and tips from other users or families. This will help families discover unique attractions and hidden gems, enriching their travel experience and making it more enjoyable.<br/>7.Include tools that provide families with important safety information, such as road conditions, emergency contacts, and vehicle maintenance tips. This emphasis on safety will help families feel more secure and prepared for their travels.|

## Research Methods
### Interviews
Here’s the detailed design insights for FamTrip
Based on Tommy’s interview (See Appendix A), "If the app can put all this in one plan, that would be good. Because then we all get something, and maybe my parents won’t only do city things."
The app needs to provide personalized route planning based on the different needs of family members. For example, parents may prefer natural landscapes and affordable dining, while children might be more interested in entertainment venues like amusement parks or zoos. The app could automatically generate a balanced itinerary that meets the preferences of all family members.

From Danny’s interview (See Appendix A), "If we could set a total budget, then the app could recommend accommodation and activities that fit within those limits while still making sure everyone’s needs are met."
The app should include a budget control feature, where users can set a total budget for the trip. It will then recommend suitable accommodations, dining options, and activities that fit within this budget while ensuring that all family members' preferences are taken into account. This will allow families to plan without the worry of overspending.

From Yun Zhou’s interview (See Appendix A), "…real-time updated road condition information is also important, as we often need to adjust the route en route."
The app should provide real-time traffic updates and route adjustment options based on current road conditions. This feature would help users avoid traffic jams or roadblocks and offer alternative routes or allow for flexible changes in the itinerary based on live data. This ensures smoother travel and avoids unnecessary delays.

Based on Tommy’s interview (See Appendix A), "My parents… they don’t understand English well, so if there is something that helps, uh, translate, it is good. Or if I can write in Chinese, and the app understands?"
The app must offer multi-language support, especially for languages like Chinese, so that all family members can use it easily. The interface should allow users to interact in their preferred language or translate content into other languages, ensuring inclusivity for family members with different language proficiencies.

From Tommy’s interview(See Appendix A) , "…for decisions, maybe it can help us choose by showing pictures. My mum likes to see pictures more than read, so if the app can show places with good photos, it will help her to decide easier." and Isabelle’s interview, "If the app can show video for kids, I think she will choose faster."
The app should focus on visual decision-making by providing rich images and short videos for attractions, accommodations, and activities. This helps users, especially those who prefer visuals over reading, to make decisions more easily. Family members like children or elders can participate in the decision process using visual content instead of text.

From Isabelle’s interview (See Appendix A), "…My sister, she watches videos on YouTube to see where she wants to go."
The app needs to include child-friendly recommendations and content, such as attractions that are enjoyable for children, like zoos or amusement parks. Additionally, the app should provide engaging images and videos targeted toward children, making it easier for them to actively participate in planning the trip.


### Observations
Observation Key findings (See Appendix B):<br/>
1.Families have diverse needs and preferences, and it is crucial for the app to consolidate these into a single, cohesive plan. This requires a balance between individual family member preferences and collective needs.<br/>
2.Users prefer personalized recommendations tailored to their specific needs rather than generic, popular attractions. The app should prioritize user-specific preferences over popularity.<br/>
3.Families value budget-friendly options and want the app to help them manage expenses by recommending suitable accommodations, dining, and activities within their set budget.<br/>
4. Real-time updates on road conditions, traffic, and weather are essential for users to make informed decisions and adjust their itineraries as needed. The app should provide this information and allow for flexible itinerary changes.<br/>
5. The app should offer multi-language support to ensure all family members can use it easily.<br/>
6.Many family tourist prefer to make decisions based on images and videos. The app should provide rich visual content to facilitate quick and informed decision-making.<br/>
7.For families with children, the app should offer child-friendly recommendations and content to engage  them during the decision-making process.<br/>
8.Emphasize the importance of a simple and easy-to-use interface. The app should avoid complexity and provide only essential options to improve the user experience.<br/>
9.The app should combine recommendations for attractions, dining, and scenic views, ensuring affordability and family-friendliness.<br/>
10.The app should be able to prioritize certain family members' special needs and provide a voting feature to help family resolve differences in opinions and make collective decisions.<br/>
11. Integrated navigation functions and safety reminders, such as real-time weather forecasts and road condition updates, are crucial for ensuring smooth and safe travel. The app should also recommend rest stops and gas stations for long trips.<br/>

### Probes
This overlaps to some extent with the conclusions we derived from the interviews, but still provides some useful insights.

Overall, through the analysis of the travel locations marked by different families, we can gain insight into varying preferences and patterns in family road trips. Some families tend to plan medium to long-distance trips, exploring more natural landscapes. Others prefer relaxed short-distance trips, focusing on local nature and leisure spots. Some families also place a higher emphasis on vacation experiences and eco-tourism.

Several useful insights:
- Route Planning: The prototype can include flexible short- and long-distance route planning features, covering facilities like gas stations, restaurants, and other services that provide travel convenience and logistical support.
- Personalized Recommendations and Diverse Needs: Based on the user’s interests and needs, the prototype can offer personalized location recommendations, such as natural landscapes, family entertainment, or adult leisure activities, ensuring that the varying needs of different family members are met.


<img src="https://github.com/user-attachments/assets/c150201c-64eb-4bce-be85-cf52a6119607" alt="First Person" width="500">

The primary travel locations marked by the family are mainly situated in Brisbane, with a particular focus on natural areas and well-known attractions, such as Kangaroo Point and South Bank Parklands. This indicates that the family’s travel planning leans toward leisure areas near the city and natural scenery. These travel destinations are mostly suitable for family members to participate together (for instance, the Lone Pine Koala Sanctuary demonstrates an interest in wildlife, making it an ideal travel activity for families and children) and are suited for relaxed activities that do not require intense physical exertion. The marking of Shell gas stations suggests that the family values the convenience of facilities and transportation in the travel area. The distribution of locations shows that the travel range is relatively short, possibly due to limited time for self-driving trips, leading the family to prefer local short-distance trips.

Design insights: In future iterations, the group’s project could incorporate a local tourism recommendation feature, especially one that aggregates various natural attractions and family-friendly activities in the area, along with nearby convenience facility recommendations (such as gas stations or parking lots near tourist spots). This would assist users in efficiently planning short-distance trips.

<img src="https://github.com/user-attachments/assets/d40826a1-70ec-4094-baea-b44fc736a8ea" alt="Second Person" width="500">

In addition to enjoying natural scenery (such as Newcastle Beach and Yengo National Park), the second recorded family also has a strong preference for adult leisure activities. For example, the McGuigan Wines Cellar Door indicates a keen interest in wine tasting, highlighting unique adult-specific needs. The travel locations range from Sydney to the Central Coast and Hunter Valley, suggesting that this family favors medium to long-distance road trips. Additionally, the marking of BP gas stations reflects their emphasis on refueling needs during longer journeys.

Design insights: In future iterations of the prototype, attention could be given to features that cater to both natural scenery and adult-oriented travel destinations, while also enhancing recommendations for convenience facilities along the travel routes.


<img src="https://github.com/user-attachments/assets/2ee19d2a-e2ff-445d-83d3-2ffe83a8f5a1" alt="Third Person" width="500">

The third recorded family shows a strong interest in nature reserves and wildlife attractions, such as Billabong Zoo, Solitary Islands Marine Park, Koala Hospital Track, and Worimi Conservation Lands. Their travel destinations also focus on several beaches and resorts, indicating their emphasis on seaside relaxation and a preference for a blend of comfort and nature.

Design insights: The family has marked locations ranging from cities to nature reserves and resorts, which suggests diverse travel needs. Therefore, the functionality of our project should include flexible customizable route options to accommodate their varied interests, from urban areas to natural reserves.

## Functionalies break down
| Functionality | Description |
|:---------|------------------|
|Multi-person Travel Plan with Preference Ranking|Users can create a travel plan for multiple family members, ranking preferences to display daily itineraries and routes based on the prioritized needs of all participants.|
|Manual Preference Sorting and Input|Users have the option to manually sort preferences and input all travel preferences, allowing for greater control over the itinerary's customization.|
|Consideration for Elders and Children|The system adapts plans to accommodate family members with special needs, such as elderly or children, modifying activities and accommodations to suit their requirements.|
|Recommended Locations and Nearby Spots Display|The app provides recommendations for attractions, and users can view nearby restaurants and other points of interest around the recommended spots.|
|Family Chat with Code-based Invitations|Users can initiate a family chat within the app and invite other family members by sharing a generated code, allowing them to join the conversation without registration.|
|Location Sharing in Family Chat|In the family chat feature, users can share their real-time locations, enabling members to track each other when they are separated during the trip.|
|Voting and Polling for Disputes|When disagreements arise over itinerary routes or scheduling, family members can vote on preferred options, with the app tallying the results to help make a collective decision.|
## Ethics
When designing a family self-driving tour application, the team incorporated the Ethics for Interaction Design framework (Loke & Matthews, 2020) and considered various ethical issues. This approach ensures that while the design meets user needs, it also respects user rights.
| Category | Risk Description | Likelihood | Severity | Impacts | Mitigation | Eventuated |
|---------:|------------------|------------|----------|---------|------------|------------|
| Data Security and Privacy |Sensitive information (location, user preferences, traffic info) could be shared without user consent.|Low|High|Privacy breaches, misuse of personal information.|- Implement strict data encryption for transmission and storage.<br/>- Comply with Privacy Act 1988 and GDPR.<br/>- Restrict sharing of personal data.|No|
| Transparency and Informed Consent |Users may not understand how their data is being used, leading to distrust or misuse.|Medium|Medium|User distrust, inadvertent data misuse, potential violation of privacy regulations.|- Provide clear terms of service and privacy policies.<br/>- Ensure transparency about data usage and recommendation algorithms.|No|
| Bias in Recommendation Features | The recommendation system may exclude certain groups, like those with accessibility needs.|Medium|High|Marginalized groups may receive unfair recommendations, leading to exclusion (e.g., the elderly or disabled).|- Regularly review the recommendation system for inclusiveness.<br/>- Ensure diverse and accessible options for all users.|No|
|Impact on Decision-Making Autonomy|The app may limit users' critical thinking and autonomy by overly relying on automated suggestions.|Medium|Medium|Users may lose autonomy in trip planning, leading to reduced decision-making capability and satisfaction with the trip.|- Ensure users have the final decision-making power.<br/>- Provide options alongside recommendations for personalized planning.|No|
|Impact on Social Relationships|The app might centralize decisions and reduce family communication during trip planning.|Low|Medium|Family members may interact less, leading to reduced collaboration and engagement, affecting social dynamics during the planning process.|- Include features like voting or wishlists to promote family collaboration.<br/>- Encourage shared decision-making and communication in the planning process.| No|

In conclusion, while the design process has effectively addressed current ethical challenges, the dynamic nature of technology and its usage in family-oriented applications calls for continuous risk monitoring and improvement. Ensuring user privacy, promoting autonomy, combating bias, and fostering social connection are not one-time goals but ongoing commitments. By integrating flexible, adaptive solutions and staying proactive about risks, FamTrip can remain a trusted and ethical tool for family road trips into the future.

## Prototypes

### Low-Fidelity Prototypes
![Description of the image](https://github.com/vvvcccttt/DECO3500/blob/main/prototype/sketch.png)

### User Test: Paper Testing for Low-Fidelity Prototypes (See Appendix F)

Here is a summary of the feedback we received from our user tests, which we have incorporated into our mid-fidelity prototype:<br/>
Here's a table that outlines the key findings from the user tests of the low-fidelity prototypes and the corresponding key changes made for the transition to the mid-fidelity prototype:<br/>
| Key Findings from User Tests | Key Changes for High-Fidelity Prototype |
|:---------|------------------|
|Unable to find the preview of the new road trip plan after creation.|**Plan Overview Generation:** After inputting all trip requirements, a daily itinerary in an overview format will be generated on the "Outline" page. This allows users to preview their trip.|
|Users could only input their requirements without seeing a detailed plan.|**Detailed Plan Access:** By clicking on the overview plan, users will be able to view all the specific details of the trip and the routes.|
|Users were unclear about the purpose of the voting feature from low-fidelity images.|**Clarification of Voting Feature:** The voting function will be clarified by explaining that it is part of the family chat feature. This makes it clear how voting is initiated within the chat.|
|Unsure how to access the voting function.|**Voting Access:** Users will initiate votes directly within the family chat, making access intuitive and integrated with chat functions.|
|Users couldn’t locate the location-sharing feature.|**Location Sharing in Family Chat:** The location-sharing feature will be added within the family chat, making it easily accessible and integrated into the same interface.|
|Users needed a dedicated page to view family members' locations.|**Clear Location Indication:** The feature will clearly show which section in the family chat allows viewing shared locations of family members.|
|On the "Recommend" page, users were unsure why “restaurant” appeared.|**Restaurant Listings Enhancement:** The restaurant listings will include star ratings and descriptions to help users understand the purpose of this section is to showcase local restaurants for consideration on future trips.|
|Unclear if restaurants were being recommended or just nearby options.|**Clarification of Recommendations:** The page will make it clear that restaurant recommendations are provided for user consideration and can be bookmarked for future use.|

### Mid-Fidelity Prototype 

![pro2](https://github.com/user-attachments/assets/bd8e6fa2-61bf-44ab-89bd-b07c1c21eb6f)

**"Road" Interface**: Displays real-time traffic information, helping users avoid entering dangerous or congested areas.

**"Outline" Interface**: Presents the overall itinerary by day, showing daily travel or sightseeing destinations in a concise format.

**"Planning" Interface**: Lists the specific daily schedule of activities.

**"Family Chat" Interface**: Allows users to communicate with different family members, share the locations of various attractions, and display the specific voting status of different members.

**"Position" Interface (1)**: Family members can view how far the shared attractions are from the family.

**"Position" Interface (2)**: Displays more detailed distance information.

**"Sign in" Interface**: The page provides "Sign in" and "Sign up" buttons, allowing people to either register or log in.

**"Homepage" Interface**: The main page users see when entering the app. This page mainly prompts users to create a family travel plan and displays options like "Place" and "Food." The boxes and buttons at the bottom correspond to the main functions of different interfaces.

**"Input" Interface**: Users input preferences on this page, including the number of people, days, travel budget, etc. The page has a "Save" button to confirm the input information. At the bottom of the interface is a "Share" button, allowing users to share with other users or family members.

**"Vote" Interface**: A page for family members to vote, where the voting items and final results are displayed in a box.

**"Recommend" Interface (1)**: The page displays recommended restaurants, providing information such as restaurant ratings, distance, and prices. Users can choose restaurants based on these recommendations.

**"Recommend" Interface (2)**: Displays images of recommended scenic spots, with a "Near" option to help users select nearby attractions.

**"Search" Interface**: Provides a search function where users can search for attractions or restaurants, and the results are displayed in list form.

**"Personal" Interface**: Users can view personal information and settings, as well as history or saved preferences.

**"Chat Manage" Interface**: Manages different conversations and groups in family chats, helping users view and manage communication information between family members.

## Stand-up one
**Project Progress:**

* We provided updates on our individual contributions and collectively reviewed the current progress.
* Summarized findings from various research methods (interviews, probes, observation) were discussed, illustrating how these contribute to our insights and design decisions.

**Feedback from Tutor:**

* **Family Chat Feature:** The tutor questioned the necessity of the family chat feature, noting that face-to-face communication is typically sufficient for families traveling together. The suggestion was to reconsider the utility of this feature if all interactions are happening in person.
* **Creating Family Road Plans:** It was pointed out that typically, one person gathers opinions and then discusses them to reach a consensus, making it unnecessary for each family member to input preferences individually. This could lead to redundant account creation.
* **Voting Function:** The existing voting function was deemed unnecessary as family members can discuss and modify plans directly when together, without the need for formal voting mechanisms.
* **Consistency in Prototype Descriptions:** There was inconsistency in how team members described the prototypes, indicating a varying understanding of the project’s functionalities. This needs to be unified to ensure all team members have the same understanding.

**Action Items for Moving Forward:**
1. **Revise the Family Road Plan Creation:**
* Simplify the process so only one user needs to operate the feature, collecting and entering preferences on behalf of other family members. This change will prevent the need for multiple accounts per family.
2. **Redefine the Purpose of Family Chat and Voting Features:**
* Make these features more practical and directly relevant to the users’ needs rather than including them just for the sake of having additional functionalities.
3. **Enhance Team Collaboration on Prototypes:**
* Ensure that all team members are involved in the creation and understanding of prototypes. Detailed discussions and reviews should be conducted post-completion to confirm everyone can articulate the functionalities represented in each part of the prototype accurately.
4. **Redevelop User Stories:**
* Create a persona based on real-life data rather than fictional characters to improve the relevance and authenticity of our user scenarios. This involves collecting real user information to refine the user background and needs.

**Next Steps:**
* Implement the changes discussed during the meeting and prepare for a follow-up session to review the adjustments to the family road plan and communication features.
* Schedule another round of user testing with the revised prototype to validate changes and ensure usability improvements are effective.
By addressing these action items, we aim to refine our project approach and develop a more user-centric application that aligns closely with the actual needs and behaviors of family groups during travel planning.

### User Test: Paper Testing for Mid-Fidelity Prototypes (See Appendix C)

Here is a summary of the feedback we received from our user tests, which we have incorporated into our high-fidelity prototype:<br/>
Here's a table that outlines the key findings from the user tests of the mid-fidelity prototype and the corresponding key changes made for the transition to the high-fidelity prototype:<br/>
| Key Findings from User Tests | Key Changes for High-Fidelity Prototype |
|:---------|------------------|
|1. Confusion on destination-based plans|Introduced a clear prompt to select a destination at the start of the planning process.|
|2. Uncertainty on how to input preferences|Replaced text input fields with selectable options to simplify preference input and reduce errors.|
|3. Difficulty with the prioritization of preferences|Implemented an intuitive priority-ranking system that is easier to use and understand.|
|4. Misinterpretation of the recommended attractions page|Added distinct visual elements and clearer explanations to differentiate it from navigation pages.|
|5. Unclear purpose of text boxes on the main page|Redesigned text boxes to display relevant content clearly linked to trip planning features.|
|6. Questions about the necessity of family chat and voting functions|Revised the family chat feature to highlight its role in collaborative planning and ensured the voting function has a clear impact on decision-making processes.|

### High Fidelity Prototypes 
![Description of the image](https://github.com/vvvcccttt/DECO3500/blob/main/prototype/Picture1.png)

**1."Login(Welcome)" interface**:

Users can choose to click the "Login" or "Join" button, depending on whether they want to log in or join an existing plan.
At the bottom, the "Let’s Sign up" is a prompt text, which, when clicked, guides users to the "Sign up" screen for registration.

**2."Login" interface**:

This is the login interface where users enter their email/phone number and password in the provided rectangles to log in.
The "Enter" button is used to submit the login information.
The "Other" button provides other login options, such as logging in via a Google account or other third-party platforms.

**3."Join" interface**:

This interface is for joining an existing travel plan. Users can input a specific link and safe password into the two rectangles to join an existing travel plan directed by the link.
The "Join Now" button is used to submit and join the plan.

**4."Sign up" interface**:

Sign up 1: Users can enter their username, password, email, and phone number in different rectangles, then click the "Create Account" button to submit and create a new account.

Sign up 2: Newly registered users need to enter information about countries they have visited, which helps the app recommend relevant travel destinations. The "Complete" button is used to submit and finish registration. If users prefer not to provide country information, they can click the "Skip" button to bypass this step and complete the registration.

**5."Slogan" interface**:

This promotional page appears after login or registration. A slogan, "Create your family trip plan!" is displayed at the top of the screen, and at the bottom, there is a sliding "Go" button. Sliding the button leads the user to the app's main interface.

![Description of the image](https://github.com/vvvcccttt/DECO3500/blob/main/prototype/Picture2.png)

**1."Input1" Interface**:

Users need to input the countries and cities they want to visit in different fields. This helps the app provide personalized recommendations for routes or activities. By clicking the "+" button next to the fields, users can add multiple countries and cities.

**2."Input2" Interface**: 

In this interface, users can set their travel preferences. 
At the top of the interface, users can input travel dates and the number of people. Additionally, users can input or select the travel budget, accommodation preferences, family members' dietary types, and travel destinations in the corresponding rectangles below. 
Clicking the "?" button in the "Price" field will navigate to the "Tips" interface. 
Selecting the "Room" field will help you navigate to the input room interface. 
Selecting the "Food" field will help you navigate to the input food interface. 
Selecting the "Place" field will navigate to the input place interface. Clicking the "Next" button at the bottom of the interface will help you navigate to the input example interface.

**3."Tips" Interface**:

This interface will recommend prices to the user. (Showing the region where the selected destination belongs and the average daily costs in that region.)

**4."Input Room/Food/Place" Interface**:

Room: Users can choose the type of accommodation (such as RV Camping or Hotel) and the location of the accommodation (e.g., City Center or close to Nature).
Food: Users can choose the type of restaurant (e.g., Fast food) and dietary preferences (e.g., gluten-free) on this page.
Place: Users can select their preferred types of attractions, activities, and preferred regions in this interface.

**5."Input Example" Interface**: 

Users can input numbers in the number fields on the right side of the interface to rank the priorities of different members. At the bottom of the page, the "Kid" and "Old" buttons represent automated rankings for child-friendly and senior-friendly options, respectively. Users can choose to rank by a single category or activate both buttons to consider both children and seniors. Once the ranking is complete, users can click the "Create" button to save their choices and navigate to the "Outline" interface. If users do not wish to rank, they can skip this step by clicking the "Skip" button at the bottom of the interface.

**6."Outline" Interface**: 

This interface provides an overview of the trip plan, displaying the daily activities and attractions in the form of cards. By clicking on different "Day" options on the left side of the interface, users can view the activities and attractions for each day. Clicking on a card will take the user to the "Plan Home" interface.

**7."Plan Home" Interface**: 

This interface shows detailed schedule information, including specific time arrangements for visiting different attractions each day and the distances between them. By clicking the "<>" buttons, users can view the detailed schedule for different days. There is a navigation bar at the bottom of the interface, with buttons for accessing different pages. The first "clock button" represents the current interface, the second "map button" represents the "Road" interface, and the third "chat bubble button" represents the "Chat Manage" interface. Clicking the "Preview" button at the bottom right corner will return the user to the "Outline" interface.

![Description of the image](https://github.com/vvvcccttt/DECO3500/blob/main/prototype/Picture3.png)

**1."Road" Interface**:

This interface displays the map's navigation function. At the top of the interface, there is a search bar where users can enter the name of an attraction to navigate to. The system will provide the most suitable route for the user. Below the search bar, there are two buttons: clicking the left "Food" button will navigate to the "Recommend" interface, and clicking the right "Scenery" button will navigate to the "Place Recommend" interface.

**2." Recommend" Interface**:

This interface mainly recommends restaurants near the travel destination, showing the distance between the restaurant and the user's current location, as well as the average price range. The number in the upper left corner of the interface represents the restaurant's current overall rating. At the bottom of the interface, different users' reviews of the restaurant are displayed. Users can click the "heart button" at the bottom right to save their favorite restaurants. Below the "heart button" is a "comment button," which users can click to write their own reviews of the restaurant.

**3."Place Recommend" Interface**: 

This interface displays nearby recommended attractions as a supplement to the family travel plan. After visiting some planned attractions, if time permits, users can explore nearby sights. In this interface, users can click the "heart button" to save their favorite attractions. The lower half of the interface provides information about nearby attractions, with a "navigation button" on the right side of each description for easy navigation.

![Description of the image](https://github.com/vvvcccttt/DECO3500/blob/main/prototype/Picture4.png)

**1."Chat Manage" Interface**: 

This interface manages different conversations and groups within the family chat, helping users view and manage communication between family members. Clicking on a conversation will take the user to the "Family Chat" interface.

**2." Family Chat 1" Interface**: 

At the bottom of this interface, users can type and send messages in the chat box.

**3."Family Chat 2" Interface**: 

Clicking the "+" button will display the options for a "Vote" button, a "Position" button, and a "Call" button. Clicking the "Vote" button will navigate to the "Vote" interface.

**4."Vote" Interface**: 

Users can input details about the plan in the rectangles provided. Clicking the "+" button allows users to add more attractions and voting options. After clicking the "Create Vote" button, the voting information will be shared in the family group chat.

**5."Family Chat 3" Interface**:

This interface displays the voting content that users have shared.

**6."Family Chat 4" Interface**:

This interface shows the final results after the voting has been completed. The "Decision" box displays the final vote result, marked with a checkmark, indicating the family's decision on the attraction to visit the next day.

**7."Family Chat 5" Interface**:

This interface displays the vote count for different attractions.

**8."Position" Interface**:

This interface shows the distance between the user and family members, making it easier for the user to keep track of their family’s locations and reunite or offer help when necessary.


## Stand-up two
### **Project State Prior to Stand-up 2:**

The team completed the development of a basic front-end webpage, reflecting the feedback and learnings from previous user tests (mid-fidelity stage).
High-fidelity designs were produced based on the mid-fidelity feedback, focusing on user experience enhancements.
Relevant documentation on user tests was updated and recorded in the project's WIKI.
**Tasks Accomplished by Team Members:**

* Front-End Developers (3 members): Each member was responsible for different components of the front-end design and implementation. This included layout design, interactive elements, and integration of user inputs.
* High-Fidelity Design: One member was responsible for creating high-fidelity mockups and annotating them to ensure alignment with the user requirements.
* Documentation and Support: One team member handled documentation, recording the process and updates on the WIKI. This member also supported the high-fidelity designer and ensured that the user tests were conducted and recorded accurately.

### **Feedback from the Tutor during Stand-up 2:**

1. **Price Preference Adjustment:**

* **Feedback:** The current system requires users to input their preferred spending amount for a family trip, which could be restrictive. Different cities and countries have varying cost levels, which might lead to unrealistic plans if users input low amounts for high-cost destinations.
* **Action:** Add an informational prompt that advises users on the average cost of living for their selected destination, guiding them to input a reasonable budget for the trip.<br/>

2. **Multi-Country and Multi-City Travel Option:**

* **Feedback:** The app should allow families to select multiple countries and cities for their trip, as some families might prefer to visit multiple destinations.
* **Action:** Modify the plan creation feature to accommodate trips that span multiple cities and countries, enabling greater flexibility in travel planning.<br/>

3. **Kid and Old Age Ranges:**

* **Feedback:** The current "Kid" and "Old" categories are too vague. There is no clear age boundary, leading to confusion about what age ranges constitute "kid" or "old."
* **Action:** Define and implement specific age ranges for the "Kid" and "Old" categories (e.g., 6-14 for "Kid" and 60+ for "Old"). This will provide clearer functionality and prevent misinterpretation by users.<br/>

4. **Time Management in Presentation:**

* **Feedback:** The team did not manage time effectively during the stand-up, failing to cover all the planned features (e.g., Family Chat, Voting, and Share Location).
* **Action:** For the next Tradeshow, the team must practice and refine their presentation timing to ensure all features are covered. Greater focus on time management and concise communication will be key to a successful presentation.<br/>

### **Next Steps:**

* **Implement Feedback:** Begin incorporating tutor feedback into the app's next development stage, particularly focusing on the adjustments to price preferences, multi-country/city planning, and clearly defining age ranges for users.
* **Refine Presentation Skills:** Prepare for the upcoming Tradeshow by ensuring time is properly allocated for each feature in the presentation, with a practice session to avoid going overtime.
* **Further User Testing:** Conduct additional high-fidelity user tests to ensure the feedback is adequately addressed and new features are functioning as expected.

[Refer to the user evaluation details](https://github.com/vvvcccttt/DECO3500/wiki/%22FamTrip%22-Design-Process#user-test-paper-testing-for-mid-fidelity-prototypes-see-appendix-c)

Regarding high-fidelity prototypes, the team presented four parts of the prototype. 

Part A of the prototype consists of the "Login (Welcome)" interface, "Login" interface, "Join" interface, "Sign up" interface, and "Slogan" interface. Part A mainly focuses on functions such as login methods, registration information, or joining existing travel plans. 

Part B of the prototype includes the "Input1" interface, "Input2" interface, "Input Room/Food/Place" interface, "Input example" interface, "Outline" interface, and "Plan Home". Part B is primarily about the user's itinerary setting interface. The system will create personalized travel plans for the user based on the destination and travel preferences entered (budget, accommodation style, etc.).

Part C mainly consists of the "Chat Manage" interface, "Family Chat 1" interface, "Family Chat 2" interface, "Vote" interface, "Family Chat 3" interface, "Family Chat 4" interface, and "Position" interface. Family members can use chat, voting, and other functions to jointly develop or adjust travel plans, and can communicate and check locations at any time.

Part D mainly includes the "Road" interface, "Recommend" interface, and "Place Recommend" interface. Users can use the system to help navigate to attractions and can get recommendations for nearby restaurants and attractions based on location and navigation information (if users have extra time, they can visit additional attractions based on the system's recommendations).

[Refer to Part A high-fidelity prototype](https://github.com/vvvcccttt/DECO3500/blob/main/prototype/Picture1.png)

[Refer to Part B high-fidelity prototype](https://github.com/vvvcccttt/DECO3500/blob/main/prototype/Picture2.png)

[Refer to Part C high-fidelity prototype](https://github.com/vvvcccttt/DECO3500/blob/main/prototype/Picture4.png)

[Refer to Part D high-fidelity prototype](https://github.com/vvvcccttt/DECO3500/blob/main/prototype/Picture3.png)

### User Test: User Testing for High-Fidelity Prototypes (See Appendix G)

Here is a summary of the feedback we received from our high-fidelity prototypes user tests, which we will plan for our future project:<br/>
Here's a table that outlines the key findings from the user tests of the high-fidelity prototypes and the key future changes may make for the transition to our future work:<br/>
| Key Findings from User Tests | Key Future Changes for High-Fidelity Prototype |
|:---------|------------------|
|Sign-in page: Users did not understand the "Join" section, particularly how to generate the safe password and invitation link.|- **Explanation of Safe Password and Invitation Link:** Add a clear explanation for how the safe password and invitation link are generated.<br/> - **Generate Invitation Link and Safe Password in Family Chat:** Enable users to generate these within the family chat.|
|Welcome page: Users did not understand the "+" icon below the text box, and felt it should be positioned differently.|- Move "+" Icon to Right Side or Inside Text Box: Adjust the placement of the "+" icon to either the right side of the text box or incorporate it directly within the input field.|
|User priority sorting: Users didn’t understand the numeric input was for sorting priority and thought it was just an order number.|- **Label the Priority Field with "Tier":** Add a "tier" label to clarify that the numeric input adjusts the user’s priority.<br/> - **Simple Instruction for Priority Sorting:** Include a brief instruction explaining that adjusting the number changes the priority.|
|Outline page: Users did not understand the large images and didn’t realize they represented the daily itinerary of places to visit/eat.|- **Add Time Stamps to Outline Page:** Insert time nodes to give context that this page represents the overall itinerary overview, showing the sequence of daily activities.|
|Detailed plan: Users found the plan details too sparse and didn’t know what activities were planned for specific locations.|- **Add Activity Descriptions to Detailed Plan:** Include specific activities (e.g., shopping, dining, resting) for each location to give more clarity about the plan’s purpose at each stop.|
|Recommendation page: Users were confused about how recommended attractions were chosen.|- **Add Title and Subtitle for Recommendations:** Include a heading like "Carefully Selected Recommendations for Your Next Trip" to clarify how the suggestions are generated and their purpose.|
|Family chat voting: Users didn’t understand the impact of voting and questioned why one person couldn’t simply collect suggestions and modify the plan.|- **Limit Voting to Host or Plan Creator:** Adjust the voting system so that only the host or plan creator can initiate votes.<br/> - **Show Plan Preview After Voting:** After a vote, show a new plan preview, asking users to confirm the changes before generating the final plan.|

## **Conclusion**
As we move forward with our project, one of the key improvements we plan to introduce is the voice input feature. This will provide users with an easier, hands-free method for interacting with the app, making it more accessible and user-friendly, especially for family members who may prefer speaking over typing. The voice input will allow users to set preferences, search for destinations, and initiate actions, such as voting, more efficiently, improving the overall user experience.

In reflecting on the changes we need to implement, we recognize the importance of addressing several key areas:

* Improving clarity and feedback: Ensuring users receive immediate visual confirmation after key actions, such as trip creation, voting, or preference adjustments, will enhance navigation and usability.
* Refining the user interface: Adjustments like repositioning icons, adding clear labels (e.g., "Tier" for priority sorting), and enhancing the recommendation page with more context will make the app more intuitive.
* Enhancing personalization: Providing clearer explanations for generated content, such as attraction recommendations, will help users feel more connected to the app's suggestions.
* Simplifying decision-making: Reducing complexity in family voting by limiting it to the trip organizer and offering a plan preview after voting will streamline the collaborative process and ensure clarity.<br/>
With these planned changes and improvements, we aim to create a more intuitive, efficient, and user-friendly app that caters to the diverse needs of families planning road trips. The introduction of new features, such as voice input, will be crucial in making the app accessible and enjoyable for all users.

## Appendix 

###  Appendix A

Interview record:
First interviewee -- Tommy

**Question 1: How does your family manage different opinions during a road trip?**

Hmm… yes, in my family… how to say, uh, we don’t talk about plan so much. My parents just choose most things, and I follow them. Like, last time, we went from Brisbane to Sydney, and, um, my mum — she loves, uh, big cities, like, with shopping malls. So, she plan for us to stay in Sydney for three days. But me… uh, I want more nature, maybe beach or mountain? It was hard for me to say this because, uh, in my culture, it’s not normal to tell parents they are wrong. You know? So… we go shopping. A lot.
I think maybe it would be better if we, uh, use app? Because then I can show her some ideas without… uh… speaking too directly. Maybe she will like it better if she sees the options?

**Question 2: How do you think a planning app could improve your family’s road trip experience?**

I think, um, the app will help because, for us, we don’t plan together. But if the app can show activities for all of us, it’s, uh, easier to choose, I think. Like, my dad — he is very simple, he doesn’t care so much, but he likes cheap things. Maybe the app can show him, uh, cheap places to eat or stay. And for my mum, maybe some, uh, shopping centers or restaurants. Then I can find nature spots… like, uh, beach or park.
If the app can put all this in one plan, that would be good. Because then we all get something, and maybe my parents won’t only do city things.

**Question 3: What kind of problems did you have in past family road trips?**

Oh… problem, yes. Many problems! Last time, when we drive to Sydney, uh, we have no idea about the places. My dad, he drives for hours but doesn’t know where to stop. Like, we missed a good place to eat because, uh, we didn’t search before. I try to use Google Maps, but my English is not so good… so, I, uh, couldn’t understand reviews or details. We just end up eating at random places, not so good.
Also, I feel bored sometimes because, uh, we just go shopping, but nothing for me. If I say something, my mum thinks I don’t appreciate, so it’s… uh, awkward. If there was, like, an app to show places near us, maybe I can show them in a way that doesn’t make her upset.

**Question 4: How could social technology be useful for your family in planning?**

Hmm, social… like, we don’t really use much technology together. Maybe in China, we have, uh, WeChat. I think if we use app here, maybe something similar? Like, WeChat group where we talk about the plan, maybe send links to places. My parents… they don’t understand English well, so if there is something that helps, uh, translate, it is good. Or if I can write in Chinese, and the app understands?
Also, for decisions, maybe it can help us choose by showing pictures. My mum likes to see pictures more than read, so if the app can show places with good photo, it will help her to decide easier.

**Question 5: What do you think is the hardest part of building an app for family road trips?**

Hmm… I think maybe the hardest thing is, uh, making it simple? For me, I don’t like too many options because it’s hard to understand in English. If the app is too complicated, my family won’t use it. So, it needs to be simple, easy for everyone, with, uh, pictures and maybe short text.
Also, to balance everyone’s ideas is difficult. Because, like I said, my mum and I want very different things. The app needs to find a way that, um, helps us all, but not make anyone feel, uh, unhappy or left out.

Second interviewee -- Danny

**Question 1: How do you handle differing preferences in your family when planning a road trip?**

Well, yeah, this is where it gets tricky, hey? So, in my family, it’s always a bit of a balancing act. My dad is super into nature stuff — like, he’ll want to camp near a national park or go hiking. Meanwhile, my mum prefers a nice, cozy hotel and good food, like she’s looking for somewhere with a fancy breakfast included, you know? Then there’s my younger brother who’s all about adventure, like he’ll want to hit up some extreme sports or water activities. Me and my older sister? We just wanna chill, maybe go to some cool cafes or art galleries.
To handle that, we usually start by each putting in our non-negotiables, like one thing we have to do. Then we try to compromise around that, and sometimes, I won’t lie, it’s a bit of give and take. There’s definitely some grumbling, but having those key things makes the trip more bearable for everyone. It's kinda like a mini-negotiation, but we make it work.

**Question 2: How would a trip planning app help in these situations?**

Honestly, an app could be a lifesaver! If it could take all our preferences and automatically suggest itineraries that balance things out, that would be amazing. Like, imagine if it could weigh everyone's must-haves and then figure out the best days for us to hit up a hiking trail in the morning for Dad and find a good cafe for me and my sis by lunch. Maybe even throw in some flexibility — you know, like, suggest some backup plans in case the weather turns bad or something.
The app could even add budgeting tools — ‘cause, let’s be real, one of the biggest arguments we have is about how much we’re spending. If we could set a total budget, then the app could recommend accommodation and activities that fit within those limits while still making sure everyone’s needs are met. Like, it might say, "Okay, you’ve saved some money by staying in a cabin for two nights, so you can splurge on a nicer hotel later in the trip." That would be so helpful for keeping everyone happy, without blowing the budget.

**Question 3: What’s the biggest challenge you’ve faced during a family road trip?**

Hmm, I’d say the biggest challenge is probably just managing expectations. For example, we did this road trip down to the Great Ocean Road last year. I thought we’d all agreed that we’d be doing a lot of sightseeing and spending time at beaches, but my dad had other plans and wanted to go inland to some hiking spots. My sister wasn’t too thrilled because she hates bugs, and my brother was annoyed that there wasn’t enough "action" — like no jet skiing or anything like that. So yeah, things got a bit tense because everyone’s idea of fun was totally different.
If we had a better way of planning, like using an app that could suggest activities and break the day down into a schedule where everyone gets a bit of what they want, it would have saved us some headaches. We eventually compromised, but it was more stressful than it needed to be. I feel like tech could’ve helped us avoid those arguments by making sure everyone knew what to expect and what the plan was from the get-go.

**Question 4: How would social technology play a role in this?**

I think social technology could be super handy, especially for keeping everyone connected and involved in the planning process. Like, if we could all use an app that allowed us to vote on certain activities or places to stay — maybe even comment on suggestions before the trip starts — that would make everyone feel like they’ve got a say. It would be less of, "Oh, Mum decided this, and I don’t want to go," and more like, "Okay, I see why we’re doing this because we all kinda agreed on it."
Even during the trip, having a group chat feature within the app would be cool. You could keep the communication going, share location updates, or remind people of upcoming activities. My family isn’t the best at sticking to plans (we’ve definitely missed a few activities because someone was late getting out of bed), so having that level of organization would be a game-changer.

**Question 5: What do you think would be the most difficult aspect of designing this app?**

Man, the hardest part would probably be getting the app to handle all the different preferences without overwhelming the user. Like, if you have a family with four or five people all wanting different things, how do you make the process smooth and easy to understand? You don’t want people to feel like they’re just filling out endless surveys or getting bogged down in too many options.
Another tough part would be making sure the app can balance things in a way that feels fair. If the app just kept recommending stuff for the same person all the time, the rest of the family might feel left out. So, I think figuring out the algorithm to distribute activities evenly and finding ways to prioritize based on the whole family’s preferences would be key. Maybe there’s even some AI involved to learn what each person likes as the trip goes on, so it keeps adapting to the group’s vibe

Third Interviewee: Isabelle

**Question 1: "How does your family decide on the road trip plans?"**

Uh… we talk a lot. My parents, they like to ask me and my sister what we want. Like, for example, last trip we went to Gold Coast. My sister wanted to go to, uh, amusement park. I wanted more quiet place, maybe near beach, right? So, we talk and, uh, compromise. We went to amusement park first, then spent rest of time at beach. It’s… uh, like that. We try to make everyone happy.

**Question 2: Do you think an app could help your family plan trips better?"**

Maybe… it can help, yes. I think if the app can, uh, show options for everyone, then it’s easier to decide. Like, for my sister, it can show places fun for kids. And for me, uh, maybe quiet places, relaxing. My parents, they like places with food. If the app can show all this, then we choose faster. Less talking, more planning.

**Question 3: What’s the most difficult part about planning trips with a younger sibling?**

Uh… she’s picky. Always wants something fun. Like, when we travel, she complains if we go somewhere boring for kids. Also, she can’t wait too long… gets bored in car. So, it’s hard to find places that make her happy but also… not too noisy for me. It’s difficult because we need to make her enjoy first, then think about us.
Follow-up: How do you make sure your sister enjoys the trip without ruining it for you?
Hmm… usually, we give her first choice. Like, if she wants to go to amusement park or, uh, zoo, we go there first. Then, after she is happy, I can choose something for me. It’s about timing… if she gets tired, she won’t complain anymore. Then, I can relax. So, if the app can, uh, plan that kind of balance, it’s good.

**Question 4: How does your family use technology when planning trips?**

We use phones a lot. My dad likes to, uh, search on Chinese apps, like Ctrip, for hotels and stuff. But for places to go, we usually just use Google. My sister, she watches videos on YouTube to see where she wants to go. If the app can show video for kids, I think she will choose faster. Also, if we can all, like, vote in the app, maybe easier for decisions.
Follow-up: Do you think voting in the app would help your family make decisions quicker?
Yes, I think so. If we vote, uh, we don’t need to talk so much. Like, we can just choose and see result. If everyone sees that most people like one thing, then… it’s decided. My sister, she likes to feel, uh, important, so if she can vote, she will be happy too.

**Question 5: What do you think would be the hardest part of making this app work for families like yours?**

I think… the hardest part is, uh, keeping it simple. My family doesn’t like too much options. We want it easy to use, like just show what we need and nothing extra. If too many choices, we get confused and, uh, take too long. Also, it needs to work for kids, like easy to see pictures, maybe videos. For adults, we need more, uh, details. Balancing both is hard.

Fourth interviewee -- Na Ma

**Question 1: How do family members divide travel tasks?**

When we were on road trips, I would take turns driving with my dad, and each would drive about 3-4 hours a day. The mother is usually responsible for preparing some snacks for the road and finding information about meals and accommodation along the way. I also help plan the route and find some information about the attractions, because my parents are not so good at social media, so I have to help her.

**Question 2: What travel preferences do your family members have? How to balance the needs of each family member?**

The most valued factors in our family are the scenery and dining options along the way. My father pays special attention to food, he likes to try the local special food, my mother is more economical. She watches her budget and wants to find good value for money on meals and accommodation. Personally, I prefer outdoor landscapes, so we often choose some routes with natural scenery.
We don't usually have differences in our family, because we are all for each other's sake. In our family, we respect everyone's opinion. For example, although my mother is more economical, if she really needs to spend money to experience good food, she will do so. You know, the view, everybody liked it.
 
**Question 3: What tools do you use to help you plan your route？**

I used GaoDemap to plan my route, Meituan Dianping to check out food, and Ctrip and Flying Pig to check out hotels. We also use the little red book to read other people's shared travel plans.

**Question 4: What do you think are the shortcomings of existing self-driving travel tools?**

Sometimes existing planning tools come up with recommendations that aren't quite right for our families, such as overly popular attractions or expensive dining options. And they don't do a good enough job of integrating multiple needs (budget, diet, landscape).

**Question 5: If you had a planning tool specifically designed for family road trips, what features would you want it to have?**

I hope it can better combine the needs of our families and provide personalized route recommendations, such as recommending some special food places, cost-effective accommodation, and scenic spots suitable for rest. It is also hoped that it can update road conditions in real time to help us avoid traffic jams and dangerous roads.
 
Fifth interviewee -- Yun Zhou

**Question 1: How do family members divide travel tasks?**

On this road trip, my husband and I will take turns driving. My brother will look up the local food because he is interested in eating. My brother is a fun-loving person, so he is mainly responsible for finding some fun places. I was responsible for the overall route planning and coordinating everyone's opinions. I would take my two nephews out, and although they were young, they would suggest places they wanted to go, and we would try to accommodate them.

**Question 2: What travel preferences do your family members have? How to balance the needs of each family member**

We focus on dining and entertainment options along the way. Kids love to have fun, so we'll prioritize some fun attractions, while also making sure to eat well and stay comfortable. In addition, we do not want the schedule to be too intense and have more rest time.

 
My husband doesn't care too much about traveling, basically anything, my brother likes to find some interesting places, my brother and I will discuss the route together. The nephews sometimes come up with ideas, but on the whole they are obedient and we try to arrange activities that interest them.

**Question 3: What tools do you use to help you plan your route？**

I will read the travel tips shared by others in the little Red Book. The above sharing is very complete, including eating, drinking and fun.

**Question 4: What do you think are the shortcomings of existing self-driving travel tools?**

Sometimes the restaurants and attractions recommended by the tool are more commercial, such as the recommended attractions on Meituan, and are not the kind of experience we really want. There is also a lack of flexibility in itinerary planning, especially when we need to temporarily change the route or adjust the itinerary. We change routes like that all the time

**Question 5: If you had a planning tool specifically designed for family road trips, what features would you want it to have?**

I hope the tool will provide more personalized recommendations, such as family-friendly attractions, cost-effective dining and accommodation options. In addition, real-time updated road condition information is also important, as we often need to adjust the route en route. Also, it can help us balance the trip better and not make everyone feel too tired.
 
Sixth  interviewee -- Hui Liao

**Question 1：Can you describe your most recent road trip experience with your family?**

Our most recent road trip was between Sydney and Brisbane. This is a classic road trip route, and it took us about a day, with three refueling stops and an overnight stay at a motel. We usually plan the route before departure, but we don’t always stick to a strict schedule for visiting attractions. We avoid making it feel like a work task, so sometimes we decide to stay longer at a spot if it catches our interest.

**Question 2：What factors do you consider when planning a route?**

We usually consider traffic conditions, travel time, and the attractions along the way. Sometimes we check social media to see if there are any recommended restaurants or popular spots nearby. Additionally, it’s crucial to have enough gas stations and rest areas along the route, as long driving hours can make me very tired, and the car also needs refueling.
 
**Question 3：Do you use any route planning tools?**

I’m not sure if Google Maps counts as a route planning tool, but we frequently use it for planning our routes. However, it sometimes has issues, like estimating a shorter driving time than what we actually experience. Therefore, we use Google Maps as a reference and often allocate extra time for driving.
 
**Question 4：Would you prefer a shorter route or one with better attractions when planning a route? Why?**

It depends on the situation. If we have enough vacation time, my wife and I would consider taking a route with better attractions. However, if there are unexpected events or if time is tight, we would prioritize a shorter route.
 
**Question 5：What concerns do you have during a road trip, and how do you try to address them?**

Our biggest concern during a road trip is encountering a traffic accident ahead, which could cause a significant delay due to road congestion. If the congestion is prolonged, we might have to stay at a rest area for an extended period. This waiting period can be very boring, and I usually try to pass the time by reading news on my phone. Besides that, I’m not sure of any good ways to deal with the boredom caused by traffic jams. Additionally, since many routes are unfamiliar to us, I occasionally take a wrong turn while following Google Maps. When I realize I’m on the wrong route, I have to turn back and start over.
 
**Question 6：How do you allocate driving time during a road trip?**
 
My wife is currently learning to drive, so on previous road trips, I was mainly responsible for driving. I look for nearby rest areas when I start to feel tired. I tend to get more fatigued in the afternoon and during nighttime driving.
 
Thank you for your cooperation.


Seventh  interviewee -- Weiqing Zhang

**Question 1：Can you describe your most recent road trip experience with your family?**

 Our most recent road trip was to Mount Hua. We started from Fujian, China, and traveled through many highways and rural roads. The scenery along the way was stunning, and we could clearly feel the impact of different climates on various regions in China. As we moved towards areas with less rainfall, the vegetation noticeably decreased. We stayed in the Tongguan area for a day and visited the classic ancient city ruins.
 
**Question 2：What factors do you consider when planning a road trip route?**

 The first thing we consider is traffic conditions, as some tourist spots in China can be quite congested during holidays. Additionally, I prefer historical buildings with cultural significance, while my children are more interested in natural scenery, so I have to balance these factors when planning the route.
 
**Question 3：Do you use any route planning tools? If so, how do you find them?**
 I use Amap for route planning, which is essentially the Chinese equivalent of Google Maps. I find it quite useful; it helps us plan routes and shows current traffic conditions. The only downside is that sometimes we struggle to find parking spots.
 
**Question 4：What concerns do you have during a road trip, and how do you try to address them?**

 My main concerns are road safety and weather conditions, especially in the case of heavy rain or fog, which can affect our safety, particularly in mountainous areas. Therefore, I check the weather forecast in advance, although it’s not always accurate.
 
**Question 5：Have you ever changed your route on the road? What was the reason?**
 
Yes, when we were leaving Sanming City in Fujian, we noticed a local tea academy and decided to visit it spontaneously. We ended up enjoying an excellent tea performance and even bought some pomelo tea to take home.
 
**Question 6：How do you allocate driving time during a road trip?**
 
My wife and I usually switch places every two hours, taking turns driving so that everyone gets a chance to rest. We also sometimes plan short trips to places of interest along the way.
 
Thank you for your answers.
 

Eight  interviewee -- He Zong

**Question 1：Please take some time to answer the following questions. Are you ready? Yes.Do you like traveling?**

Yes. I like traveling. Traveling can relax my self and broadens my horizons.

**Question 2：How often do you travelling?**

Around four to five times a year.

**Question 3:Do you like traveling with your family?**

Yes. I think my parents work very hard and I wish I could travel with them more often to make them relax. I also want to spend more time to accompanying my parents.

**Question 4:How do the family members divide the traveling tasks?**

My parents take turns driving. My brother I am responsible for planning the trip, while my brother handles the booking.

**Question 5:What apps or websites would you consider using to help you build your plan?**

I often use "Xiaohongshu" and “meituan”. “xiaohongshu” is an app which sharing the comment and sharing the travel plan from user. “meituan” has the same function and it can buy tickets online.


**Question 6:What travel preferences do your family members have? How to balance the needs of each family member?**

My parents prefer to enjoy natural scenery and engage in leisurely activities like visiting parks. On the other hand, my brother and I are inclined towards amusement parks with thrilling rides and entertainment facilities.

**Question 7:How do you plan your family's travel plans? What factors do you take into consideration?**

When I make a plan, I need to consider everyone's interests and needs, such as the balance of natural beauty and exciting activities. At the same time, I will make sure to create a detailed plan and book the accommodations and transportation for a enjoyable trip.

**Question 8:For those planning a family road trip, do you have any special tips or apps or tools you recommend?**

The most important thing about traveling is to have fun, and the main reason for a family trip is to be able to spend more time with your family. Don't damage the mood of the trip by arguing, and don't hurt your family's feelings.

Thank you for participating in this interview, have a nice day.

Nine interviewee – XueYi

**Question: 1. Have you ever traveled as a family? If so, how often?**

Yes, at least once a year

**Question 2: How do the family members divide the traveling tasks?**

My wife and I take turns driving. The kids are usually just ready to play before they go out for snacks

**Question 3: What are your family members' travel preferences?**

My wife and I prefer to walk around the parks and see the nature, the kids prefer to go to places with lots of rides or go to the zoo

**Question 4: How do you usually make decisions before a family self-drive trip? Is there any solution in case of disagreement in the family?**

Going to a different place every year, family opinion minority follows majority

**Question 5. If there is an APP on the market that can help you plan some problems of family self-driving trip, what problems of the trip do you hope this APP can solve?**

Transportation and daily consumption. If you plan transportation, you mainly hope to solve the problem of road congestion, and if you spend money, you hope that you can check the charges of some scenic spots or parking spaces in advance.
 
Ten interviewee – XiaoLin

**Question 1. Have you ever traveled as a family? If so, how often?**

Yes. I go around Zhengzhou about once every two weeks.

**Question 2: How do family members divide up the traveling tasks?**

My father is the decision maker and my mother is the driver. I am the who responsible for making specific plan.

**Question 3: What are your family members' travel preferences?**

I like places with lots of food and I like beauty places with more natural as well. My mom prefers places where she can shop and my dad prefers places of interest.

**Question 4. How do you usually make decisions before traveling on a family self-drive trip? Is there any solution in case of disagreement in the family?**

Make a plan in advance, I guess, watch Shakeology or something to decide where to go, then book tickets in advance and bring your student ID. Usually my dad used to decide, but now I decide a bit more, and if there's a disagreement, we'll reason it out and start arguing.

**Question 5. If an APP appeared on the market that could help you plan some of your family's self-driving trips, what problems of traveling would you like this APP to solve?**


1. planning self-driving trip routes, to clarify the driving speed, some drivers are not so good at driving, not fast enough, sometimes easy to keep up with the daily schedule

2. I hope that according to the driving speed in each stop along the way to recommend some good hotels and living location, can let me live a little more comfortable, and preferably in some cities, so that you can go to the city in the evening to stroll around, eat local food and so on. It is best not to recommend to the deserted places, and afraid and no food, takeaway can’t be ordered!

3. Introduce the scenic spots along the way, don't let the user miss the good scenery, improve the efficiency of traveling.

4. Built-in navigation
 
Eleven interviewee – Seraph

**Question 1. Have you ever traveled as a family? If so, how often?**

Yes, around once a year.

**Question 2: How do the family members distribute the traveling tasks?**

My parents take turns driving. I booked hotel and tickets.

**Question 3: What are your family members' travel preferences?**

Parents tend to choose destinations that are scenic and fun for the whole family. I like to go to zoos, science museums or theme parks.

**Question 4: How do you usually make decisions before traveling on a family driving trip? Is there any solution in case of disagreement in the family?**

Discuss where is better, compromise choice

**Question 5: If there is an APP on the market that can help you plan some problems of family self-driving trip, what problems of the trip do you hope this APP can solve?**

When there are some problems that cannot be solved at hand at the moment, do you want to have an integrated software that can edit the importance by yourself and provide suggestions to help

### Appendix B:

**Observation Plan for FamTrip Design**<br/>
This plan outlines the methods used to gather the insights that informed the summarized observations.

**Objective:**<br/>
To observe and identify the needs, preferences, and pain points of families during road trip planning, and how these can be addressed through the design of the FamTrip app.<br/>

**Step 1: User Interviews**<br/>
Participants: Families of varying sizes and compositions (e.g., families with young children, multigenerational families).<br/>
Method: Conduct one-on-one interviews with family members to understand their needs, preferences, and challenges when planning road trips.<br/>
**Key Questions:**<br/>
How do you typically plan a family trip?<br/>
What are the main preferences and interests of each family member?<br/>
What challenges do you face in consolidating everyone’s needs into one plan?<br/>
How important are budget considerations in planning your trip?<br/>
Do you use any apps to help with road trip planning? What do you like/dislike about them?<br/>
How do you prefer to receive recommendations (e.g., images, videos, text)?<br/>
How do you handle language barriers in your family?<br/>
What are your expectations for real-time updates like traffic or weather conditions?<br/>

**Step 2: Competitor Analysis**<br/>
Purpose: Analyze popular road trip planning apps (e.g., My NRMA, yTravel, Don’t Just Fly) to understand their strengths and weaknesses.<br/>
**Focus Areas:**<br/>
Features that help consolidate family preferences<br/>
Personalization of recommendations vs. generic suggestions<br/>
Budget control features and affordability of recommended options<br/>
Real-time updates (traffic, weather)<br/>
User interface simplicity and ease of use<br/>
Visual content for decision-making (images, videos)<br/>
Multi-language support<br/>
Child-friendly features<br/>

**Step 3: Contextual Inquiry**<br/>
Participants: Observe families as they actively plan a road trip using existing planning tools or apps.<br/>
Objective: Understand how families interact with apps, manage competing needs, and prioritize features during the planning process.<br/>
**Activities:**<br/>
Document the flow of family discussions around preferences and needs.<br/>
Observe decision-making behavior based on images, videos, or text.<br/>
Identify moments where families encounter challenges (e.g., budget management, real-time updates, language barriers).<br/>
Gather feedback on what would improve the planning experience.<br/>


**Step 4: Survey on Family Preferences**<br/>

Participants: Broader group of families to validate findings from interviews and observations.<br/>

**Survey Topics:**<br/>
Preferred travel destinations (natural landscapes, city tours, amusement parks, etc.)<br/>
Importance of budget control and preferred spending limits<br/>
Level of importance for real-time updates (traffic, weather)<br/>
Preferred decision-making tools (visual content, voting, etc.)<br/>
Multi-language support needs<br/>
Interest in child-friendly content<br/>
Outcome: Quantitative data to back up qualitative interview and observation findings.<br/>

**Step 5: Data Analysis**<br/>
**Objective:** Analyze the data from interviews, competitor analysis, contextual inquiries, and surveys.<br/>
**Process:**<br/>
Identify common themes, patterns, and pain points in family trip planning.<br/>
Prioritize features based on family feedback, such as the importance of real-time updates, budget controls, and multi-language support.<br/>
Validate whether existing market apps address these needs effectively.<br/>

**Step 6: Synthesis of Findings**<br/>
Output:Create the final observation report, summarizing key insights:<br/>
Diverse needs of family members require a cohesive plan.<br/>
Personalization of recommendations is preferred over generic popular attractions.<br/>
Budget control is a crucial aspect of family travel planning.<br/>
Real-time updates and flexible itinerary changes are highly valued.<br/>
Multi-language support and visual-based decision tools are essential to ease use.<br/>
Child-friendly content is necessary for families with children.<br/>

### Appendix C
**Objective:**
To validate and refine the updated designs of the low-fidelity prototype, ensuring that the user interface and features are intuitive and user-friendly, addressing the previously identified issues.

**Materials Needed:**
* Current low-fidelity prototype prints (as described in the results)
* Proposed changes for mid-fidelity prototypes (as visualized in the new designs)
* Feedback forms tailored to address specific issues identified
* Pens for annotations
* Recording tools for capturing verbal feedback
**Participant Criteria:**
Users who represent the app’s target demographic, including families with varying needs and preferences
Ideally, participants from the initial round of testing for continuity
**Testing Sessions:**
**Step 1: Introduction and Setup**

Brief participants about the purpose of the session, focusing on reviewing specific features and their usability.
Explain the changes proposed in response to feedback from the initial tests.
**Step 2: Walkthrough and Scenario Execution**

1. Walk participants through the modified sections of the prototype:
2. Destination Selection: Introduce the new prompt for destination selection at the beginning of the planning process.
3. Input Preferences: Show the selectable options for preferences instead of text input fields.
4. Prioritization of Preferences: Demonstrate the new, more intuitive priority-ranking system.
5. Recommended Attractions Page: Highlight the changes made to clearly differentiate it from a navigation tool.
6. Main Page Text Boxes: Clarify the purpose of text boxes and display meaningful content.
7. Family Chat and Voting Features: Explain the refined functionalities and their relevance to trip planning.
8. Ask participants to perform tasks based on typical use scenarios to assess the effectiveness of the changes.

**Step 3: Specific Feedback Collection**

* Focus on areas revised after the low-fidelity testing:
> * Are the instructions and purposes of the features clear?
> * Can participants easily navigate and understand the prioritization tools?
> * Do the visual elements in the recommendations page effectively guide the user?
> * Is the significance of the family chat and voting clearly communicated and understood?
* Use feedback forms designed to capture both quantitative (e.g., usability ratings) and qualitative (open-ended responses) feedback.

**Step 4: Open Discussion and Debrief**


* Engage with participants in a discussion to gather more in-depth insights on their experience.
* Encourage participants to suggest further improvements or features they believe might enhance usability.

**Step 5: Analysis and Synthesis**

* Compile and analyze the feedback to identify patterns and common issues.
* Prioritize the feedback to focus on high-impact areas for the transition to mid-fidelity prototypes.
**Outcome:**
The outcome of this testing plan will be a detailed report summarizing user feedback on the proposed changes, highlighting areas that were successfully improved and identifying any new issues. This report will guide the final adjustments before developing the mid-fidelity prototype, ensuring the design is aligned with user needs and expectations.

**Timeline:**
* Preparation Phase: 1 week for organizing materials and scheduling participants
* Testing Phase: 2-3 days for conducting all sessions
* Analysis Phase: 1 week for data analysis and report preparation


### <a id="appendix-D"></a>Appendix D

Initial Design Implications & Opportunities

**(1)Reference**: Jianhao Zhang, Daniel J. Mills, and Hui-Wen Huang. 2024. Enhancing Travel Planning
and Experiences with Multimodal ChatGPT 4.0. In Proceedings of the 2024 International Conference on Innovation in Artificial Intelligence (ICIAI '24). Association for Computing Machinery, New York, NY, USA, 12–19. https://doi.org/10.1145/3655497.3655529

**Abstract**: “This article examines the role of multimodal AI, specifically ChatGPT 4.0, in enhancing
the travel experiences. It delves into multimodal interactions for more effective travel planning, offering personalized and comprehensive recommendations. A travel example is presented, showcasing ChatGPT's application throughout various travel stages. In the pre-travel phase, ChatGPT assists users in comparing destinations, planning activities, and even selecting transportation such as flights. Additionally, users can take advantage of its image recognition capabilities to provide additional information regarding objects encountered during travel, such as food, flora, and animals. Finally, in the post-travel phase, users can leverage ChatGPT's multimodal capabilities to create social media posts, location reviews, and other communication related to the travel experiences. While ChatGPT provides users with a transformative technology to enhance the travel experiences, issues such as bias mitigation and data privacy must be acknowledged and addressed in future research. However, incorporating multimodal AI, such as ChatGPT, shows the potential to revolutionize the tourism sector, providing personalized experiences and reshaping how travelers plan and conduct their
journeys for enjoyable memories.”

**Implication**: The integration of AI technology like ChatGPT 4.0 into family road trip planning offers substantial advantages, yet it also introduces specific design challenges. A key objective of utilizing AI technologies such as ChatGPT 4.0 is to employ its data analysis strengths to craft a travel plan that optimally satisfies and balances the varied preferences of all family members. Alternatively, the AI can focus on particular requirements, such as catering exclusively to the needs of specific family members whose happiness is the primary goal of the trip. By analyzing conditions comprehensively, AI can deliver accurate, highly collaborative, and personalized recommendations tailored to these distinct preferences

ChatGPT 4.0 offers a range of functionalities, including text and image recognition and the ability to analyze recent and current data. With these features, AI can efficiently customize travel plans by processing and recording data based on different travel preferences. Even if the destinations and attractions differ, AI can use previous travel data to inform the new itinerary. By using natural
language processing, AI can evaluate family preferences, recent data, and ad hoc requests, ensuring that the travel plan meets the family’s current needs. Additionally, the system's image recognition can help users identify local dining and accommodations through picture analysis, making the selection process more intuitive and streamlining the planning process. 

Designing AI for family road trips requires integrating features that satisfy diverse family needs.
 The system must offer flexible budget options, allowing users to select spending preferences. It should also provide comprehensive information about local dining and lodging, including user reviews, ratings, and costs, helping families make informed decisions. The interface should be intuitive and easy for all family members, including elderly or disabled users. In terms of data analysis, AI should be comprehensive but responsive to specific needs, ensuring a smooth user experience. 

The design of such systems must address data privacy and bias reduction. ChatGPT 4.0 must securely manage personal data, protecting location information and safeguarding user accounts and passwords. Currently, ChatGPT 4.0 cannot permanently store travel plans, so users must use cloud storage to save them. Additionally, the AI can only analyze up to three files at once; exceeding this limit may reduce its effectiveness. If files are overloaded with data, it may struggle to perform accurate analysis. Future improvements should enhance user trust and satisfaction, allowing AI to streamline travel planning
while accommodating the diverse needs of family trips.




**(2)Reference**: Du Jiaoman, Li Lei, and Li Xiang. 2018. Travel planning problem considering site
selection and itinerary making. In Proceedings of the 2018 Conference on Research in Adaptive and Convergent Systems (RACS '18). Association for Computing Machinery, New York, NY, USA, 29–36. https://doi.org/10.1145/3264746.3264781


**Abstract**: “Tourism development has become indispensable activity for people's daily life, especially self-driving travel. We study destination choice and itinerary problem for self-driving travel planning. A fuzzy analytic hierarchy process (FAHP) is utilized to solve the destination choice problem. Then, according to the priority of travel destination schemes, we formulate the model of self-driving itinerary arrangement problem to determine the itinerary by quantitative criteria. This proposed problem can not only determine travel destination scheme, hotel choice, tour and resting break time, but also discuss the effect of differ resting break time on cost and time. Then, tourists can choose the travel planning according to their taste. A dynamic programming integrated with an efficient constraint inspection procedure is presented. To illustrate the practicability and validity through the use of our methodology, we present results from numerical experiments based on networks of the sites of Japan. The results show that the design of travel planning is applicable and effective.”


**Implication**: There are some important design implications in the planning of family road trip, especially when using advanced methods such as fuzzy Analytic Hierarchy Process (FAHP) and dynamic programming. The problems facing family road trips include how to meet the multiple needs and preferences of different family members, such as different dietary tastes, accommodation comfort requirements and budget constraints. Traditional ways of planning travel struggle to cope with this complexity, especially when there are many family members, and it is nearly impossible to meet everyone's needs and preferences at the same time, so smarter approaches are needed to address this problem.

For applications in determining destination choices, FAHP allows subjective preferences and
priorities to be incorporated into the decision-making process. This approach can be based on a
variety of priorities and preferences, such as attractions, dining options, quality of accommodation, route planning, effectively prioritizing preferences. Combining this with a dynamic planning approach for itinerary optimization can help address the complexities involved in planning routes, hotel stays, and rest times. This is especially beneficial for family road trips, as balancing the preferences of different family members is crucial.

Designing a travel planning system that incorporates these advanced methods should focus on several principles. First of all, the system should provide priority sequencing, the system can be based on the priority needs of family members to meet the content as the main need to achieve planning goals. Second, it should provide a user-friendly interface that makes it easy to enter and adjust preferences and priorities, as well as facilitate subsequent sequence adjustments, reflecting the flexibility required for family travel planning. Third, the system must have a powerful algorithm that can efficiently evaluate multiple criteria and generate optimized itineraries based on preference ordering. Fourth, the user experience can be enhanced through real-time updates and sharing. For example, users can benefit from real-time information on local dining options or accommodation availability, and can share their experiences and itinerary updates with other family members or social media platforms.


However, there are still huge challenges in terms of ensuring data privacy and managing user input that need to be addressed. At the same time, the system must be designed to mitigate bias in recommendations and securely handle sensitive data to build user trust. Real-time data updates also need to be guaranteed to ensure the stability of the network when too large a number of users are operating simultaneously.


**(3)Reference**: Haiyan Lv, Zhiqiang Li, Baoqiang Wen, and Chauan Wan. 2021. A Big Data Platform
Tourism Price Strategy Method with Map/Reduce. In Proceedings of the 2021 International
Conference on Bioinformatics and Intelligent Computing (BIC '21). Association for Computing
Machinery, New York, NY, USA, 159–167. https://doi.org/10.1145/3448748.3448989

**Abstract**: “The Google Hadoop platform Map/Reduce task scheduling and distribution mechanism of the Hadoop distributed computing framework applied to cloud computing and big data. The Quartz open source job scheduler regularly crawls into the websites of different tourist attractions, and stores the tourist attractions prices calculated by the price comparison algorithm to the Database HBase distribution Computing System. When the user enters the planned departure place, departure date, tourist attractions and other specific conditions, the cloud platform price comparison strategy system will display tourist routes according to certain logic, and generate price comparison data for tourist attractions, from the travel start point to the travel destination. The price comparison strategy of clothing, food, housing, transportation and consumption generates cost prices, recommends the best travel planning plan for customers, helps users choose the most economical tourist attractions and tourist routes to make quick choices, and obtain satisfactory returns for short vacations or holidays to avoid delay in decision-making time.”


**Implication**: In the domain of travel planning for family road trips, the integration of cloud
computing and distributed systems such as Hadoop and Quartz can significantly impact how users make travel decisions. The problem space for this domain involves the challenge of managing diverse preferences within family groups while optimizing costs and travel routes. By leveraging technologies like Hadoop for data processing and Quartz for job scheduling, travel planning systems can enhance their efficiency in handling and analyzing large volumes of data, such as tourist attraction prices and travel routes.


The application of these technologies enables the development of sophisticated price comparison systems that can provide real-time and detailed cost analyses for various travel components, including transportation, accommodation, and dining. For family road trips, where preferences can vary widely—from budget constraints of older family members to the desire for luxurious experiences by younger travelers—such a system allows for tailored recommendations based on individual and collective preferences. The system can dynamically adjust recommendations according to user inputs such as departure locations, dates, and attraction choices, ensuring that the travel itinerary is optimized for both cost and satisfaction.

Designing for this domain requires several considerations. Firstly, the system should be capable of
integrating and processing data from diverse sources to offer accurate and up-to-date information on travel costs. This includes ensuring that the pricing algorithms are robust and can handle fluctuations in rates. Secondly, the interface should be user-friendly, allowing users to easily input their preferences and view customized travel plans. It should also facilitate quick decision-making by presenting clear and actionable recommendations.

However, there are inherent risks and challenges associated with this approach. Beyond information security concerns, there are risks related to the accuracy and timeliness of the data being processed. For instance, inaccuracies in the price comparison data could lead to misleading recommendations, affecting user satisfaction and potentially resulting in unexpected costs. Additionally, the complexity of managing and integrating data from multiple sources requires rigorous validation procedures to ensure reliability.

Moreover, the system must handle the high computational load efficiently to avoid delays in
providing recommendations, especially during peak travel planning periods. Addressing these
concerns involves not only technical solutions but also ensuring that the system is resilient and
adaptable to changing conditions in the travel industry.


**(4)Reference**: Mingyue Zhang and Shuxian Li. 2021. Study on the tourism behavior preference of Full Nest I families: Demand for Online Booking Platform. In Proceedings of the 2020 2nd International Conference on Big Data and Artificial Intelligence (ISBDAI '20). Association for Computing Machinery, New York, NY, USA, 191–197. https://doi.org/10.1145/3436286.3436322

**Abstract**: "This research focuses on the urban full nest I family tourism behavior preference. These group are the most potential market for family tourism, but they are rarely paid attention to now. This group is good at booking travel online, almost all of them arrange free travel by themselves, and have higher requirements for hotels. They have high requirements for the completeness and authenticity of online information. They pay attention to bad reviews and pursue a journey that is comfortable for children, so they have higher requirements on online booking systems. This article studies on urban full nest I family tourism behavior to find whether the existing online booking platform can meet the travel needs of preschool families. The study found that the full nest I family tourism is significantly affected by whether their children can adapt to the hotel environment and rest well. Therefore, what affects families online booking satisfaction is the lack of detailed information, and what affects their actual travel experience is the distortion of online information and the lack of detailed services."

**Implication**: When planning a family road trip, meeting the various needs and preferences of
different family members can be quite a challenge. This problem is particularly pronounced with
urban families, who are used to booking travel online and have high requirements for hotel
accommodations and authenticity of online information. The challenge is not only to provide a
detailed and accurate platform, but also to ensure that the system can adapt to the dynamics of the needs of the family, especially in terms of the comfort of children and the adaptability of the hotel environment.


To address these issues, travel planning applications must integrate a multifaceted approach that
prioritizes user-friendly design and real-time data accuracy. This includes developing algorithms that can dynamically adjust itineraries based on real-time feedback and change preferences as they travel. In addition, it is vital to ensure that hotel and dining information is comprehensive. This includes not only listing amenities and menu options, but also providing insights into how child-friendly those options are, perhaps through a rating system designed specifically for families with young children.

In addition to data privacy, the system must also consider the risks associated with inaccurate or
outdated information that could significantly impact the travel experience. Therefore, the application should include mechanisms to verify the accuracy of the information provided and to update the information in real time as changes occur. Implementing features that allow users to report errors and provide feedback directly through the app can improve the reliability of content and increase user trust.

In addition, integrating social technologies that allow for community-driven recommendations and reviews can help families make informed decisions based on experiences similar to those of travelers. This commonality can also extend to sharing trips and experiences on social media, enriching the travel planning process through a broader exchange of ideas and personal stories.





**(5)Reference**: Dongning Rao and Zijing Yang. 2023. Family Financial Planning based on Probabilistic
Planners. In Proceedings of the 2022 6th International Conference on Computer Science and Artificial Intelligence (CSAI '22). Association for Computing Machinery, New York, NY, USA, 265–271. https://doi.org/10.1145/3577530.3577572


**Abstract**: “Financial planning is a step-by-step guiding approach to meet financial goals in life, such as controlling income, expenses, and investments to manage money and estate, which is beneficial for both organizations and families. The functionality of family financial planning is reflected in its charges, which motivated automated family financial planning both from scholars and finance practitioners. However, previous papers and tools rely excessively on linear programming, are hard to explain and interpret, and are incompatible with probabilistic and paralleled natures of financial actions. In the meantime, a recently developed subarea of planning based on the Relational Dynamic Influence Diagram Language (RDDL) happened to model probabilistic and paralleled natures of actions. I.e., probabilistic planning, whose models are explainable and transparent but with few applications. Therefore, this paper proposed a simulation-based approach called the F2P3 (Family Financial Planning based on Probabilistic Planner), whose first action is collecting family information through interactions. Then, the F2P3 models the family financial planning as a probabilistic planning problem and translates it into an RDDL file. At last, it runs probabilistic planners with the RDDL file as a new paradigm of the planning application. Experiments showed that the F2P3 could model the probabilistic and paralleled natures of financial actions and be more comprehensive than existing academic methods and cost-effective than business approaches.”


**Implication**: In travel planning, dynamic planning is like a methodical approach that systematically analyzes every possible event and decision, and then optimizes the route based on criteria such as cost, time, and personal preferences. This method is especially suitable for family road trips because it handles the uncertainties of the trip well, such as changes in the weather or the availability of accommodation and attractions. Similarly, RDDL can come in handy to simulate a family road trip where different family members are doing different things at the same time, but within the same travel framework.

Beyond the technical applications, however, the social and emotional dimensions of family travel
planning present unique challenges not often seen in financial planning. The need to balance different preferences, from meals and accommodations to activities and rest times, requires design that not only deals with logistical optimization, but also prioritizes human values such as inclusivity, satisfaction, and emotional well-being. This includes designing interfaces and interactions that encourage collaboration and compromise among family members, possibly through features that allow for easy modification and reevaluation of planned trips based on real-time feedback and changing preferences.

In addition, risk management in travel planning involves not only data privacy but also areas such as security and health, which is particularly important in family Settings where children and the elderly may have special needs. An effective travel planning tool must include a risk assessment function that takes these aspects into account, providing warnings or alternatives when planning involves high-risk activities or destinations.

In summary, in family road trip planning, the integration of advanced planning methods such as
dynamic planning and RDDL must be sensitively adapted to address the emotional and social
dynamics of family interactions. Design should not only facilitate logistical optimization of travel
planning, but also enhance the relationship experience between family members, thereby enriching the overall travel experience and ensuring that the planning process itself is a cooperative and enjoyable part of the trip.



**(6)Reference**: Bohao Li. 2024. EverywhereGPT: An AI Travel Planning Assistant Based on ChatGPT. In Proceedings of the 4th International Conference on Artificial Intelligence and Computer
Engineering (ICAICE '23). Association for Computing Machinery, New York, NY, USA, 995–1003. https://doi.org/10.1145/3652628.3652793

**Abstract**: Natural language processing models powered by the use of AI technology have now
entered the lives of most people and continue to improve the efficiency of people's work and life. With the support of large data samples, this new technology is able to accomplish some otherwise tedious tasks more efficiently. Driven by ChatGPT, through a few easy-to-understand pages and a complete human-computer interaction process, allowing users to enter the name of the destination city as well as some keywords to quickly get a travel plan based on the timeline given, and to be able to provide as much travel advice and help as possible, so that the user, i.e., the traveller, can understand more about the trip, making the whole plan a more practical reference value, which is what EverywhereGPT has done.

**Implication**: This paper describes how artificial intelligence (ChatGPT) can be used to simplify and
enhance the travel planning process. When the use case is a family road trip, the travel plan becomes variable and complex. The need to balance different preferences and needs among family members makes travel planning a challenging task.


To address this travel conundrum, the report highlights the use of ChatGPT, which allows users to
enter key information such as destinations, dates, budgets, and personal preferences, and then create a detailed itinerary tailored to their needs. One of the main challenges was to create a customized travel plan to accommodate the different preferences of all family members. For example, some family members may prioritize accommodations, and a good night's sleep can provide a better experience while traveling. Other family members may prefer to focus on food and feel that the point of traveling is to experience the cuisines of different places. How ChatGPT balances the choices of each family member and generates personalized recommendations based on user preferences is a big challenge.

Personalized travel plans are great for family road trips. In situations where family members have
different interests and budget constraints, the ability to generate a customized itinerary that balances these factors is essential. EverywhereGPT uses keywords and personalized descriptions to refine travel planning, ensuring that the final itinerary meets the unique needs of each family member. One of the strengths of its design lies in natural language processing. One of EverywhereGPT's core strengths is its ability to understand and respond to natural language input. This feature is useful for family road trip planning because the needs and preferences of multiple individuals must be taken into account. By allowing users to describe their preferences in their own words, the system can generate more personalized and relevant itineraries. This approach also reduces the cognitive load on users because they don't need to navigate complex interfaces or input formats.


In conclusion, everywhere gpt can be a great help in the travel planning of family outings. But the
authors also end by highlighting some technical challenges, such as processing and responding to
natural language queries from users, and integrating and leveraging real-time data from different
sources. It contains multiple user requirements, how to accurately identify the priority of each
requirement to meet the functions of multi-input modules. How to ensure that the system can
consistently produce high-quality, relevant travel advice will be worth addressing.


**(7)Reference**: Rushishwar Reddy Manthena, Sahithi Krishna Pavuluri, and Suresh Annamalai. 2024. Unified Voyage: Enhancing collaborative group travel planning and coordination. In Proceedings of the 5th International Conference on Information Management &amp; Machine Intelligence (ICIMMI'23). Association for Computing Machinery, New York, NY, USA, Article 46, 1–8. https://doi.org/10.1145/3647444.3647872

**Abstract**: This work is centred around addressing the difficulties encountered by individuals who
engage in collaborative travel planning while ultimately embarking on separate journeys. Common difficulties include missed turns, navigational confusion arising from the guide's directions to the driver, signal disruptions, and communication impediments. In response to these challenges, this work present a novel application designed to streamline the travel experience and enhance coordination among group members. This navigates to an innovative application designed to enhance group travel experiences. This application offers individual authentication and connectivity through unique access codes, ensuring personalised interactions while maintaining privacy. A key feature is the comprehensive visualisation of the designated route, providing identical navigation information to all travellers. Real-time alternative route suggestions are available in case of wrong turns, ensuring a seamless journey. Travellers can collaboratively plan stops, promoting synchronised breaks and activities. Live location tracking displays real-time vehicle positions, facilitating coordination and confirming adherence to the planned route. This application offers improved navigation, coordination, and convenience, enhancing group journeys to be more efficient, enjoyable, and memorable.


**Implication**: This paper describes the problems of traveling in a coordinated group (having many
travelers). In this article, its author comes up with the concept of "unified travel" and gives some
solutions to meet the need for all the tour group members to be able to keep in good contact. The issue elaborated in the article is very much close to the issue of family road trips.

This article gives several solutions. The first is real-time position tracking and coordination: one of
the significant features of the Unified Navigation system is that it tracks real-time positioning of all team members and provides the real-time synchronous navigation information. This function will be most important for a family road trip, where family members will split up halfway or want to see different attractions during the journey.The ability to look at each other's locations and progress helps to make collective decisions, such as where to stop for dinner or which route to take, ensuring that all members travel in harmony and joyfully.

The second is route planning that can be customized. It underlines alternative routes in case there are missed turns or navigational errors that a much-needed flexible family would do on a road trip. Every member could make plans and effect real-time changes even during the trip. In the case of family road trips, there are different needs and preferences for all participants. When preferences are input and changes are made collectively, not one family member can say they have been left out or dissatisfied with the road trip. While the unified voyage system thus presents a broad approach that may attempt to eliminate the difficulties experienced by group travel, its implementation poses potential challenges.

One particular issue is the reliance on a constant connection to the Internet for real-time tracking and coordination. Say, for example, a family road trip that passes through an area with limited or no internet service; such dependency creates limitations. How do I ensure that my system performs well in low-connectivity environments, or when there is no network access at all? This is very much something to consider.

This overall gives key insights on how technology will enhance the planning and execution of group trips, especially in the context of family road trips. The system would have components such as realtime location tracking, customizable route planning, and even collaborative decision-making to directly help families cope with the complexity of balancing different preferences and needs. All in all, this paper lays down a promising foundation for further development of advanced travel-planning tools in the accomplishment of the unique needs of family road trips, which would ultimately enhance the overall experience during travel.





**(8)Reference**: Hanzhe Li, Jingjing Gu, Xinjiang Lu, Dazhong Shen, Yuting Liu, YaNan Deng, Guoliang
Shi, and Hui Xiong. 2024. Beyond Relevance: Factor-level Causal Explanation for User Travel
Decisions with Counterfactual Data Augmentation. ACM Trans. Inf. Syst. 42, 5, Article 128
(September 2024), 31 pages. https://doi.org/10.1145/3653673

**Abstract**: Point-of-Interest (POI) recommendation, an important research hotspot in the field of urban computing, plays a crucial role in urban construction. While understanding the process of users’ travel decisions and exploring the causality of POI choosing is not easy due to the complex and diverse influencing factors in urban travel scenarios. Moreover, the spurious explanations caused by severe data sparsity, i.e., misrepresenting universal relevance as causality, may also hinder us from understanding users’ travel decisions. To this end, in this article, we propose a factor-level causal explanation generation framework based on counterfactual data augmentation for user travel decisions, named Factor-level Causal Explanation for User Travel Decisions (FCE-UTD), which can distinguish between true and false causal factors and generate true causal explanations. Specifically, we first assume that a user decision is composed of a set of several different factors. Then, by preserving the user decision structure with a joint counterfactual contrastive learning paradigm, we learn the representation of factors and detect the relevant factors. Next, we further identify true causal factors by constructing counterfactual decisions with a counterfactual representation generator, in particular, it can not only augment the dataset and mitigate the sparsity but also contribute to clarifying the causal factors from other false causal factors that may cause spurious explanations. Besides, a causal
dependency learner is proposed to identify causal factors for each decision by learning causal
dependency scores. Extensive experiments conducted on three real-world datasets demonstrate the superiority of our approach in terms of check-in rate, fidelity, and downstream tasks under different behaviour scenarios. The extra case studies also demonstrate the ability of FCE-UTD to generate causal explanations in POI choosing.


**Implication**: This paper presents an approach to understanding and predicting a user's travel decisions by focusing on causation rather than just correlation. This is particularly applicable to family road trip planning, where different preferences and complex decision-making may complicate the effort to develop satisfactory travel plans for all family members.


In this paper, we present an FCE-UTD framework to distinguish real causal factors driving travel
decisions from those that are only of spurious correlation. Determining the most responsible factors driving family travel choice may lead to more successful and individual-based applications of travel planning that will consider the needs of each traveling family member.


Another concept mentioned in this article; Counterfactual data Enhancement: The use of
counterfactual data in enhancing the process of decision-making is another novel aspect of the FCE- UTD framework. Applied to the planning of a family road trip, this can be used to ask questions related to 'what-if,' which allow planners to change plans dynamically based on hypothetical changes in preferences or circumstances. It can, for instance, detect that a particular meal preference can vary according to location or time of day; thus, it may change the itinerary accordingly to reflect this, hence deriving a final plan in tune with the ever-changing family preferences.


But this also poses a possible problem: how to catch correctly and simulate different preferences of different family members? Sometimes the preferences of the family members go in two different directions, which might be quite complicated. The challenges must then lie in the design of a system that can balance these competing demands effectively enough that it can still produce an actionable and satisfying travel plan. Another consideration is the system's reliance on extensive and accurate data.


In the case of family travel, the preferences may not be as well documented for the broad travel
scenarios, thereby making it difficult to ensure that enough and relevant data is made available to the system so as to create meaningful causal explanations. In other words, as far as it focuses on the real drivers of travel decisions and uses advanced techniques like counterfactual data augmentation, the framework should really promise a very exciting way to craft more personalized and effective travel plans. The way to fully realize these potential paradigms in a family road trip environment lies in solving the challenge of data availability and preference modeling.


**(9)Reference**: C. Y. Hsieh, P. B. Chen, J. J. Zeng, C. K. Chang, R. P. Wang, J. G. Huang, P. S. Yang, and Y. C. Chen. 2017. Quick travel planning and travel book editing system. In Proceedings of the 4th
Multidisciplinary International Social Networks Conference (MISNC '17). Association for Computing Machinery, New York, NY, USA, Article 31, 1–4. https://doi.org/10.1145/3092090.3092112

**Abstract**: Travel planning systems are among the most popular recommendation systems, due to the assistance they provide in planning trips of interest to users, particularly in locations with which users are unfamiliar. A comprehensive view of existing travel planning systems has revealed that most relevant studies on this topic have focused on the development of internal recommendation algorithms, rather than on the design of the system. As a result, many travel planning systems are ill-suited to the specific needs of individual users. In this study, we developed a travel planning system that includes systems for the recommendation of attractions, the browsing of candidate itineraries, and the automated editing of the resulting guide book. This system greatly enhances the usefulness of travel planning systems and increases the likelihood that such systems will eventually be commercialised.

**Implication**: The paper describes a convenient travel planning and personalized travel guide
compilation system. There are some ideas and solutions that were discussed herein which have
contributed greatly to the preparation of family road trips. It can be really difficult to try and cater to the different preferences of multiple family members on a road trip and still make the trip bearable, free-flowing, and stress-free. The paper takes on this issue by producing a very flexible tool for travel planning that allows the users to key in certain specified preferences, such as an interest in specified types of attractions—nature, shopping, or cultural attractions. This type of customization is very essential in crafting a travel plan that befits all the peculiar needs of each family member.


First and foremost, the system is initially constructed with the aid of a simplified but highly effective questionnaire in which the user's preferences are solicited for the purpose of creating personalized attraction recommendations. Such a model should work well because many people have varying types of preferences in the context of family road trips. The system must tailor the recommendations based on the peculiar preferences of the individual members of the family to create a multifaceted, balanced itinerary that ensures a rewarding experience for all.


The system needs to consider many factors at the same time: the recommended location is interesting for the user, the distance is convenient, and the rating is high. This optimization is very important in family travel, and the less time it takes to get from one attraction to another, the more satisfying the trip will be. One of the most powerful aspects of the system is that it can generate and edit customized travel guides. In the case of family travel, planning often requires more detailed use of actual information. In fact, having the ability to write customized travel guides that only contain attractions and details that are of interest to the family can go a long way to improving the ease and enjoyment of travel. In addition, you can download the electronic version or print it directly; This gives you the flexibility to use this information on the go.

But the system may have some potential limitations, such as real-time. The system must constantly ensure the accuracy of information and system recommendations. Because attractions can change information very quickly. For example, the opening hours of attractions may change, or some services may not be available; The system must explain these changes in a timely manner to ensure correct travel advice. Another issue to consider is the complexity of balancing multiple user preferences in real time. Because family relationships can be very complex and priorities can change during travel, it would be beneficial if the system could adjust in real time to changing preferences or unforeseen circumstances, such as changing weather or traffic delays. In summary, this article enhances the ability of families to plan trips to meet the diverse needs of all multiple members by providing a system that enables personalized recommendations, optimizes travel itineraries, and allows the creation of customizable guides.


**(10)Reference**: Naoya Okada, Naoto Nakazato, Toshiki Takeuchi, Takuji Narumi, Tomohiro Tanikawa, and Michitaka Hirose. 2015. Interactive interface for expressway travel planning with traffic
predictions. In Adjunct Proceedings of the 2015 ACM International Joint Conference on Pervasive
and Ubiquitous Computing and Proceedings of the 2015 ACM International Symposium on Wearable Computers (UbiComp/ISWC'15 Adjunct). Association for Computing Machinery, New York, NY, USA, 13–16. https://doi.org/10.1145/2800835.2800842

**Abstract**: Though expressway administrators present drivers with traffic congestion information, the drivers cannot obtain sufficient practical information to avoid traffic congestion, determine how much congestion they will encounter or know when they will arrive at their destination. Therefore, we propose an interactive interface allowing the drivers to make a driving plan on an expressway with traffic predictions, and thus change their driving behaviour. By visualising traffic predictions using a diagram with two time axes, drivers can look at multiple futures interactively. Thus, they can obtain enough information to avoid traffic congestion. We compared our interface with conventional traffic congestion presentations, and also investigated its feasibility in a real environment by distributing our interface as an Android application. Our results showed that drivers were able to make a driving plan more efficiently using our interface than with conventional methods, and then follow their planned route on an expressway in a real environment.

**Implication**: This paper presents a tool designed to help drivers plan road trips by predicting traffic conditions and optimizing travel times. This tool is especially suitable for family road trip planning, because in the family road trip, it is inevitable to take a lot of road sections. Therefore, the ability to anticipate and avoid traffic congestion can greatly enhance the travel experience for the entire family.

On a family road trip, it is necessary to ensure that everyone can travel smoothly, promptly and
happily. Traffic congestion can lead to delays, frustration, and missed opportunities for scheduled
travel projects. The authors address these issues by providing an interactive tool that helps users plan transportation routes during a trip. The introduction of dual time scale graphs (DTSD) for visualizing traffic forecasts is a major innovation. The feature allows users to identify potential traffic congestion along the planned route and adjust departure times and rest stops accordingly. For family road trips, this means planners can make informed decisions to minimize delays and ensure the trip runs smoothly, thus reducing the stress of long drives with family members.


The system also provides an interactive interface. The system is designed to allow users to plan routes in advance, allowing drivers the freedom to adjust departure times, observe arrival times, and flexibly adjust their travel routes as needed. This flexibility is especially beneficial for family road trips, as unexpected changes or delays may require immediate adjustments to the itinerary. By providing realtime feedback on how different options affect travel times, the interface enables users to make decisions that best suit the needs of all family members. The simplicity of the interface ensures that even less tech-savvy users can effectively utilize the tool, making it available to a wide range of users in a home environment.





But one disadvantage of the system is that it extremely relies on the accuracy and quality of the traffic data. When the traffic forecasts are not reliable, then the whole planning process is erroneous thus causing surprises in the form of disruptions and delays. Therefore, the data to be used in the forecast needs to be accurate and timely. Another point for concern is overloading with data. Although DTSD would attempt to be all comprehensive in showing the traffic conditions, the interface should be made user-friendly and not inundate the user with information. It is in balancing the level of detail required with simplicity that will make it work as intended with all the users, home purposes in particular, so the aim of stress-free and pleasurable travel can be achieved.


### <a id="appendix-E"></a>Appendix E

                                                       Reference List

Bouillet, E., Chen, B., Cooper, C., Dahlem, D., & Verscheure, O. (2013). Fusing traffic sensor data for real-time road conditions. _Proceedings of First International Workshop on Sensing and Big Data Mining, 571,_ 1–6. 

https://doi.org/10.1145/2536714.2536722 


Gollapudi, S., Kollias, K., & Panigrahi, D. (2022). The pit stop problem. _Proceedings of the 30th International Conference on Advances in Geographic Information Systems, 150, _1–9. 

https://doi.org/10.1145/3557915.3560982 


Mao, X., Zhuang, S., Koopman, B., & Zuccon, G. (2024). Dense retrieval with continuous explicit feedback for systematic review screening prioritisation. _Proceedings of the 47th International ACM SIGIR Conference on Research and Development in Information Retrieval, 2125,_ 2357–2362. 

https://doi.org/10.1145/3626772.3657921 

Loke, L., & Matthews, B. (2020). Scaffolding of Interaction Design Education Towards Ethical Design Thinking. Available 
via https://link.springer.com/chapter/10.1007/978-981-15-5780-4_8#citeas.

Liang, S., & Hu, H. (2023). Research on satisfaction of rural homestay tourism in Enshi Autonomous Prefecture of Hubei Province based on IPA Analysis Model. _Proceedings of the 2023 6th International Conference on E-Business, Information Management and Computer Science, 2022,_ 42–49.

 https://doi.org/10.1145/3644479.3644487 

###  Appendix F

**User Test Plan & User Tests: Low-fidelity prototypes Paper Testing**
**Objective:**
To evaluate the usability and clarity of the family road trip planning app by testing with diverse users who will provide feedback on specific features. The test aims to identify issues in navigation, understanding of key features (plan creation, voting function, location sharing), and general usability.

**Testing Methodology:**
The test will be conducted using paper prototypes (low-fidelity screens) and have conversations between users to observe how they interact with the app, what issues they encounter, and how they communicate their challenges.

**User Test Plan (Paper Testing):**
**Participants:**
Three users representing different backgrounds within the University of Queensland (UQ):
* User 1: Undergraduate Student (Bachelor of IT)
* User 2: Married Professor in Engineering
* User 3: International Student (Master's in Business)<br/>
**Test Flow:**
1. Introduction (5 mins)

* Brief the participants on the objective of the test.
* Provide a scenario where they need to plan a family road trip using the app.
2. Task 1: Create a New Family Road Trip Plan (10 mins)

* Ask participants to input the trip details and create a new road trip plan.
* Observe how they navigate and whether they can preview the plan after inputting requirements.
3. Task 2: Use the Voting Feature in Family Chat (10 mins)

* Ask participants to vote on a destination in the family chat.
* Check if they understand how to initiate and participate in the voting process.
4. Task 3: Locate the Location Sharing Feature (5 mins)

* Ask participants to find the page or option that lets them see the location of their family members.
5. Task 4: Review the "Recommend" Page (5 mins)

* Ask participants to review restaurant recommendations on the "Recommend" page.
* Observe if they understand the purpose of the restaurant listings.
6. Feedback & Discussion (10 mins)

**Task 1: Create a New Family Road Trip Plan (10 mins)**

**Objective:** To test how easily users can input the trip details and generate a preview of the plan.

**User 1: Jack**
* What happened: Jack navigated the form fields quickly but struggled to find where to view the final trip plan after inputting all the details. He expected a preview to pop up immediately after submitting the form, but the app returned him to the input page instead.
* Challenge: The lack of an automatic preview left Jack confused about whether the plan was successfully created.
* Feedback: Jack suggested that the app should immediately show a preview or overview page after inputting the details to provide confirmation.<br/>
**User 2: Dr. Sarah**
* What happened: Dr. Sarah easily input the trip details but, like Jack, could not find a way to access the final trip plan. She searched for a "View Plan" button or link but could not locate one on her own.
* Challenge: The app didn’t give her clear feedback after input, which left her unsure if her plan was successfully created.
* Feedback: Dr. Sarah recommended adding a clear "View Plan" button after submitting the input to streamline the process.<br/>
**User 3: Mei**
* What happened: Mei had no trouble filling out the trip details but was puzzled by the lack of an immediate preview of her created plan. She clicked around trying to find the correct screen.
* Challenge: The navigation back to the input page after submission confused her, as she expected to be taken to the trip overview.
* Feedback: Mei suggested the system should display a preview screen right after submission with a visual confirmation of the trip plan.

**Task 2: Use the Voting Feature in Family Chat (10 mins)**

**Objective:** To test users' understanding of how to initiate and participate in the voting process within the family chat.

**User 1: Jack**
* What happened: Jack found the voting feature in the chat but didn’t initially realize that this was where he could initiate votes. After some clicking around, he figured out how to start a vote but wasn’t sure how others would participate.
* Challenge: The process of initiating and participating in a vote wasn’t clearly indicated.
* Feedback: Jack suggested that an instruction pop-up or a tooltip could appear in the chat to explain how to initiate and participate in a vote.<br/>
**User 2: Dr. Sarah**
* What happened: Dr. Sarah eventually found the voting feature but expressed confusion about how it worked. She was unclear about the steps for setting up a vote and why it was integrated into the family chat instead of as a separate feature.
* Challenge: The integration of voting into the chat wasn’t intuitive, and it lacked instructions.
* Feedback: Dr. Sarah recommended providing a short tutorial on how the voting process works within the chat to avoid confusion.<br/>
**User 3: Mei**
* What happened: Mei located the voting feature after some trial and error, but she didn’t immediately understand its purpose. She tried to use it but hesitated, as there was no clear indication of what would happen after initiating the vote.
* Challenge: Mei needed more context about what the vote impacted and how the results would affect the plan.
* Feedback: Mei suggested adding a small explanation or visual confirmation once a vote is initiated to ensure users understand the process.

**Task 3: Locate the Location Sharing Feature (5 mins)**

**Objective:** To test users' ability to find and use the location-sharing function to see family members' locations.

**User 1: Jack**
* What happened: Jack couldn’t immediately find the location-sharing option. After exploring the family chat, he found that the feature was integrated there but wasn’t obvious.
* Challenge: The location-sharing feature was difficult to locate within the chat interface.
* Feedback: Jack suggested adding a dedicated icon or a map in a more visible area of the app to improve its discoverability.<br/>
**User 2: Dr. Sarah**
* What happened: Dr. Sarah also struggled to find the location-sharing feature. After looking through settings, she finally found it embedded in the chat, which wasn’t where she expected it to be.
* Challenge: The integration of location sharing into the chat made it harder for her to find.
* Feedback: Dr. Sarah recommended placing the location-sharing feature on a separate, dedicated page with a clear map display to make it easier to find and use.<br/>
**User 3: Mei**
* What happened: Mei initially looked for a separate page for location sharing and eventually found it within the chat after some searching.
* Challenge: The feature wasn’t where she expected it to be, and its integration into the chat wasn’t intuitive.
* Feedback: Mei suggested using an icon in the chat that more clearly indicates it’s also for location sharing or providing a separate map page.

**Task 4: Review the "Recommend" Page (5 mins)**

**Objective:** To assess if users can understand the purpose of the restaurant recommendations on the "Recommend" page.

**User 1: Jack**
* What happened: Jack was unsure why certain restaurants were recommended. He couldn’t tell if these were for his current trip or just general suggestions.
* Challenge: The purpose of the recommendations wasn’t clear.
* Feedback: Jack suggested adding a title or a subtitle to explain that the recommendations are based on local options and are for future trip planning.<br/>
**User 2: Dr. Sarah**
* What happened: Dr. Sarah was confused about why the restaurants were listed on the "Recommend" page. She didn’t see a clear connection to her trip planning process.
* Challenge: The recommendations seemed disconnected from the trip planning experience.
* Feedback: Dr. Sarah recommended including a brief explanation about how the restaurants were selected and why they were being suggested for her next trip.<br/>
**User 3: Mei**
* What happened: Mei didn’t immediately understand the role of the restaurants listed on the page. She wasn’t sure whether they were recommendations for her current trip or general suggestions.
* Challenge: The recommendations lacked context.
* Feedback: Mei suggested using a subtitle to explain how the app selects restaurants and how users can bookmark them for future planning.<br/>

**Feedback & Discussion (10 mins):**
* After completing each task, participants provided feedback on their experiences, highlighting areas of confusion and offering suggestions for improvement.

**Common Themes:**
* Lack of immediate feedback or confirmation after completing tasks (e.g., plan creation, voting).
* Difficulty locating key features, particularly location sharing and the purpose of restaurant recommendations.
* Need for clearer explanations or tooltips to guide users through key functions.

### Appendix G

### **High-fidelity Prototypes User Test Plan: Think Aloud Testing**

**Objective:**

This test aims to gather insights into how users interact with the app's core features by encouraging them to verbalize their thoughts while completing tasks. We will observe their actions and note any difficulties or misunderstandings they encounter.

**Participants:**
Three users from the University of Queensland (UQ):
* User 1: Michael, an undergraduate student majoring in Business, often plans family road trips with his parents and siblings.
* User 2: Lisa, a UQ staff member in administration, regularly organizes family road trips with her children and elderly parents.
* User 3: Ben, a postgraduate student in Engineering, frequently plans complex family trips with his spouse and two kids.

**Test Tasks:**
* **Task 1:** Sign-up and Join a Family Road Trip Plan

**Objective:** Evaluate if users understand how to generate and use the invitation link and safe password.
* **Task 2:** Use the "+" Icon on the Welcome Page

**Objective:** Test if users can identify the purpose and use of the "+" icon on the welcome page.
* **Task 3:** Prioritize Family Members for the Trip

**Objective:** Assess how users interact with the priority sorting system and whether they understand how to adjust user priorities.
* **Task 4:** Understand the Outline and Detailed Plan Pages

**Objective:** Test if users comprehend the outline view with daily activities and if they find the detailed plan content sufficient.
* **Task 5:** Review the Recommendation Page

**Objective:** Evaluate whether users understand how recommendations are generated and what information they provide.
* **Task 6:** Use the Voting Feature in the Family Chat

**Objective:** Test if users understand how to initiate or participate in voting within the family chat and how it impacts the plan:

**User 1: Michael, UQ Undergraduate Student**
Task 1: Sign-up and Join a Family Road Trip Plan

Michael: "Okay, I see the 'Join' button here... but where do I get the invitation link or safe password? Huh, nothing really explains it. Maybe I missed something earlier?"

Observation: Michael struggles with the concept of generating a link and password. This shows the need for clearer guidance on the process within the app.
Task 2: Use the "+" Icon on the Welcome Page

Michael: "What's this '+' below the text box for? Usually, I would expect it on the side or inside the box. Should I click it after typing something?"

Observation: Michael is confused about the icon placement. The team could adjust the location or explain its purpose more clearly.
Task 3: Prioritize Family Members for the Trip

Michael: "Oh, this number next to my family members' names... Is this just their position in the list or something more? Maybe I can change it to reorder people? Let me try... Oh, it's for setting priority!"

Observation: Michael initially misunderstands the priority sorting but figures it out after some trial and error. Adding a "Tier" label could help clarify.
Task 4: Understand the Outline and Detailed Plan Pages

Michael: "Hmm, what are these big images in the outline? Are these for the places we’ll visit? It’s not clear until I look at the details... The plan details seem really basic though, like where we’re going, but not what we’re doing."

Observation: Michael finds the outline unclear and thinks the detailed plan lacks enough context about the activities. This indicates a need to add more descriptions and activity details.
Task 5: Review the Recommendation Page

Michael: "Why are these restaurants listed here? Is this a recommendation? It’s not obvious to me why they’re here. Maybe adding some context would help."

Observation: Michael is unsure why restaurants are being recommended. Adding a title or brief explanation could make it clearer.
Task 6: Use the Voting Feature in the Family Chat

Michael: "Okay, here’s the voting option in the chat. I think I can start a vote... Wait, does everyone get a say, or can I decide? Maybe only the trip organizer should handle voting to avoid confusion."

Observation: Michael is unsure about how voting should be handled and suggests that perhaps only the plan creator should initiate it. This feedback aligns with planned changes.

**User 2: Lisa, UQ Staff Member**

Task 1: Sign-up and Join a Family Road Trip Plan

Lisa: "Hmm, I don’t see where to get the invitation link or the safe password... Do I generate it here? It’s not really clear."

Observation: Lisa is confused about generating an invitation link. Clear instructions should be added to improve the user experience.
Task 2: Use the "+" Icon on the Welcome Page

Lisa: "I’m not sure why the '+' icon is here below the text box. It feels out of place, like it should be part of the input field."

Observation: Lisa also struggles with the placement of the "+" icon, reinforcing the need to adjust its position.
Task 3: Prioritize Family Members for the Trip

Lisa: "This number... is it just their position? Oh, wait, I can change it. So, it’s for priority? A label would make that clearer."

Observation: Lisa initially thinks the number is for ordering, not priority. Adding a clear label could prevent confusion.
Task 4: Understand the Outline and Detailed Plan Pages

Lisa: "These images don’t tell me much unless I click through... The plan itself is really basic. I’d like to see more details about what we’ll be doing."

Observation: Lisa finds the outline vague and would like more details on the activities in the detailed plan.
Task 5: Review the Recommendation Page

Lisa: "These restaurant recommendations... Are they for this trip or future trips? It’s not clear why they’re here."

Observation: Lisa doesn’t understand the purpose of the recommendations. Adding context to the page would help clarify its purpose.
Task 6: Use the Voting Feature in the Family Chat

Lisa: "I like the voting feature, but shouldn’t it be limited to the trip organizer? If everyone votes, it could get messy."

Observation: Lisa suggests limiting voting to the organizer, reinforcing a change the team is considering.

**User 3: Ben, UQ Postgraduate Student**

Task 1: Sign-up and Join a Family Road Trip Plan

Ben: "Okay, I see the 'Join' option, but where do I get the invitation link? There’s no clear place to generate it."

Observation: Ben also struggles to understand how to generate the link, indicating a need for clearer instructions.
Task 2: Use the "+" Icon on the Welcome Page

Ben: "This plus sign below the text box is confusing. Why isn’t it to the side or inside the box?"

Observation: Ben is unclear about the icon's placement, echoing feedback from other users.
Task 3: Prioritize Family Members for the Trip

Ben: "This number seems to be for sorting... but what does it mean exactly? Oh, I can adjust it for priority!"

Observation: Ben figures out the priority sorting after some confusion, indicating that a label would improve clarity.
Task 4: Understand the Outline and Detailed Plan Pages

Ben: "The outline page doesn’t tell me much. I’d expect more details here, like timing or specific activities."

Observation: Ben also finds the outline and detailed plan lacking in specific information about activities, supporting the need for more descriptions.
Task 5: Review the Recommendation Page

Ben: "Why are these restaurants being recommended? Are they based on where we’re going or just general recommendations?"

Observation: Ben is unsure why recommendations are being made, reinforcing the need to add context or explanations.
Task 6: Use the Voting Feature in the Family Chat

Ben: "I can start a vote, but it would make more sense if only the trip leader could do that. Otherwise, things might get chaotic."

Observation: Ben suggests limiting voting to the organizer, aligning with previous user feedback.