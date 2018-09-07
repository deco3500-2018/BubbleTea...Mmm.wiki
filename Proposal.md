# 1.0 Project Introduction - In the Moment
The project addresses the theme of ‘Collective Action’ in particular ‘collective data collection’ and interprets it in the context of event and activity recommendation to encourage lifestyle enrichment.  ‘In the Moment’ is a mobile application that uses collective data to drive personalised event and activity recommendations for individuals based on their location and selected areas of interest. It builds upon existing event recommendation models on sites such as Facebook Local and Meetup, and takes it one step further in using collective data to curate a selection of activities to the user. It primarily focuses on collecting user data to inform recommendation choices, and supplements the recommendation-generation process with web-scraping technology. 


# 2.0 Domain/Problem Space

## 2.1 Defining Collective Action (Data Focus)
**Definition:** Collective action occurs when a number of people work together to achieve some common objective. (Dowding, n.d.)

A major problem that often limits collective action is the fact that individual within the group may have individual interest and may conflict against the shared/ common objective. Furthermore, the result of the collective action is equally shared amongst everyone; however, the cost of achieving that goal falls on individual performing it. Which can lead to free-riding and unequal contributions. (PITT, DIACONESCU, & BOLLIER, 2014) The main cause of this issue is because of pluralistic ignorance, where “people do not know what each other thinks. They are unaware of how many other people would want to do what they want to do, and not knowing this, they are unwilling to act alone. However, if this information was known, they could all pre-agree to act together to make their collective aim a reality.” (How the internet can overcome the collective action problem: conditional commitment designs on Pledgebank, Kickstarter, and The Point/Groupon websites, 2015)

However, due to the connective nature of the internet, it provides the opportunity to break free of this barrier as it provides a platform to normalised data/ information sharing. People can equally contribute no matter where they are as long as they are connected to the internet. This can be seen in the increase in the growth of collective action taking place on the internet platform with more than one billion active users on Facebook. (Number of monthly active Facebook users worldwide as of 2nd quarter 2018 (in millions), 2018) In addition to helping the increase of direct collective action, the internet also holds enormous individual digital footprint in different sites and highlight the potential to capture and uses these in the form of ‘big data’  through collective data collection.  

**Collective Data Collection:** obtaining data first from an individual and then the data are later aggregated or manipulated into a representation of the collaboration as a whole. (What is Collective Data Collection, n.d.)

Therefore, collective data collection presents the space to take advantage of the ‘big data’ and use it to indirectly “encourage and promote social incentives for orchestrated, synchronized or coordinated collective action.” (PITT, DIACONESCU, & BOLLIER, 2014)

## 2.2 Problem Space
On the other hand, one of the most controversial issue regarding collective data/ ‘big data’ collection is data misuse. One clear example is the 2018 Facebook data leak, where a report by The Guardian revealed that more than 50 million Facebook profile had been harvested by the company called  Cambridge Analytica. (Nicholls, 2018) The company built an app called "thisisyourdigitallife" contained a simple personality quiz for Facebook users that collected information on the users as well as their friends without their consent. Then the data was given to the CA, which was used to target them with highly personalised political advertisements. Thus drawing from this example, this leads to our problem space of **how can the collective data be collected and used for the benefit of the users than commercial or political use?** 

# 3.0 Design Opportunity

## 3.1 Exploration of Problem Space
Currently, the most common form of technology that tries to take advantage of collective data is a recommendation system. The main goal behind a recommendation system is to filter and allocate, personalised data to avoid being overwhelmed by information. Recommendation systems have been implemented within a variety of applications and the most common use is within the online shopping system. It has become extremely important for e-commerce site to providing relevant recommendasions on products that the user might be interested in order to attract and retain customers. A journal article written by University professional in the field of computer science at Nigeria had broken down two common approach and their drawbacks in using these systems: 

| Approach      | Drawbacks      |
|:------------- | :------------- |
| **Collaborative filtering** <br/> The most common approach is recommending items or information, based on other users’ with similar tastes and uses their (collective) opinion on the individual recommendation.| **Cold-start** - not having enough information about new users. <br/> **Sparsity** - limited history pattern to compute similar users which lead to poor, inappropriate recommendation. <br/> **Scalability** - unable to deal with increasing information and users (i.e. identifying new trends)|
| **Content-based filtering** <br/> This focuses on matching items or information based on the user characteristics. It focuses solely on personal information and disregarding the collective’s opinions.| **Limited content analysis** - limited data to use for new users or users with minimal recorded activities. <br/> **Over Specialisation** - recommending items that users are already familiar with. <br/> **Sparsity** - similarly, limited data pattern could also result in poor or over-specialised recommendation |

