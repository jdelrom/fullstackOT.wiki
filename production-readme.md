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
![alt text](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAIAAAACACAMAAAD04JH5AAAAdVBMVEX///8AAAD8/PwMDAza2tr09PQEBAQmJiYpKSk7OzscHBy/v7/u7u5ra2t6enqNjY1AQEASEhJjY2Nzc3OmpqbHx8dZWVm5ubmXl5eDg4Pk5OScnJwaGhqOjo6srKzr6+tQUFBGRkbb29sxMTFERETPz89eXl41wPKfAAAFFklEQVR4nMVb63qCMAxduRTxhmzD+xR18/0fceqYFpo2SaX1/Nw+OLFN0pM0vL31h0VentMe38fFSlxwfhl9Wl/5Rfkq/iQTf3jRHlRlwy/WL+Efxf/84ucV/IsHvxi9gH8nH/ziMzx/pfKLj+D8663KL75D86enFn/4RDAXHSRh+Ysuf2AnWGj8YhsF5E9i3QCxC8c/zgB+UYcz4ADxC7kPxf8J8gtRBOJPtwYDBoEMmBr4Q7nhURoNGAZRJbWRP0wyGln4hfSfj6OTzYAAZ+LSyu9fl4xLxICtZz/8QPiFmHjlT7EFEJ6TwQbnF6XPCsEeAg1m/oRBReEXYuXNgDPNAFl54o8gHQQh8xSLgBA0YO7HgAnZAE8JcUg3ID564P+h8wuRe4hF7BxqY9q/Ae8sAzw0DEhp8IHhuGf+yKwFYdQ9G0DMwwo2T7BFVdV1Y54PXlG6l0o/l/3OO/mU6YNXvLvyF7ft7lRaM74BwvFUanRX3v4rWBEjyGECBP9rHbe9gBsEN7j44er+dKv5uXfhFyU/GShnbiubsk6CB9gi+ajo3kz9x87NAMntIbd8XXXiLzcDuH7Y/p1qsWvuCiBYcPjTtuYYKv/CayIDZhwDVp2HlSOVocc6YHjBvit7lQ0kSnIADIWq918fG2hrjNgh6bXaQHv4dM+GB2cD6OoMOvHvD7ucRQ0yG6kK8MD9r7aZgqwF4qGYgpVX3PSd9O2hg9g8M3Rgy79YZFQlGoa0IsEkeeTy+l9Cb8QMmkQ3L3J9iUZqZQyCFAdj2xuG3RzJA+lEohfffEiKEzgfdxRQAvGJTIODcJdB7r84ocYNOPrkF1vcAH7pxwLuhY6ikwr8IoFfe7KAK8PnMg2KJWqAu+YjAU/G7pKLBFwY5n4NwMW5S/XNwAk1wCERckQSrgv55X+G3mApwEdM2Pyy4oSu7H8LLoG1py9bjBrAdcJbyULvnOE+wJUDN4lBb5vgYajNBdnRhBU5f+KJiFn/N7k9pZYLeG2iV8Y2yP/uF1XK4prMNJkC47GiRD/EL5GsgwkaHsc7cRPw2ihhGaD0wWlSCldEKYe/lVZIBznhKpNzHrfOtiMhiVJqM04YzLlPUoasOIVBW2BF+LlMmq5hHO+dLjxaU9CGvBjVaXdMA2si0vpkjIZ8V+VjS0DsUtlTSq04u1Zm2LePUBneYD/aRor+0fKaXRtRb8+s2biM0sfP1JZ0bTWA3LG35aLzheW+R3oD3Cao6HcWNl+6jsYkzRoAfT9bPmbcHlpecwv9aHlV4vJLf9ISwzWd/y0xy9zG76Jk9wW1381ygjdjaA4E5DXmJMK7QNbuTO5AzlPjaR4zR8uMAY00eSLTc9xZEuPQMDILYLrZ5Q84jgx+iNx9GXxAOoyyGGYGkTcZsqjTFAccCUDsq4Bvdt3mO6MD9C5kYPcbfMZxnAr8fEBavSmFPCdzniQCP6CwbifkOPETY9YL4AfZbp4iQMtI1rW5ZgGwBpZmJ9DnLZ/iV74jVF5pTKprvVuVPT3mPj5oLzXNCEa6kPnuYZIt0lsWhrDWE8ekn3HGjeaKZ+DFkVYUSLw1TkSlnUwHbWn1rdr2OMqYrrrRUC5bi/Cn0VTEq36HiveT7j4Mins0rItuQSIn/Y+2J7pSzd+nm830XXf+2s83JhWxd5H7mim/nPYTtBU1nHj+7vZnailAB9Mgnx0fC3Av8iLg155pMvosPuazLI6z2fzja1cdHaPuF0CwP0eVevVSAAAAAElFTkSuQmCC)
    
    * Function search feature
    * Map feature
    * User Profile page
    * Reviews/Ratings
    * Favorites
