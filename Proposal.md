# 1.0 Project Introduction - In the Moment
The project addresses the theme of ‘Collective Action’ in particular ‘Collective data collection’ and interprets it in the context of event and activity recommendation to encourage lifestyle enrichment.  ‘In the Moment’ is a mobile application that uses collective data to drive personalised event and activity recommendations for individuals based on their location and selected areas of interest. It builds upon existing event recommendation models on sites such as Facebook Local and Meetup, and takes it one step further in using collective data to curate a selection of activities to the user. It primarily focuses on collecting user data to inform recommendation choices, and supplements the recommendation-generation process with web-scraping technology. 


# 2.0 Domain/Problem Space

## 2.1 Defining Collective Action
Collective Action

_Describe your domain/problem space, using work from the Domain Research to support and illustrate your discussion._

## 2.2 Problem Space

# 3.0 Design Opportunity

## 3.1 Exploration of Problem Space

## 3.2 Existing Designs

### Meetup ([Website](https://www.meetup.com/en-AU/))
Meetup is a website and mobile application that provides a common platform that allows its users to schedule and be informed about group events that align with their areas of interest. The two major functions of Meetup is to help potential participants find a meetup that interests them, and allowing hosts to create meetup events. The events that are typically found on Meetup is more informal and generally non-commercial, and is usually geared towards social group activities. Meetup also has the feature of recommending events based on the interests input by the user in their profile. 

