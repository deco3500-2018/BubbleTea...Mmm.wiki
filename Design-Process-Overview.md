# Poster & Additional Materials
The main exhibition material is the informative poster where it describes every aspect of that application such as the form of the solution, problem space, target audience and working process. The design went through many iterations to come up with the final design. The informative poster design for “In The Moment" is a combination of information, data and visual elements. The colour scheme is not exactly the same as the logo design, however, it is the variation of those 2 main colours in the logo design. The poster design went through quite a few iterations in terms of visual layout design and constructing information. For more information about the poster design, please click the link below for more details. 

Link: https://github.com/deco3500-2018/BubbleTea...Mmm/wiki/WEEK-13-Design

## Poster

![](https://i.imgur.com/SmgMp6P.png )

## Brochure
![](https://i.imgur.com/MgmKCYp.png )

# Prototype-related
## Prototype Links
1. XD prototype used for the user testing in Week 11: https://xd.adobe.com/view/a2871615-a105-4196-4a13-d6d34a3d3823-d4b6/
2. Final, proof of concept prototype as exhibited in the Week 13 showcase: https://inthemoment.uqcloud.net/ 

## Deployment & Instructions
### Deployment Instructions (Going Live)
These instructions are written for a UQ-based deployment, and have been condensed to cover just the main steps required. The full deployment guide (including instructions for external deployment on external servers) can be read in the [detailed deployment and installation guide in our readme.md page](https://github.com/deco3500-2018/BubbleTea...Mmm#deployment--installation-guide)

With a valid UQ account, In the Moment can be deployed through UQ cloud. 
1. A web project zone will need to be set up ([follow these instructions](https://help.eait.uq.edu.au/smartos/)) 
2. The source code needs to be transferred to the zone via FTP software like Filezilla. 
3. Import the inthemoment.sql file to phpmyadmin dashboard on the UQ zone you had just set up. (Note please change the start.php to your phpmyadmin account)

**Important app viewing instructions** - In the Moment is designed to be a mobile application and has not yet been optimised for PC viewing, for the best experience please view the app on mobile.


### Walkthrough
These usage instructions are for the proof of concept prototype that is accessible through the following URL: https://inthemoment.uqcloud.net/ 

1. UQ Signin - first enter your UQ login details in order to get access to the rest of the application’s pages. 

2. Login - Enter your name and submit to be logged into the app. 

3. Tutorial - a tutorial introducing users to the process they will follow when using the application’s recommendation system. 

4. Persona Selection - Select a persona that best represents you. 

5. Interest Selection - The interest selection page the last step of the setup process and users are presented with a number of dynamically generated ‘interest’ boxes. You are allowed to choose between minimum one to all the displayed options. 

7. Start - to start the recommendation process, you will need to first tap on the blue start button located in the middle of the footer bar. 

8. Input time - After inputting a number the user will be taken to a second page which asks them to select activity categories that interests them. 

9. Select activity categories - this page shows you various activity categories that you can select, depending on what you feel like doing. The category selection allows you to select more than one category.

10. Browse through provided options - the system will compile a pool of recommendations to present to the user in a card format. You will be able to swipe through these cards and select an activity that interests you.

11. Viewing selected option - the user will be shown a card containing information for their selected activity. 

12. Time tracker - The graph on the homepage will adjust the appropriate column to reflect the increased free time you has spent. 

14. Account (Logout) - This page has a logout button at the bottom for users to click in order to log themselves out of the app. (Note: Once you had signed out, the app will not store your previous username, interest etc. Therefore if you go back to the app, you have to go through the whole process of setting up a persona, interest etc.)

To read the full walkthrough of how to use In the Moment, please refer to the [walkthrough section in the readme.md page](https://github.com/deco3500-2018/BubbleTea...Mmm#using-the-application-walkthrough).

# Project Summary
Workaholics are time-poor individuals, spending long periods of time with little time for recreational activities. This prolonged working time can have detrimental health effect on the individual. Our research suggests that recreational activities contribute to improved health and well-being. The project encourages workaholics to take part in recreational activities, to put their mind off work. 

When the individual has some free time, they can use the app to be recommended an personalised activity to complete. This gives them a quick suggestion of an activity/event they can accomplish during this free time. The idea is to use the user’s location as a way of giving them an activity. This ensures that different recommendation choices would be given, based on where they are. The app is specifically designed to be mobile, ensuring that the user can use the app anywhere, at any time.  

# Design Process
## Overview of Design Process
![](https://i.imgur.com/9OcqG78.png)

### Initial Idea

We started with an initial idea that embodied most of the functionalities, in particular, personalised event and lifestyle recommendation, as described in our proposal and research. The design was primarily inspired by other existing solutions, such as Eventbrite and Facebook Local. This initial idea is described in the project proposal document, which can be found [here](https://github.com/deco3500-2018/BubbleTea...Mmm/wiki/Proposal)
![](https://i.imgur.com/WssceYf.png)

### Evolution of Idea

In the Moment underwent various changes during the development based on feedback gathered from user research, testing and stand-ups. These changes were made to improve the usability and user experience of the application because it was very difficult to pin down a way in which the recommendation process could be put forward to the user so that it didn't come across to them as cumbersome. 

#### Initial Refinement

After a rough design of the app has completed, the team conducted a face-to-face user research with workaholics (https://github.com/deco3500-2018/BubbleTea...Mmm/wiki/WEEK-8---Research) to further understand their needs and requirements. In particular, the result of the research highlighted various possible addition of the app, the team has incorporated into our next iterations of the app. This includes:

* Additional of a time management system (free time v.s. Work time tracker)
* Low Barrier of Entry of all the activities and recommendations
![](https://i.imgur.com/2Yj5Xsi.png)

#### Week 9 Stand-up

The team received valuable feedback from the stand-ups. The design of the app didn't feel unique or introduce any new features aside from personalised recommendations. With existing solutions already providing these features, our app needed to be more distinct. From this, the design had undergone a major change in shifting from creating an event/ lifestyle search application to focus more on personalised, “in the moment” lifestyle recommendations. (i.e. pushing recommendation based how much free time you have currently). This led to giving recommendations based on your time rather than just your interests. 

![](https://i.imgur.com/gMZFuks.png)
![](https://i.imgur.com/Ssp6tLR.png)

#### Week 11 Stand-up

The main feedback received from the stand-up was that the new direction we are going for is interesting but can be further improved. Two important issues that the tutors had raised was how does social and mobile fits into our current design? Is there enough time (2 weeks) to finish all the functionalities that we proposed? Our solution was to consider how much free time user currently have while incorporating the user location. Is it possible for them to travel or complete the activity based on the free time they have? (e.g if the user is at UQ and only have 10 minutes of free time, the app will only recommend activity and places near UQ, not in the city) Due to the oncoming deadline before the showcase,  the team decided to code the main functionalities (e.g providing a personalised recommendation based on their interest, location, time) and mock all the other less essential features. (e.g exploring all possible recommendations available in the app, user/ social media login, register)

#### Final Refinements

Drawing from all the feedback and research we gathered throughout the semester, our final refinement of In the Moment included:
* Focused on ‘flat design’ UI - this is due to the time limitation we have and the difficulty of sourcing high-quality open-license images without any watermarks.
* A simple name input to use the app - this is done so that users don’t have to go through the long and unnecessary process of registering an account. Also due to the limitation of Facebook API, unable to retrieve user interest unless the project has been approved by Facebook.  This ensures that the app is still personalised to some extent when the user is interacting with the application, having targeted message such as “Welcome [name]”, “Hi [name]” etc.
* The addition of personas to quickly gather the interests of the user. This was a more simple easier way of retrieving user data rather than the tedious process of selecting all of their possible interests. 
* Start button to begin the recommendation process - this way we give users a very clear starting point and let them know exactly when they are beginning the recommendation process. By letting users engage with each step of the process allows the system to provide them with options that they might like more whilst also being able to leave out recommendations that they aren’t going to be interested in. 
* Breaking the recommendation process down into a few simple but specific steps - this way it makes it easier for users to follow and understand how the application builds the process. By breaking the process down into steps such as ‘inputting time’, ‘select activity categories’ etc, the system can then allow the user to ‘go back’ and change their inputs. By allowing users to perform ‘undo’, the system is more user-friendly as it is flexible and able to adapt to the user’s decision changes. 
* Added/ mocked new pages such as the ‘Account’ and ‘Explore’ page so that the app user can still navigate through various sections of the app. Despite not been mostly functionality, giving them a sense of how the page will look like and how they can interact with it. 
* Refinement of minor elements and functionality to better support main functions, in particular, error preventions such as:
    * Error messages
    * Dialog popups 
    * Form validation

![](https://i.imgur.com/eJP7daU.png)

# Roles

**Kaira Wong**  |  @kaira-w

_Project manager, UX researcher, primary front-end dev_

As the primary front-end developer, I was responsible for building the front-end of In the Moment. As the project manager, mainly responsible for overseeing the project as a whole to make sure that things are running smoothly for the team and that deliverables are handled appropriately. As a UX researcher, I was responsible for approaching our target audience and working with them to learn more about what workaholism is and what it means for them in their day to day life. Documentation of design iterations, user research and general work progress was also part of my duties in the team. 


**Tina Yao**  |  @TingYao3

_Research, primary backend dev (database and code)_

As the primary backend dev, I was mainly responsible for researching and building all of the back-end functionalities of In the Moment. In addition to the back-end development, I also helped with revising the prototype based on feedback gathered from the user testing and standups. 


**Damian Leung**  |  @Damian-L

_Backend dev, database_ 

As the backend database developer, I was primarily responsible for building the entries in the database. This included building various personas, events and recommendations. My job was to ensure that the user would always get various sets of recommendations depending on their interest/category selection. I researched into specific details of each recommendation and populated the database with appropriate data. Rigorous testing was involved in ensuring that the database was outputting a wide selection of recommendations. 

**Florence Pham**  |  @Hoapham97 

_UI and graphics designer_

As a UI designer, for the first half of the project, I was primarily responsible for creating wireframes and initial layout structure of the concept. Also in charge of conducting UI research on how to align and design the composition of different elements. For the next half of the project, was mainly responsible for creating exhibition materials for the demonstration such as posters and brochures. 