(Jain, Grover, Thakur, & Choudhary , 2015)

Continuing on, an article by University professor from UK, Keeble and Macredie further explored into how to achieve personalised recommendation. They worked together and conducted a research about personalisation in technology to give the recommendation for individual users. They have conducted research on six “software agents”- which are the engines behind learning about individual users' behaviour.  

One of the main focuses is interface agents, which are normally embedded in different website technology or mobile application. This kind of interface is created to provide a tool to for researchers and developers to learn and collect data about individual users’ behaviour with technology. There are four main ways technology is supported to learn about a specific user:

1. Imitating the user’s behaviour to recall their actions when they are interacting with technology.
2. Collecting positive and negative feedback from users to identify the key points and key issues that either promote the projects or ruin the projects. 
3. Getting specific instruction from users. In different projects or software development process, there are some specific sites where users can give their input on their desired features for that particular website. 
4. Learning from other agents and seeking advice from there. 

Reactive agents are another crucial points in this articles where it focuses on “work without modelling the external world and instead operates on a reasonably simplistic stimulus-response principle, situated in some kind of environment“ (Keeble & Macredie, 1998). There are various types of reactive agents; however, there is one common factor existing in those types of reactive agents. Reactive agents are made up from different smaller “modules”, where it is specifically studying a small part of individual users’ behaviour. These modules are then connected with an external environment to adapt and change depends on the environment. Reactive agents are effective in many cases as it is defined as a “cheap” agent. Reactive agents are fast and inexpensive in terms of development and cost. However, due to the lack of existing design methodologies and resources, it makes the development process harder and not accessible to everyone.

Keeble & Macredie have compared all six agents and have found a common factor in those software agents (1998). They are all developed and deployed in an isolation environment and it cannot be used and implemented cross-agents development. Personalisation has also existed in software development, but there is still not an existing project that takes the advantages of existing studies up to it full potential.  

On the other hand, drawing from theme gathered from the domain research, one specific issue stands out amongst all, which is the idea of “healthy living.” With the increasing dependence on technology, it often leads to a decrease in physical and social activities.

