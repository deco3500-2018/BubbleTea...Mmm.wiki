# Front-end

# Back-end
## Designing the Database
The database needed to be filled with various kinds of events and activities. These activities/events needed to suit a vast audience with various interests and hobbies. 

Firstly, a selected number of interest categories were chosen. These interest categories were designed to be quite broad so that everyone would have an interest in at least one of these categories.  The interest table included:
* Music
* Art
* Fitness
* Cooking
* Food
* Animals


A second table needed to be made to ask the user what they felt like doing today. These categories were mostly designed for the user to go out and experience the world around them. This was because we wanted to give our users to opportunity to socialize with others while giving them an activity/event they enjoy. This category selection included:
* Outdoor
* Events
* Food
* Drink
* At home activities

# Populating the Database
The database needed to cover a wide area. 
1. Each interest category needed to have at least one of each category selection. This was the database needed to always give a recommendation, regardless of what the user chooses. 

2. Each recommendation needed to take into account the user's current time. For example, the system cannot recommend the user to go bird watching, if the time is 11 pm at night. This ensures that the recommendation is dynamic based on the user.
 
3. As the user has to input their amount of free time they have, the system has to ensure that the recommendation always has to be, at most, less than their given time. This time frame also needs to take into account their travel time to the event. In designing this database, we made the assumption that the user has a vehicle to travel.  

4. The database needed to be populated enough so that, regardless of the time and location, would always give an activity or event, based on their interest

## Specific activity information + map
In order to ensure In the Moment has both place and activity recommendation, there is two main type of recommendation page to display it.

![](https://i.imgur.com/isJ4kTK.png)

Both display detail of the recommendation retrieved from the database:
- For places: Retrieve the latitude and longitude of the place, display it on a map (using google map API) with the rough direction on how to get to it from user's current location. (Hard coded the start location at UQ and uses google's direction service)

## Use of ajax than form
Originally, the user's interest is posted from the selection page to the next page and then store it within the session. However, the issue with that particular approach is that the form has to be resubmitted if the user goes back to the previous selection page. In order to avoid this from appearing, Ajax is used as a replacement, when the user submits their input, send the value to ajax to another PHP page that only deals with the storage of the input to the session.

```
-- JS file --
$.ajax({
   url: 'session.php',
   type: 'post',
   // send a key and value input to session php 
   data: {"callAddName": username},
   success: function (data) {
      // redirect to the next page
      document.location.href = "personas.php";
   },
   error: function (data) {
      console.log("error");
      console.log(data);
   }
});

-- PHP file --
// check if the value callAddName is set, if so store its value to session
if (isset($_POST['callAddName'])) {
   $_SESSION["username"] = $_POST['callAddName'];
   echo $_POST['callAddName'];
}
```

## Time tracker update
Lastly, one issue raised in our previous design is that it is losing the social aspect of the brief. Originally, the data is scraped from collective option from other popular event sites, eventhough this still be evident in our current design. (Displaying the most popular links/ youtube video of the specific activity). However, it is some what lose as the recommendation is hard coded into the database. In order to further incorporate the social aspect into In the Moment, it is decided to include a second column as a comparison to the average of how much free time other users are spending. 

In regards to updating user's free time, it is done through session the time that user has inputted for their recommendation and if they go back to their home page it will be added to another session variable of total time. (in hours)

`$_SESSION['totalTime'] = $_SESSION['totalTime'] + $_SESSION['time']/60; `

 Lastly dynamically display the total time value to their current day. (Hardcoded to Wednesday)

![](https://i.imgur.com/YRMYTcJ.png) 

