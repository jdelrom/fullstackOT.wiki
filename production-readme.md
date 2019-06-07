# README

[Live Demo](https://www.openmesa.herokuapp.com)

openMesa is a website designed using Ruby on Rails with React/Redux.  Inspired by OpenTable, a booking website for restaurants.  Designed in less than 10 days, more features to come from this clone.

## Technologies:
openMesa was designed with production startup speed in mind.   Ruby on Rails and PostgreSQL were used for backend development and database management.  The flexibility and innovative technology allowed for a quick construction and upstart for the web application.  

React/Redux was chosen for frontend development for it's versatility and adaptability.  It's ability to communicate effectively with the backend database allowed for easy manipulation of data.

## Project Design:
openMesa was designed with OpenTable's site in mind.  The idea was to replicate an almost identical web application.  Given the timeframe, more will be added to create a more pixel perfect design, but in the short amount of time, the simplicity of OpenTable's interface was applied.  Along with aesthetics, it's user friendly functionality was also implemented with the features created in the time frame.  
openMesa:
![alt text](https://open-mesa-seeds.s3.amazonaws.com/snippet.png)

OpenTable:
![alt text](https://open-mesa-seeds.s3.amazonaws.com/snippet+2.png)

## Features:
* Search Restaurants:
   * Users can search restaurants

* Make Reservations:
    * Logged in users can make a reservation
    * Logged in users can cancel a reservation
    * Users must be logged in to make reservations

* User Authentication:
   * Users can sign up or log in
   * Restaurants can be viewed by all users
   * Logged in users have access to certain features
    
## Future Features:
![alt text](data:image/png;base64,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)
    
    * Function search feature
    * Map feature
    * User Profile page
    * Reviews/Ratings
    * Favorites
