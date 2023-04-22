# Welcome to the weatherPal wiki!


***This is a collection of TODO:s and storage of different IDEAs.***
The Wiki will be split into 3 chapters. 
1. **Chapter 1** will lay a description
similar to the README file with an explanation of the project as well as 
some guidance on how it works. 
2. **Chapter 2** is all about storing future ideas and cool stuff that could be included in the project. 
This could be anything from ideas on design for the layout, new types of functionality, or just any challenge 
that could make the project better at the same time as it helps me improve my code.  
3. **Chapter 3** presents a list of TODOs. This is the most boring chapter but helps me organize which ideas I am working
on and if there is any security/robustness infrastructure that needs to be implemented. 

There might be more chapters in the future but I think this is good for now to get started on.

# Chapter 1: Overview
currently, the web page is split into 2 pages, *theHomePage* and the *weatherPal* page. 
The homePage looks like this:
![image](https://user-images.githubusercontent.com/56103726/233777283-84425eb7-d1a0-4003-9e21-71ace584fe42.png)

while the *weatherPal* page looks like this:
![image](https://user-images.githubusercontent.com/56103726/233777332-570a335b-ee5c-492c-9dcb-ad62e80ce2f7.png)

The home page is for now just a simple header with a note encouraging the user to redirect to 'weatherPal. WeatherPal on the other hand
is simple yet, much nicer looking than homePage. 'weatherPal also includes a lot more functionality. The user can search for any city on the planet and weather data for that city will be displayed together with a dynamic icon showing the corresponding weather at the same time.

# Chapter 2: Future Ideas
The ideas should be presented as a table with a short keyword for the idea and a description explaining it. 

***

| **IDEA**      | **Type**                | **Description**                                                                                  |
|---------------|-------------------------|--------------------------------------------------------------------------------------------------|
|forecast       | functionality           | weather forecast of the near future and long term                                                |
|chart          | functionality/layout    | A dynamic chart showing the forecast depending on what the user chooses, ex temperature.         |
|userLogin      | functionality           | homepage gets an option for user login                                                           |
|userHistory    | functionality/layout    | The search history of the user could be shown together with a profile picture and intro.         |
|newPage        | functionality           | Another page showing recommended clothes to buy from Amazon depending on the weather?            |
|dyncmicPicture | layout                  | A dynamic background picture that changes according to the weather. If it's rainy, make it rain! |
|launch!        | functionality           | Buy a domain name and publish the website on a virtual environment. for example GCP or AWS?      |

# Chapter 3: TODOs
The Todo should be presented as an ordered list, combined with an issue-code for further discussions.
***
1. Convert UNIX datetime to local datetime for the country that the user searched for. 
2. Convert temperatures to understandable figures instead of just 265, what does that even mean?
3. Create CSS file for the homePage: it looks rather dull right now. Maybe ask ChatGPT?
