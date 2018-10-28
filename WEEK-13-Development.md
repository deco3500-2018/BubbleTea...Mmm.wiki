# Front-end
## Designing the Explore Page
Secondary pages that makes the application feel more complete in use were added in so that the prototype feels more interactive and realistic, and less like a purpose-built prototype with only bare-bones features. 

One of the pages that was built is the 'Explore' page, which is for users to visit if they just wish to browse through activities without wanting to go through the entire recommendation process. 

![explore](https://i.imgur.com/qxG3EnNl.png)

As can be seen from the image above, the Explore page is split into 3 distinct elements: 
1. The search bar
2. A 'For you' section
3. A 'Popular activities' section

The _search bar_ is there to allow users to search for activities that they might wish to know more about by themselves. Whilst the current prototype does not have the search function actually working (so users are able to input text into the search field but the code does not support 'searching'), the plan is that a further developed version of the application would be able to let users search for activities by keywords. 

The 'For you' section shows a selection of 3 different activities (currently hardcoded to persona #3's recommendation pool) that should be dynamic to the persona that the user has selected. It is there just to offer users an 'easy browsing' option, in case they they would like to just explore what's out there instead of going through the whole recommendation process. This section offers a casual, much less curated selection of activities. 

The 'Popular activities' section shows the top 6 trending activities that other users are currently into. The intention is that these 'top 6' are listed so the user can see what else is interesting and may even find something they like. It offers a casual and un-intrusive way to let users browse and try new things that might be out of their interest/comfort zone. 

## General styling
Other than making the Explore page, Week 13 was generally dedicated to cleaning up the styling of the other pages to make sure that the presentation and UI of each page is consistent. Particularly for the Account page and Explore page, which are secondary pages, it is very important to make sure that the UI styling is consistent as it contributes towards a more cohesive user experience. 

For the 'Account' page, originally the interests that are associated with the selected persona were planned to be displayed in a tag cloud format. However, Onsen-UI doesn't have a component that would allow for the creation of a tag cloud element without reliance on other frameworks (i.e. just pure CSS+JS). Therefore, the tag cloud idea went through a re-think and it was decided that a list format would also be a good option as we can integrate a 'checkable' nature into the list component. 

![account](https://i.imgur.com/UNnHLDAl.png)

So now the Account page looks like this. As can be seen from the image, there is a list that displays different interest areas. Ideally the list items should be able to be checked/unchecked by the user if they wish to add/remove interest areas. However, currently the list is static and any 'un-checks' will not result in any update to the database. 
 

# Back-end

## Populating the Database
The database had a list of criteria it needed to fulfill:

1. Each interest category needed to have at least one of each category selection. This was because the database needed to always give a recommendation, regardless of what the user chooses. 

2. Each recommendation had a time range in which the activity/event is appropriate to start/end. As the system takes into account the user's current time, we had to ensure that the recommendation was suitable for the user at that time. For example, the system cannot recommend the user to go bird watching, if the time is 11 pm at night. This ensures that the recommendation is dynamic based on the user.
 
3. As the user has to input their amount of free time they have, the system has to ensure that the recommendation always has to be, at most, less than their given time. This time frame also needs to take into account their travel time to the event. In designing this database, we made the assumption that the user has a vehicle to travel.  

4. The database needed to be populated enough so that, regardless of the time and location, would always give an activity or event, based on their interest/s.

The database needed to be populated enough so that each criteria was met. Each recommendation needed to have appropriate time range, travel time and location. This led to a lot of research being done to ensure that each recommendation was correct to get the simulated experience for the user. Multiple revisions of the database was needed to ensure that all criteria was met. 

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

