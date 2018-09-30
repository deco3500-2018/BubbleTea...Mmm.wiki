# User Interviews Analysis
* Many work long hours weekly
* Average work hours ~40 hrs for full time (non-inclusive of overtime)
* Over a third of workers will work ~50 hours including 10 hrs ot
* Workaholics (the interviewed ones) are shown to work/study >70 hrs weekly, topping out at 90/100 hours per week. This is almost double the working hours of an average full time employee
* The interviewed workaholics were found to have either no free time or personal interest/recreational activities hours. None of the interviewed workaholics had both. If a workaholic chose to pursue recreational activities, then they would have no time left for ‘free time’ where they did nothing/relax. Likewise, if a workaholic chose to not do anything with the ‘free time’ they had and just relax, then they would not have any time for recreational activities


# Areas for Improvement
* Time management aspect to be included
* Ideally, an app like that would have a feature of tracking how much 'free time' the user has spent in a week and compares it against the ours that they've invested in work → Sometime like a work : leisure ratio tracker. This is so that when the user has unknowingly spent too much time on work, the app system will automatically generate recommendations to remind users to step back from work and relax for a bit to prevent burn out. Another element that they user mentioned they would like to see is the integration of 'time management' alongside 'recommendation'.
* Perhaps but not really, as user thinks that even with the data scraping in place it will still be hard to predict things that they user really wants to do because the desire to do 'something' is really fickle and changes very quickly. However, user mentioned that in the scenario where there is a specific kind of place/activity that she wants to check out, In the Moment would probably come in pretty useful. User also mentioned that they don't know if they would use an app like In the Moment frequently, because it depends on the way the app conveys the recommendations. For example, user stated that constant popups are annoying and they would just swipe the notifications away without looking.

    
# Research - Specific Lifestyle Patterns
Relevant to recommendation 
* age group
* occupation type --> working hours
* culture
* personality type (introvert vs. extrovert)


