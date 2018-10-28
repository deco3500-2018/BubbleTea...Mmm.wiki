# Index page
In Week 10, development work started for the application. As the app is planned to be a progressive web app, we looked for a UI library that would work well with mobile web apps. As such, we found Onsen UI, which is a frontend library that supports styling for mobile web applications. 

For the index page, there was no set purpose or content to the page just yet as the team was still hashing out the system flow of the app. The main purpose of making an index page at this point is just to get a feel of how the Onsen UI library works. 

So, Onsen UI has a ['Playground'](https://onsen.io/playground/) that shows users worked examples (a bit like Codepen) of how elements can be implemented. 

After looking through some examples and documentation, some main points that need to be followed when using Onsen-UI was noted: 
1. In order to get Onsen-UI working, the following css and js scripts must be linked in the head element: 
   `<link rel="stylesheet" href="https://unpkg.com/onsenui/css/onsenui.css">`

   `<link rel="stylesheet" href="https://unpkg.com/onsenui/css/onsen-css-components.min.css">`

   `<script src="https://unpkg.com/onsenui/js/onsenui.min.js"></script>`
2. After the `body` tag in a HTML document, all elements that should be rendered in the space of the page must be wrapped inside the `ons-page` tag as that is essentially the page wrapper that allows elements to be rendered inside the space of a page. 
3. Most of the onsen-ui elements use a `ons-` prefix to so most of the usual html tags will require this prefix to be in place in order to have the onsen ui styling. 

Just as something to jumpstart users in the process of using Onsen UI, they provide a [Kitchen Sink example](https://onsen.io/playground/?framework=vanilla&category=common%20patterns&module=kitchensink) page that contains many of the features that belong in the Onsen UI components library. 

Onsen-UI can be used with AngularJS, Vue and React but for our application, just the CSS+JS version should be adequate. 

The intention is that the front end will be developed using the Onsen UI styling properties but the back-end will use PHP to power the required functionalities. 

# Designing the database
The database needed to be filled with various kinds of events and activities. These activities/events needed to suit a vast audience with various interests and hobbies. 

Firstly, a selected number of interest categories were chosen.These interest categories were designed to be quite broad so that everyone would have an interest in at least one of these categories.  This interest table included:
* Music
* Art
* Fitness
* Cooking
* Food
* Animals

A second table needed to be made to ask the user what they felt like doing today. These categories were mostly designed for the user to go out and experience the world around them. This was because we wanted to give our users to opportunity to socialize with others, while giving them an activity/event they enjoy. If the user did not wish to socialize, the user always had the option to choose at home activities. This category selection included:
* Outdoor
* Events
* Food
* Drink
* At home activities

Designing the database was a complicated task. For each recommendation, the database needed to take into account: travel time, user input time and start time/end time of the event/activity. The travel time was the amount of time needed to arrive at the event. In constructing the travel time variable, we made the assumption that the user always had a car to travel to destinations. If the user had a different transportation mode, this variable would be quite complicated, as we would also need to take into account public transport times. These times could also vary from day to day and time of the day. We felt it was not necessary giving the user the option to select their transport mode. Thus we made the assumption that workaholics had a vehicle to drive to destinations. 

The user input time, was the free time value of the user. Each recommendation had a set time for which the user should stay at the event/activity. If the event/activity only lasts for 10 mins and the user has 3 hours of free time, the system would not recommend this activity. This was to ensure that the database would always recommend an activity that would attempt to use up all of the user's free time. It also ensures that the user would get the most value out of their free time. Each recommendation also had a start and end time in which the event/activity would last. The system would never recommend an an activity outside of this time range. The system would take into account the travel time as well, to ensure that the event doesn't end before the user actually arrives. 
