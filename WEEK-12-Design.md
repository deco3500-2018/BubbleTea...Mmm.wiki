# Deciding mocked vs. fully coded components
Based on the feedback we received from the tutors and the limited time constraint we have before the showcase, it is clearly evident it is impossible to achieve all functionalities before the showcase. As a result, the team made to decision to mock some aspects of the app and focus coding only the essential functionalities of the application.

Below are functionalities within the app and the team decision to mock or code it:

**User Interest**

Originally, we planned to get the user's interest based on data gathered from their social media account, e.g. facebook using their publically available API. However, one problem that we faced was that Facebook doesn't allow to get people's interest unless the app has been approved. We thought of creating a demo facebook account with a default set of interests.

Answer: The issue with the original plan is that when people are interacting with the prototype, they might lose connection with the demo persona, don't feel as engaged in the recommendation is base on their own interest. Therefore we decided to have a set of personas that the user can choose from and with some default interest that the user can also choose from. This is decided so that the interest is still somewhat relevant to the user who is using the app.

**Generating recommendation**

Before we planned to get the recommendation through data scraping from other event sites. However, a number of issues arise with this plan: How can we deal with the slow data scrap process? What sites can we scrap for activity recommendation? 

Answer: Rather than relying on the slow data scraping process, the team made the decision to hard code the recommendation into the database, however dynamic filter out a recommendation and display it based on time, location, interest category. This way it is still dynamic when the user is interacting with it, but the event information won't as accurate and reliable than scrapping from official websites.

**Generating stats**

A key feature we planned within the app is to include a free time tracker that presents users how much free time they have every day. Our previous mockup displayed this information through a pie chart based on user's input on their work and free time every time they opened the app. However, this can be very intrusive and if it is not included how can we determine how much free time they have?

Answer: Collecting the free time user had entered when they wanted a recommendation and add it back to the chart when they go back to the home page. This is done so that time tracker doesn't need the user to remember back exactly how much free time they had the day before and it still so what accurate as it is based on user's own input.

**Social and mobile**

The main brief of this project is to design something that is mobile or social or both. As the idea has changed quite dramatically from our original proposal and now we need to question, it is still social or mobile?

Answer: For mobile, the recommendation should also consider user's location. As the app will be showcased at UQ, the team decided to hardcode the location at UQ, so we only need to consider recommendation near UQ. However the team is still unsure how to incorporate the social part into our application.

**Explore**

One thing issue with our current design is the linear workflow, the user cannot do much aside from input their free time and getting the recommendation. Rather than throwing our original design completely, the team decided to incorporate back the explore functionality for the user to search for specific event and activities without much consideration on their current time and location.

Answer: Fully mock all the explore functionality to just have the rough interface. This decision is made as this is not an essential part of the app but should be still included so that user can see there is another function of the app aside from just providing a personalised recommendation. 

# Updating UI layout
![](https://i.imgur.com/oXcSy9Z.png)
Based on our decision to mock some aspects of the app, the UI has also been redesigned in consideration with our changed and feedback gathered from the previous user testing. 

Below are some descriptions and justifications on the major changes:
- Remove the time input at the start and redesign the registration to the app to a simple name input form. Then they have to go through the process of choosing a persona, selecting interests in replacement of facebook login.
- Changing the home page to include an icon that represents the current user's state based on how much free time the app had collected. It is included as the result of user testing revealed that the user didn't recognise the index page as a home page so having more personalised element will help to further emphasise the home as the dashboard of their free time. 
- Removing the specific or random activity selection as result from the user testing suggested that the user didn't see the difference between specific and random as the app still present a list of categories no matter what they chose. 
- Additional of an explore and profile page to make the app look more complete with different areas you can go to other than just building a recommendation.
