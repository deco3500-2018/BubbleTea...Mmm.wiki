# Designing the Database
The database needed to be filled with various kinds of events and activities. These activities/events needed to suit a vast audience with various interests and hobbies. 

Firstly, a selected number of interest categories were chosen.These interest categories were designed to be quite broad so that everyone would have an interest in at least one of these categories.  This interest table included:
* Music
* Art
* Fitness
* Cooking
* Food
* Animals


A second table needed to be made to ask the user what they felt like doing today. These categories were mostly designed for the user to go out and experience the world around them. This was because we wanted to give our users to opportunity to socialize with others, while giving them an activity/event they enjoy. This category selection included:
* Outdoor
* Events
* Food
* Drink
* At home activities

# Populating the Database
The database needed to cover a wide area. 
1. Each interest category needed to have at least one of each category selection. This was the database needed to always give a recommendation, regardless of what the user chooses. 

2. Each recommendation needed to take in account the user's current time. For example, the system cannot recommend the user to go bird watching, if the time is 11pm at night. This ensures that the recommendation is dynamic based on the user.
 
3. As the user has to input their amount of free time they have, the system has to ensure that the recommendation always has to be, at most, less than their given time. This time frame also needs to take into account their travel time to the event. In designing this database, we made the assumption that the user has a vehicle to travel.  

4. The database needed to be populated enough so that, regardless of the time and location, would always give an activity or event, based on their interest