[W02P07](https://padlet-uploads.storage.googleapis.com/302648215/63e4bc7795f8950a4719e5648ed628b3/W02P07_Domain_Research_Final.pdf) in particular, focused their domain research on “the effects of social isolation on elderly people living alone and why it negatively impacts them”. One of their literature review by researchers from Sweden focused on investigating “the impact of the social network, leisure activity and non-physical activity on cognition and dementia.” The paper highlighted that people who participate in physical or social activities live longer than people who don’t, thus showing the importance of healthy living. Connecting to the main theme of “collective action,” this presents a design opportunity to combine both issues into the idea of using collective data in promoting healthy living, in particular, social and physical activities. 


## 3.2 Existing Designs

### Meetup ([Website](https://www.meetup.com/en-AU/))
Meetup is a website and mobile application that provides a common platform that allows users to schedule and be informed about group events that align with their areas of interest. The two major functions of Meetup is to help potential participants find a meetup that interests them, and allowing hosts to create meetup events. The events that are typically found on Meetup is more informal, non-commercial, and is usually geared towards social group activities. Meetup also has the feature of recommending events based on the interests input by the user in their profile. 

Meetup has a number of downsides, which include: 
1. The lack of filtering available when showing users events. The events are presented as a collective group, with numbers typically ranging in the hundreds and no way to filter out events further to ease the selection process for the user. The only filters offered only serve to rearrange the events listed in different orders. 
<br/>![Point 1](https://i.imgur.com/4a2GkmNl.png)

2. Users are not given the option of selecting more than one meetup category, making it harder for users to find events that overlap in multiple areas of interest. 
<br/>![Point 2](https://i.imgur.com/uVO37Wxl.png)

3. Meetup is region-based and does not give users the option of finding events on a local scale. Users can only input their general location by inputting their City, meaning that users cannot find events that are near them locally nor can they sort events by distance.
<br/>![Point 3](https://i.imgur.com/fq6pFERl.png)

4. It also does not consider the user’s location when making recommendations. This means that the user has to spend additional time and effort trawling through the recommendations given simply because these recommendations are not dynamic to their location. 

### Eventbrite ([Website](https://www.eventbrite.com.au/)) 
Eventbrite is one of the world’s largest event platform, that aims to allow anyone to create, share, find and attend events that “fuel their passions and enrich their lives.” It is a perfect example of an existing design that creates a match between the type of event that the user is interested in with the event currently offer near them. 

In particular, Eventbrite is targeted towards two main users:
* The host -  providing a platform to build, manage and grow their events. Providing commercial packages that allow them to sell their tickets and boost sales.
* The individual - people who are looking for events near them, providing them the opportunity to find and buy tickets to popular events. 

Eventbrite is commonly praised for its minimalistic and user-friendly interface; in particular with its simple signup and registration process. However, It is clear that the main goal of Eventbrite is for commercial and marketing purposes with various drawbacks such as:

1. When entering the site, the user is immediately presented with a search bar that leads the user to search for particular event name or category they are interested in. It is incredibly useful for users who have a particular event in mind; however, for users who are just looking to find interesting events, it presents an overwhelming list of events near the user’s current location without consideration of the preference or need.
<br/>![Point 1](https://i.imgur.com/88P9KR5l.png)

2. Additionally, it also lacks in any information on the popularity of the event or what the collective community thinks of it, making it difficult for the individual to choose between all the choice presented to them.  This is clearly evident in the event specific page where only it only offers informative information about the event with the main goal of leading the user into clicking on the “tickets” button using its contrasting colour choices.
<br/>![Point 2](https://i.imgur.com/iAsgdLsl.png)

3. Eventbrite also offers the most basic level of recommendation system where it learns from the past behaviour of users within the site. After you clicked on a particular event and goes back to the home page, the system will immediately recommend event offered by the same host of the visit you had just viewed or under a similar tag. This is due to the small pool of data as it isn’t linked with any social media sites and the system cannot make any other recommendation choice. 
<br/>![Point 3](https://i.imgur.com/7BUZdgul.png)

### Facebook Local ([View on iTunes](https://itunes.apple.com/au/app/facebook-local/id1153443320?mt=8)) 
Facebook Local is a mobile application that takes advantage of all the data that Facebook collects about its users and their friends to recommend events as well as nearby services near them, with their slogan of _“ powered by the people you know and trust.”_ This is a great example of a system that takes uses both content-based and collaboration based recommendation system.  

<br/>![FB Local](https://i.imgur.com/BmcGs0b.png)

This is because, in contrast in Eventbrite, it has a large amount of data for the recommendation system to collect from and can present a very personalised recommendation on events that are trending nearby and base on what most of the user’s friend on Facebook interested. 

On the apple app store, the app has the average rating of 3.3 stars suggesting it has potential but still comes with various drawbacks with two noteworthy reviews with the related drawbacks below:  

1. _“Needs a filter for whether kids are welcome at public events.”_

One common critique of the Facebook Local is the missing filter for kid-friendly events. The system only recommends events the user or friends are interested in, but not who they will be going with. This shows Facebook not being used to the full potential and creates a lack of understanding of the user’s need. This forces collective action without much consideration of the individual circumstances when attending these recommended events.

2. _“The ability to create custom push notification reminders for when any, or when a particular event is coming up is very much needed, for instance 2, 3, 4, 5 hours notice and/or each morning before an event starts, as at the moment Facebook only reminds everyone exactly one hour before an event starts, and for most people this is just simply not enough time to actually realise the event is on, get ready, organise travel and actually get to the event on time!”_

Another major downside of this app reinforced by the review above is the poor notification system, where it doesn’t consider the current location of the user. Facebook Local does not provide enough time for the user to prepare for the event, thus causing frustration.   


### Overview
In connecting the analyses above together, a number of common issues that were identified across all three of the applications were highlighted. One of the main issues is the overwhelming amount of choices presented to the user, with all three services trying to recommend as many events that match the user’s needs. This focus on quantity, not quality, can lead to cognitive overload for users, making it extremely difficult to look for particular events without first having to scroll through hundreds of recommendations. 

The second issue is the lack of personalisation to the user’s current location, recommending events that are too far away or too late attend. The final issue is the heavy focus on ‘social events’, forcing the collective action without much consideration of the individual. (i.e. rather than going to an event that all their friends are going to, the user might just want to spend some quality time outside by themselves) Thus this leads the chance to address these issue with our app.


| Application     | Positives     | Drawbacks |
| :-------------: |:------------- | :----------------- |
| Meetup          | - Recommendation based on user interest <br/> - Interest areas are very specific and well expressed in the tags <br/> - More on social than commercial events |  - Lack of event filters <br/> - Region-based instead of local, area range is too broad to be fully useful <br/> - Overloading user's cognitive load due to excessive choices presented <br/> - Recommendation not dynamic to user's location|
| Eventbrite      | - Clear and intuitive user interface for hosting event. <br/> - Simple registration process, only need email and password. <br/> - Recommendation dynamic to user’s location | - Lack of personalised recommendation <br/> - Overloading user’s cognitive load due to excessive choices presented <br/> - Lack in data for the recommendation to promote unique events <br/> - Mostly focus on commercial events <br/> - Missing collective thoughts on the event. (i.e. rating) |
| Facebook Local  |  - Personalised recommendation based on what event user’s friend on Facebook is going to. <br/> - Notification system 1 hour before the event is happening <br/> - Has a Calendar function where users can import phone calendars and also view all their upcoming events. <br/> - Allows users to change their location so that the event recommendations are updated to suit the user’s new location. <br/> - Recommendation dynamic to user’s location | - Lack of detailed personalised recommendation on the user’s interest and circumstances <br/> - Lack in dynamic notification based on user’s location and the event’s location |

<br/> 

# 4.0 Project Aims
The theme that this project aims to explore and make use of is collective action. We have chosen to focus less on the physical aspect of it but rather look at it from a data perspective.  Essentially we are looking at collective data and how it can be effectively used to influence individuals for personal benefit rather than commercial gain. In this project, it is a key focus to explore how collective data can be integrated into a social mobile application system to encourage lifestyle enrichment for workaholics through a personalised recommendation system. 

The project aim is to have the application be able to collect the information of other users through a background data-scraping task, and use this collective data to recommend places to go to or activities (group or solo) that might interest the individual. The scraped data could be: the amount of people that have ‘checked-in’ to the event, number of people attending or the high ratings/review of the event. Users will be able to know of the collated activities in their current area, based on the past history of exploration by others. The two main data areas that we are looking at scraping are: 

1. **User related** → collecting personal information about the user such as their interest areas, and tracking their in-app behaviour (e.g. pages they visit more often, or which interest areas they tend to favor browsing first). Collective user data is also part of this data stream, meaning that the interest areas and in-app user behaviours will be considered as the collective community. This collective user data will be used to inform parts of the event selection process that event-based data scraping is unable to provide sufficient data for. 

2. **Event related** → event-based data scraping follows two paths: 
   * Scraping based on collective user data → used to scrape data for events that many users have been known to participate in. Effective for identifying trends/new popular events. This is useful when coming up with ‘new’ recommendations for users for out-of-the-box recommendations.
   * Unbiased data scraping → not influenced by any external factors. This is just compiling a list of what events exist, to form a base data pool that can be drawn from. 

The form of the solution, titled ‘In the Moment’, will be a progressive web application that users can use on both web and mobile interfaces. It differs from existing solutions such as Eventbrite, Facebook Local and Meetup as it provides dynamic, personalised recommendations to users based on their location on a local scale. ‘In the Moment’ removes the feature for users to create or host events as existing solutions already have that feature very well implemented. To retrieve event lists, event-based data scraping will be performed to compile a pool of events advertised on the various event platforms. 

Another key difference between the proposed solution and existing solutions is that ‘In the Moment’ considers user’s interests and automates filtering by cross-comparing events to select events that have the most overlap with a number of the user’s interest areas. This replaces the event selection process that users have to go through on other applications. 

Also, instead of showing all events that fall under the user’s interest the way Eventbrite and Meetup does, ‘In the Moment’ aims to provide curated recommendations for a select few events. A combination of collaborative (data-scraping from existing event sites for popular social events and popular travel sites for high rating activities) and content-based filtering (collecting user’s interest at the start and learn from their behaviours within the app) is used to address the limitation of both filtering methods. The purpose is so that for time-poor users, they can significantly reduce time spent on the filtering process and also spend minimal time selecting an event that suits their interests. 

A key feature of the recommendable activities is that apart from group social events, it also includes ‘solo’ activities that users can go to should they wish to spend quality time by themselves. This was designed with the characteristics and lifestyle habits of workaholics in mind and supported by research that explored the positive effects on leisure activities to prevent mental and physical burn-out in individuals. 

An example scenario of how the ‘solo activity’ recommendation works in a context of use is as follows: 

In the event of finding events for a user who wishes to have some time off by themselves to do an activity that falls in their comfort areas but is not sure of what they want to do just yet, they can refer to ‘In the Moment’ to show them a list of potential activities that might suit their tastes. 

How this works is that the user might have previously input into their app profile that they like _‘books’, ‘coffeeshops’, ‘quiet areas’_ and _‘cozy ambience’_ and the app will dip into the collective data to cross reference these terms against what establishments exist in a 1km radius to the user’s current location. The key here is that the app performs data scraping from trends that match the user’s interest and personality, and does not only focus on what is popular in the collective.  

For example: If the app finds that 500m away, there is a coffee shop that is known for consistently serving great coffee and that it is currently in a ‘quiet period’, then the app might notify the user with a message such as: 

`‘Hey, so we know you enjoy reading books, coffeeshops and cozy ambience! Did you know that there’s a great little coffee shop just around the corner that has really good coffee and is pretty quiet at this time? Sounds like a great place to check out with a book in hand!’`

Should the user wish to, they can then get directions that show them where the coffee shop is located or if they don’t want this activity, they can reject the recommendation and the app will show them another activity recommendation.

## 4.1 Intended Audience
The intended audience for ‘In the Moment’ is workaholics. This particular user group has been identified as they are a very much time-poor group. These individuals spend long time periods working, leaving them with minimal time for leisure and recreational activities in their lives. 

Being a workaholic means that the individual likely won’t have spent much time on recreational or leisure activities, even if they do wish too. Workaholism arises due to a number of factors, usually because of pressures such as finance, job-related expectations or fear of becoming redundant amongst many other reasons. Although being a workaholic is not something that can be fixed overnight, or might not be ‘escapable’ in the near future for some, it is still important to note that workaholics experience a high amount of social and mental isolation, as well as emotional exhaustion. As workaholism becomes routine for an individual, it becomes increasingly hard to extricate themselves from it. This cycle of workaholism leads to physical and mental burnouts, which is significantly detrimental to the overall health of the individual (Carmichael, 2016). 

Leisure and recreational activities have been found to contribute to improved health and well-being as it is therapeutic and serves as a method of prevention, coping and transcendence (Caldwell, 2005). This is why it is important for workaholics to make a conscious effort to remove themselves from their work environment for short periods of time and participate in leisure or recreational activities to help them re-calibrate mentally and socially. 

Having an improved mental and physical health makes it easier for an individual to cope with the mental frustrations of being a workaholic. Hence, participation in some form of leisure activity to provide a counter-balance to the effects of workaholism is crucial for workaholics (Goodman, Geiger & Wolf, 2016). These individuals might not have the time to organise and plan such activities, even with existing applications that offer event recommendation services. 

This raises the problem space of ‘In the Moment’, which is offering personalised, curated event recommendations dynamic to the individual’s time and location. The purpose of such personalised recommendations is to reduce the overall time involved in identifying interesting events for users who are already time-poor. By encouraging workaholics to engage in recreational activities, be in groups or by themselves, it is hoped that the individual is able to lead a more balanced and enriched lifestyle that benefits their long-term mental and physical health.

<br/> 

# 5.0 Plan of Work
![Workplan](https://i.imgur.com/ZYzsLHu.png)

### Initial Requirements and Design
During this phase, research is to be conducted to gauge user needs, requirements and preferences. This is to be done through an analysis of existing solutions of location-based social software. These solutions will be analysed, through looking into the strengths and weaknesses of each application. Further research on user context will also be conducted through use cases, personas and scenarios. These will form a context of use for the app and will allow us to develop a strong solution to their needs. 

Work will be commenced and finalised in designing the wireframes and interface mockups for the mobile application. This is done to determine the look and feel of the app before being prototyped in Adobe XD. This low fidelity prototype will be a basic simulation of features and screenflow of the app. User testing is to be carried out to develop an understanding of how users interact with the mocked features of the app. Users will be interviewed and observed during their interaction. The results from these test will be used to identify potential functionality issues and interface design problems that may arise before being programmed. 

### Prototype and Evaluation
The prototype and evaluation phase will consist of design adjustments of the low fidelity prototype and software implementation of a functional prototype. Design adjustments will be made by feedback from peers, along with user testing sessions. These adjustments would include redesigning interface screens, simplifying screen flow and exploration of additional/removal of certain functionality.

The implementation of backend end server functionality would have commenced in preparation for the high fidelity prototype. These backend functionalities include: setting up the database and integrating web scraping technology into the app. Front end design would have been finalised by this stage and would have begun being coded using HTML and CSS. The front-end UI and back-end functionality would then be integrated together to create the high fidelity prototype. This is to be made before the stand-up in the following week.

### Iteration and Evaluation
This phase will involve improving and iterating over the prototype. This is done through peer feedback from the week 11 stand-up, along with additional user testing on the high fidelity prototype. The user testing will gauge how users interact when being recommended choices tailored to their preferences. These users will ideally be from our target audience(i.e. workaholics). They will be prompted to give their thoughts on these recommendations and how the system would better tailor to their wants/needs. During this user testing, observations will be conducted to further identify any design problems.

### Final Prototype
This final phase will involve finalising the prototype to be ready for the exhibition. This will involve, fixing, adjusting and refining all design aspects and functionality. By this stage, all crucial functionalities have been implemented and designs have been completed. The final prototype will be a completed functional mobile application, fully integrated with web scraping technology and a personal recommendation system. In addition to the prototype, the promotional material will be created to provide a descriptive overview of the objective and design, of the system. 

# 6.0 Team 
### Kaira Tse Tse Wong (Project Manager, UX Lead) | [@kaira-w](https://github.com/kaira-w)
#### Strengths
Strong organizational and documenting skills, confident with conducting user research and testing. Good at task and change management, proficient with UI design and prototyping using tools like Photoshop, Illustrator, XD and Affinity Design. Also comfortable with front-end web development. 

#### Weaknesses 
Lack of proficiency in back-end programming, it is challenging for me to program complex functions. Still has much to learn for advanced front-end development. 

#### Aspirations & Goals
Although comfortable with front-end development, I hope to further improve my skills as there are some aspects to front-end programming that I am not too familiar with yet. My goal is to be more involved with data analysis and converting that into useful feedback to inform project design. 

#### Responsibility
Mainly responsible for managing the team and the project to ensure that everyone is on track. In charge of conducting any relevant background research to better understand the user and how they interact with the system. Documenting and designing user and interaction flow that helps support UI design.

<br/> 

### Tina Yao (Lead Developer) | [@TingYao3](https://github.com/TingYao3)
#### Strengths
Comfortable and familiar with both front-end (HTML, CSS) and back-end web development (JS, PHP). Very strong time management skills, making ensure that the development process is properly planned and achievable based on the limited time frame given.

#### Weaknesses 
Lack of experience with native mobile application development for IOS and Android. Also weak in code optimisation that helps to improve code quality and efficiency of the program. 

#### Aspirations & Goals
Aims to further improve my user research skills by employing with a range of different observational and experimental methodologies that helps to form a proper understanding of the user’s requirement in the context it is designed for. Furthermore, hoping to experience with a range of different investigation methods that go past the typical interview, survey and controlled laboratory testings. 

#### Responsibility
Tina will mainly be responsible for leading the development process. This includes helping develop and connect the back-end and front-end functionalities, especially rigorously testing the system for major bugs.

<br/> 

### Thi Phuong Hoa Pham (Florence) (UI Designer, Front-end Dev) | [@Hoapham97](https://github.com/Hoapham97)
#### Strengths
Comfortable with UI design and different tools for creating mockups, interfaces and design assets such as Adobe Photoshop, Illustrator, XD and After Effects. Also familiar with web front-end development.

#### Weaknesses 
Back-end programming and complex functionality to create high fidelity prototype. 

#### Aspirations & Goals
The final goal is to further both design skills and front-end programming skills. Furthermore, aims to achieve more knowledge and be familiar with back-end programming.

#### Responsibility
Florence will be responsible for designing each screen or page that the user will be interacting with. In addition, creating a cohesive style guide and ensuring a consistent style of design. In addition, she will be also in charge of the main front-end development of the system.

<br/> 

### Damian Leung (Test Lead, Back-end Dev) | [@Damian-L](https://github.com/Damian-L)
#### Strengths
Strong knowledge of backend database programming (in particular PHP), along with creating test cases and reviewing potential ways users can interact with the system. Proficient in UI design, UX research and front end development.   

#### Weaknesses 
Inexperienced in creating complex systems and programs. Advanced front end skills could be further developed.

#### Aspirations & Goals
Aims to further develop skills in backend programming and designing products for a potential audience. 

#### Responsibility
Damian will be responsible for planning and preparing all the testing activities, in particular making sure that the team has the necessary resource to execute the testing activities.  As well as contributing to analysing, reviewing and assessing the functional and user requirements as a base of the testing plan. In addition, he will also be the main back-end developer, working with PHP and SQL to connect the front end to the back end database for data collection and transfer.


# 7.0 Score Analysis
![SCORE Analysis Table](https://i.imgur.com/KuUBDRD.png?1)

### Conclusion of SCORE Analysis
The concept is effective from a system-to-user perspective but not effective at a functional/technical level because certain elements compromise or raise concerns about privacy and intruding on user data. This raises areas for further improvement for the app so that the effectiveness of the concept can be increased. As  ‘In the Moment’ aims to normalise data sharing on a systemic level, a particular area in which effectiveness needs to be achieved is the area concerning data privacy and collection.


# 8.0 References
Caldwell, L. (2005). Leisure and health: why is leisure therapeutic?. British Journal Of Guidance & Counselling, 33(1), 7-26. doi: 10.1080/03069880412331335939

Carmichael, S. (2016). Millennials Are Actually Workaholics, According to Research. Retrieved from https://hbr.org/2016/08/millennials-are-actually-workaholics-according-to-research

Dowding, K. (n.d.). Collective action problem. Retrieved from britannica: https://www.britannica.com/topic/collective-action-problem-1917157

Goodman, W., Geiger, A., & Wolf, J. (2016). Leisure activities are linked to mental health benefits by   providing time structure: comparing employed, unemployed and homemakers. Journal Of Epidemiology And Community Health, 71(1), 4-11. doi: 10.1136/jech-2016-207260

How the internet can overcome the collective action problem: conditional commitment designs on Pledgebank, Kickstarter, and The Point/Groupon websites. (2015, November 22). Retrieved from Taylor & Francis Online: https://www.tandfonline.com/doi/abs/10.1080/1369118X.2015.1109696

Jain, S., Grover, A., Thakur, P. S., & Choudhary , S. K. (2015). Trends, Problems And Solutions of Recommender System . International Conference on Computing, Communication and Automation (ICCCA2015), 995.

Keeble, R., & Macredie, J. (1998). Software agents and issues in personalisation: Technology to accommodate individual users. Personal Technologies, 2(3), 131-140. Doi: 10.1007/BF01321171

Nicholls, S. (2018, April 4). The Facebook data leak: What happened and what’s next. Retrieved from euronews: http://www.euronews.com/2018/04/09/the-facebook-data-leak-what-happened-and-what-s-next
Number of monthly active Facebook users worldwide as of 2nd quarter 2018 (in millions). (2018). Retrieved from statista: https://www.statista.com/statistics/264810/number-of-monthly-active-facebook-users-worldwide/

PITT, J., DIACONESCU, A., & BOLLIER, D. (2014). Technology for Collective Action. IEEE TECHNOLOGY AND SOCIETY MAGAZINE, 32. Retrieved from https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=6901326

What is Collective Data Collection. (n.d.). Retrieved from IGI Global: https://www.igi-global.com/dictionary/collective-data-collection/4475

Zilca, R. (2016). Why Your Late Twenties Is the Worst Time of Your Life. Retrieved from https://hbr.org/2016/03/why-your-late-twenties-is-the-worst-time-of-your-life