# Workaholism - Considerations
* **Burn out** - depending on the occupation, work hours and level of mental or physical effort required when working, burn outs occur differently across individuals. According to [an article by Innanen, Tolvanen & Salmela-Aro](https://www.sciencedirect.com/science/article/pii/S2213058614000072), which focuses on burnout, work engagement and workaholism amongst highly educated employees, burnout is comprised of high levels of exhaustion and cynicism, and a low level of work efficacy. 

   * Exhaustion - the stress dimension of burnout and to a lack of mental energy
   * Cynicism - negative attitudes toward one's work and co-workers (and also a general negative perspective towards life)
   * Work Efficacy - one's beliefs in one's efficacy at work

* **Fatigue** - For a tradesman working a physically demanding job, they might experience a higher level of physical fatigue whereas a surgeon or lawyer might experience a higher level of mental fatigue (as they do not have the job requirement to perform high amounts of physically taxing activities). Fatigue as a result of workaholism is chronic and leads to health problems later down the line. From [an article by Dr. Barbara Killinger, ](https://www.psychologytoday.com/au/blog/the-workaholics/201205/the-workaholic-breakdown-syndrome-chronic-fatigue) chronic fatigue occurs when both the mind and body of a person are drained of energy as a result of working and doing more than they should handle.
 
   > The long excessive hours of work heighten stress levels, compounded by increasing emotional turmoil, self-doubt, and growing relationship problems. More frequent and crashing bouts of fatigue serve as a circuit breaker to immobilize the frenetic workaholic. Adrenalin, after all, was intended for emergency situations, for fight or flight. As stress begins to take its toll, workaholics must rely on an adrenalin “fix” just to keep going. For awhile, caffeine stimulants do help them stay alert. Like alcoholics, however, a greater intake is necessary as periodic bouts of fatigue become more frequent and severe. Like a worn-out elastic that has lost its spring, the adrenalin system eventually crashes, and workaholics slip into a serious state of chronic fatigue. 
<br/> <br/> Their health eventually does break down. As Dr. Archibald Hart warns, ongoing stress causes an enlargement of the adrenal cortex, a shrinking of important lymph nodes, and irritation in the stomach and intestines. There is an increase in the production of blood cholesterol, but a decrease in the ability of the body to remove it. Capillaries and other blood vessels shut down the blood supply to the heart muscle, blood has an increased tendency to clot, and deposits of plaque build up on the walls of the arteries.

   As a result of chronic fatigue, one of the most commonly seen effects is where the individual becomes so exhausted they may fall asleep or 'space out' whenever they are outside of their work environment. Stressed out individuals may exhibit behaviours such as staring unseeing at the TV for hours, or may escape to private spaces where they do not feel the need to put up a certain expected 'behaviour'. 

* **Time availability** - workaholics are time poor to begin with, as long working hours are one of the most common traits that are exhibited. Depending on which part of the day those working hours occur in, the availability of places or services could become an issue. The lack of availability to workers of some professions could hinder their pursuit of leisure/recreational activities in the long run. For example, for a delivery worker who works from 6 am till 6/7 pm might have long working hours but they would still be able to go to quite a number of places to relax as establishments generally tend to close slightly later. 

   For an office workaholic, who might work between the 8 am - 9 pm time period, by the time they finish work many places would have already been closed or would be closing soon. This makes it hard for them to do activities that require an establishment's service. As such, it is harder for workaholics that work a certain time frame to be able to attend event based or externally based activities. 

   Taking this into account, In the Moment needs to consider how to best tailor recommendations that can find replacement activities for workaholics who work in time frames that clash with the opening hours of establishments and typical event times.  


# Gathering user's interesting through social media activities

## Potential  of Discovery and classification of user interests on social media
https://www.researchgate.net/publication/319409263_Discovery_and_classification_of_user_interests_on_social_media

An article written by University professor and professional of Computer Science had highlighted the potential of data gathering on social media account, in particular, Twitter.

In this article, user interest from Twitter is gathered through the following steps:
1. Collect popular trends
2. Popular trends are labelled and categorised 
3. Then specific user's interest is calculated through the number of positive tweets in that Trend, average retweets and favourite count
4. This used to infer user's interest in those topics 

Overall the research showed that this approach and can also be used to find user interests on other social networking sites such as Facebook. It is much more efficient but less accurate than the user manually selecting their interest. But it is very important to note that this method is very effective when there is a lot of data to collect through their social media account, while could fail there is very limited data as one like doesn't mean the user is heavily interested in that category.

## Social Media APIs
### Facebook
Facebook's Graph API is the primary way to get data into and out of the Facebook platform. The API offers the ability to get the user's public profile information via the node user-id. 

https://developers.facebook.com/docs/graph-api/reference/user/

It offers a lot of different information that can be gathered such as the user's name, birthday etc. However, as of April 4, 2018, what user's _interested in_ doesn't return any data. But,it still offers the ability to retrieve _likes_. (All the Pages this person has liked) Then once getting the page and you get the corresponding _category_ and use that to form what are user's major interests. 

https://developers.facebook.com/docs/graph-api/reference/page/

Lastly, Facebook API can be easily integrated with websites through PHP and using an open source SDK available on Github. 

https://developers.facebook.com/docs/reference/php/

### Twitter
For twitter it is similar but a bit more difficult, the Twitter API contains tweet timelines that turn a list of recent tweets the user posted. For authenticated users, it can get the recent tweets by the users as well as the people they follow. 

https://developer.twitter.com/en/docs/tweets/timelines/overview

However unlike Facebook, the tweet object doesn't come with a category attribute, only hashtags, people mention etc. As a result, it needs to be manually processed and categorised by third-party or hard code implementation. 

Twitter also offers "Get trends near a location", which returns the top 50 trending topics for a specific `WOEID`, if trending information is available for it. It is very useful to get what is popular nearby; however, an extra level of filtering is needed to filter trends that is beneficial to 'In the Moment' than getting normal internet memes etc. 

Lastly, it also offers "Get places near a location" but contains very limited information regarding the places other than the tweets that contain that particular location. 

https://developer.twitter.com/en/docs/geo/places-near-location/overview

### Instagram
Instagram also offers an API that allows access to authorised user profile information, media, tags, comment and location through user Endpoint. 

https://www.instagram.com/developer/endpoints/users/

Similar to Twitter, it doesn't offer any particular category to the media, tags, comment + location, thus making it difficult to use the information received from their account to calculate their main interests. 

Thus out of all three major social media platforms, Facebook is one that holds the most data and easiest integration with PHP to access and calculate user's interest. Leading the potential of incorporating Facebook Graph API to 'In the Moment.'