Meetup has a number of downsides, which include: 
1. The lack of filtering available when showing users events. The events are presented as a collective, with numbers typically ranging in the hundreds and no way to filter out events further to ease the selection process for the user. The only filters offered only serve to rearrange the events listed in different orders. 
<br/>![Point 1](https://i.imgur.com/4a2GkmNl.png)

2. Users are not given the option of selecting more than one meetup category, making it harder for users to find events that overlap in multiple areas of interest. 
<br/>![Point 2](https://i.imgur.com/uVO37Wxl.png)

3. Meetup is region-based and does not give users the option of finding events on a local scale. Users can only input their general location by inputting their City, meaning that users cannot find events that are near them locally nor can they sort events by distance to them.
<br/>![Point 3](https://i.imgur.com/fq6pFERl.png)

4. Does not consider the user’s location when making recommendations. This means that the user has to spend additional time and effort trawling through the recommendations given simply because these recommendations are not dynamic to the user’s location. 

### Eventbrite ([Website](https://www.eventbrite.com.au/)) 
Eventbrite is one of the world’s largest event platform, that aims to allow anyone to create, share, find and attend events that “fuel their passions and enrich their lives.” It is a perfect example of an existing design that tries to tries to create a match between the type of event that the user is interested in with the event currently offer near them. 

In particular, Eventbrite is targeted towards two main users:
* The host -  providing a platform to build, manage and grow their events. Providing commercial packages that allow them to sell their tickets and boost sales.
* The individual - people who are looking for events near them, providing them the opportunity to find and buy tickets to popular event near them 

Eventbrite is commonly praised for its minimalistic and user friendly interface; in particular with its simple signup and registration process. However, It is clear that main goal of eventbrite is for commercial and marketing purposes with various drawbacks such as:

1. When first enter the site, the user is immediately presented with a search bar that leads user to search for particular event name or  category they are interested in. It is incredibly useful for users who have particular event in mind; however, for users who are just looking to find interesting events, it presents an overwhelming list of events near the user’s current location without any consideration of the individual preference or need.
<br/>![Point 1](https://i.imgur.com/88P9KR5l.png)

2. Additionally, it also lacks in any information on the popularity of the event or what the collective thinks of it, thus making it difficult for the individual to choose between all the choice presented for them.  This is clearly evident in the event specific page where only it only offers informative information about the event with the main goal of leading the user into clicking on the “tickets” button using its contrasting colour choices.
<br/>![Point 2](https://i.imgur.com/iAsgdLsl.png)

3. Eventbrite also offers the most basic level of recommendation system where it learns from the past behaviour of users within the site. After you clicked on a particular event and goes back to the home page, the system will immediately recommend event offered by the same host of the visit you had just viewed or under similar tag. This is due to the small poor of data it can use for recommendation choices, as it isn’t linked with any social media sites and the system is unable to cope with the changing user preference and keeping up with popular trends.
<br/>![Point 3](https://i.imgur.com/7BUZdgul.png)

### Facebook Local ([View on iTunes](https://itunes.apple.com/au/app/facebook-local/id1153443320?mt=8)) 
Facebook Local is an mobile application that takes advantage of all the data that Facebook collects about its users and their friends to recommend events as well as nearby services near them, with their slogan of _“powered by the people you know and trust.”_ This is a great example of a system that takes uses both content-based and collaboration-based recommendation system. 

<br/>![FB Local](https://i.imgur.com/BmcGs0b.png)

This is because in contrast to Eventbrite, it have a large amount of data for the recommendation system to collect from and can present very personalised recommendation on events that are trending nearby base on what most of the user’s friend on facebook interested. 

On the apple app store, the app have the average rating of 3.3 stars suggesting it has potential but still comes with various drawbacks with two noteworthy reviews with the related drawbacks below: 

1. _“Needs a filter for whether kids are welcome at public events.”_

One common critique of the Facebook Local is the missing filter for kid friendly event, as the system only recommend event that they believe the user of the phone or friends are interested in but not who they will be going with. Thus showing the lack of understanding in the user’s need and forcing the collective action without much consideration of the individual circumstances when attending these recommended events.

2. _“The ability to create custom push notification reminders for when any, or when a particular event is coming up is very much needed, for instance 2, 3, 4, 5 hours notice and/or each morning before an event starts, as at the moment Facebook only reminds everyone exactly one hour before an event starts, and for most people this is just simply not enough time to actually realise the event is on, get ready, organise travel and actually get to the event on time!”_

Another major downside of this app reinforced by the review above is the poor notification system. Where it doesn’t consider the location where the user are at an doesn’t properly remind user at the right time to ensure they can attend the event on time.  


### Overview
In connecting the analyses above together, a number of common issues that were identified across all three of the applications were highlighted. One of the main issues is the overwhelming amount of choices presented to the user, with all three services trying to recommend as many events that matches the user’s needs. This focus on quantity not quality can lead to cognitive overload for users, making it extremely difficult to look for particular events without first having to scroll through hundreds of recommendations. 

The second issue is the lack of personalisation to user’s current location, recommending events that is too far away or too late to go to. The last issue is the heavy focus on ‘social events’, forcing the collective action without much consideration of the individual. (i.e. rather than going to an event that all their friends are going to, the user might just want to spend some quality time outside by themselves) Thus this leads the chance to address these issue with “In the Moment”.


| Application     | Positives     | Drawbacks |
| :-------------: |:------------- | :----------------- |
| Meetup          | - Recommendation based on user interest <br/> - Interest areas are very specific and well expressed in the tags <br/> - More on social than commercial events |  - Lack of event filters <br/> - Region-based instead of local, area range is too broad to be fully useful <br/> - Overloading user's cognitive load due to excessive choices presented <br/> - Recommendation not dynamic to user's location|
| Eventbrite      | - Clear and intuitive user interface for hosting event. <br/> - Simple registration process, only need email and password. <br/> - Recommendation dynamic to user’s location | - Lack of personalised recommendation <br/> - Overloading user’s cognitive load due to excessive choices presented <br/> - Lack in data for the recommendation to promote unique events <br/> - Mostly focus on commercial events <br/> - Missing collective thoughts on the event. (i.e. rating) |
| Facebook Local  |  - Personalised recommendation based on what event user’s friend on Facebook is going to. <br/> - Notification system 1 hour before the event is happening <br/> - Has a Calendar function where users can import phone calendars and also view all their upcoming events. <br/> - Allows users to change their location so that the event recommendations are updated to suit the user’s new location. <br/> - Recommendation dynamic to user’s location | - Lack of detailed personalised recommendation on the user’s interest and circumstances <br/> - Lack in dynamic notification based on user’s location and the event’s location |

<br/> 

# 4.0 Project Aims
The theme that this project aims to explore and make use of is collective action. We have chosen to focus less on the physical aspect of it but rather look at it from a data perspective.  Essentially we are looking at collective data and how it can be effectively used to influence individuals for personal benefit rather than commercial gain. In this project, it is a key focus to explore how collective data can be integrated into a social mobile application system to encourage lifestyle enrichment for workaholics through a personalised recommendation system. 

It is a project aim to have the application be able to collect the information of other users through a background data-scraping task, and use this collective data to recommend individuals places to go to or activities (group or solo) that might interest the individual. Users will be able to know of the collated activities in their current area, based on the past history of exploration by other individuals. 

The form of the solution, titled ‘In the Moment’, will be a progressive web application that users can use on both web and mobile interfaces. It differs from existing solutions such as Eventbrite, Facebook Local and Meetup as it provides dynamic, personalised recommendations to users based on their location on a local scale. ‘In the Moment’ removes the feature for users to create or host events as existing solutions already have that feature very well implemented. To retrieve event lists, data scraping will be performed - the proposed solution is designed to make use of existing data in this manner. 

Another key difference between the proposed solution and existing solutions is that ‘In the Moment’ considers user’s interests and automates filtering by cross-comparing events to select events that have the most overlap with a number of the user’s interest areas. This replaces the event selection process that users have to go through on other applications. 

Also, instead of showing all events that fall under the user’s interest the way Eventbrite and Meetup does, ‘In the Moment’ aims to provide curated recommendations for a select few events. A combination of collaborative and content-based filtering is used to address the limitation of both filtering methods. The purpose is so that for time-poor users, they can significantly reduce time spent on the filtering process and also spend minimal time selecting an event that suits their interests. 

A key feature of the recommendable activities is that apart from group social events, it also includes ‘solo’ activities that users can go to should they wish to spend quality time by themselves. This was designed with the characteristics and lifestyle habits of workaholics in mind and supported by research that explored the positive effects on leisure activities to prevent mental and physical burn-out in individuals. 

An example scenario of how the ‘solo activity’ recommendation works in a context of use is as follows: 

In the event of finding events for a user who wishes to have some time off by themselves to do an activity that falls in their comfort areas but is not sure of what they want to do just yet, they can refer to ‘In the Moment’ to show them a list of potential activities that might suit their tastes. 

How this works is that the user might have previously input into the app that they like ‘books’, ‘coffeeshops’, ‘quiet areas’ and ‘cozy ambience’ and the app will dip into the collective data to cross reference these terms against what establishments exist in a 1km radius to the user’s current location. The key here is that the app performs data scraping from trends that matches the user’s interest and personality, and does not only focus on what is popular in the collective. 

If the app finds that 500m away, there is a coffee shop that is known for consistently serving great coffee and that it is currently in a ‘quiet period’, then the app might notify the user with a message such as: 

`‘Hey, so we know you enjoy reading books, coffeeshops and cozy ambience! Did you know that there’s a great little coffee shop just around the corner that has really good coffee and is pretty quiet at this time? Sounds like a great place to check out with a book in hand!’`

Should the user wish to, they can then get directions that show them where the coffee shop is located or if they don’t want this activity, they can reject the recommendation and the app will show them another activity recommendation.

## 4.1 Intended Audience
The intended audience for ‘In the Moment’ are workaholics. This particular user group has been identified as they are a very much time-poor group. These individuals spend long time periods working, leaving them with minimal time for leisure and recreational activities in their lives. 

Being a workaholic means that the individual likely won’t have spent much time on recreational or leisure activities, even if they do wish too. Workaholism arises due to a number of factors, usually because of pressures such as finance, job-related expectations or fear of becoming redundant amongst many other reasons. Although being a workaholic is not something that can be fixed overnight, or might not be ‘escapable’ in the near future for some, it is still important to note that workaholics experience a high amount of social and mental isolation, as well as emotional exhaustion. As workaholism becomes routine for an individual, it becomes increasingly hard to extricate themselves from it. This cycle of workaholism leads to physical and mental burnouts, which is significantly detrimental to the overall health of the individual (Carmichael, 2016). 

Leisure and recreational activities have been found to contribute to improved health and well-being as it is therapeutic and serves as a method of prevention, coping and transcendence (Caldwell, 2005). This is why it is important for workaholics to make a conscious effort to remove themselves from their work environment for short periods of time and participate in leisure or recreational activities to help them re-calibrate mentally and socially. 

Having an improved mental and physical health makes it easier for an individual to cope with the mental frustrations of being a workaholic. Hence, participation in some form of leisure activity to provide a counter-balance to the effects of workaholism is crucial for workaholics (Goodman, Geiger & Wolf, 2016). These individuals might not have the time to organise and plan such activities, even with existing applications that offer event recommendation services. 

This raises the problem space of ‘In the Moment’, which is offering personalised, curated event recommendations dynamic to the individual’s time and location. The purpose of such personalised recommendations is to reduce the overall time involved in identifying interesting events for users who are already time-poor. By encouraging workaholics to engage in recreational activities, be in in groups or by themselves, it is hoped that the individual is able to lead a more balanced and enriched lifestyle that benefits their long-term mental and physical health.

<br/> 

# 5.0 Plan of Work

### Initial Requirements and Design

### Prototype and Evaluation

### Iteration and Evaluation

### Final Prototype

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
Comfortable and familiar with both front-end (HTML, CSS) and back-end web development (JS, PHP). Very strong time management skills, can make ensure that development process is properly planned and achievable based on the limited time frame given.

#### Weaknesses 
Lack of experience with native mobile application development for IOS and Android. Also weak in code optimisation that helps to improve code quality and efficiency of the program. 

#### Aspirations & Goals
Aims to further improve my user research skills by employing with a range of different observational and  experimental methodologies that helps to form a proper understanding of the user’s requirement in the context it is designed for. Furthermore, hoping to experience with a range of different investigation methods that go past the typical interview, survey and controlled laboratory testings. 

#### Responsibility
Tina will mainly be responsible for leading the development process. This includes helping develop and connect the back-end and front-end functionalities, especially rigorously testing the system for major bugs.

<br/> 

### Thi Phuong Hoa Pham (Florence) (UI Designer, Front-end Dev) | [@Hoapham97](https://github.com/Hoapham97)
#### Strengths
Comfortable with UI design and different tools for creating mockups, interfaces and design assets such as Adobe Photoshop, Illustrator, XD and After Effects. Also familiar with web front-end development.

#### Weaknesses 
Back-end programming and complex functionality to create high fidelity prototype. 

#### Aspirations & Goals
Final goal is to further both design skills and front-end programing skills. Furthermore, aims to achieve more knowledge to familiar with back-end programming.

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

# 8.0 References



