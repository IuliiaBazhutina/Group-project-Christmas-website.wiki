## countdownTimer()

Function gets the user's current date and time and displays number of days, hours, minutes and seconds before December 25, 2024 00:00 (Christmas).
To call the function reload the page.

## adviseOfDay()### 

Function displays one from 5 advises depending on the current date. Every advise contents a picture and a text.
To call the function reload the page.

## Feature Get the distance to the North Pole
Once the user clicks the button Find out the function getLocation() is called.

### getLocation()
The function checks if the geolocation is supported by the browser. If geolocation is supported by the browser the function calls the function showPosition(e) and passes the current position as a parameter.

showPosition(e)
The function gets the user's current location and calculates the distance to the North Pole. Function displays the distance in km.


