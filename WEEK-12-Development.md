# Front-end

## Activity recommendation pages
## Re-doing login/register page to have form fields instead of just underbar (hard to see)
## Finalising footer bar
## Hard coding sample user profile - test login will happen with this profile.



# Back-end
## PHP dynamic element Creation
After deciding on what to be mocked within the application for the showcase, the first major functionality to be implemented into the app is dynamically generating interests/ activity categories that the user can select and choose from. It is done by selecting a list of interests retrieved from the MYSQL database and then dynamically create HTML element for each value.

For example:
```
// SQL statement to retireve a list of interest based on user/ persona id
$sql="SELECT interest FROM interest WHERE userID = $user";
// execute the SQL statement
$rs = mysqli_query($db,$sql);

// loop through each row returned from the results				`
while ($row = mysqli_fetch_assoc($rs)) {
     // dynamically check HTML checkbox through PHP echo
     echo ' <input type="checkbox" name="interest[]" value="'.$row['interest'].'">'.$row['interest'].'<br>';
}
```
![](https://i.imgur.com/GcNkktE.png)

# Session storage
Rather than storing every user's info when logged into the app, sessions are used as a temporary storage for username, interest and their inputs for the free time they have and the activity category they feel like doing today. 

```
// check if the username has been stored and get the interest list send from the previous page
if(isset($_SESSION['username'])&& isset($_POST['interest'])){
	// store it into a session called interest
	$_SESSION['interest'] = $_POST['interest'];
}
```

# Initial Database design + Recommendation generation process
With our current design, all recommendations and personas will be stored within a relational database and for each recommendation, it will filter out every activity/ event stored within and select only one that matches their input. The SQL query for the filtering is done through a simple select statement and incorporate IN operator of the recommendation that has any pair of interest and category given. 
![](https://i.imgur.com/AwXT9vf.png)

# Database + Recommendation generation refinement and finalisation
![](https://i.imgur.com/WDsIMW0.png)
Working from the initial schema we had developed, some minor changes had been made so that there are more relationships between each entity. In particular, adding a table called interest and category so that for each recommendation added to the recommendation table there is corresponding category and interest within the parent table. 

Furthermore, in order to ensure that the recommendation is personalised to the fullness, additional filtering is added to the SQL query to ensure to take consideration the appropriate time to do the activity (your current hour date(H)) and the time take to complete or go to the activity. (the time you have right now $_SESSION['time'])

```
date_default_timezone_set('Australia/Brisbane');
						
$sql="SELECT * 
FROM recommendation 
WHERE interestID IN ".$interestSql." AND categID IN ".$categorySql. 
"AND ".$_SESSION['time']." BETWEEN timeRangeStart AND timeRangeEnd 
AND ".date('H')." >= hour(startTimeSuitable) 
AND ".date('H')." <= hour(endTimeSuitable)";
```
