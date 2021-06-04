Here's the list of commands and how they are supposed to be written.
For a less detailed list directly inside Discord, use ```!help```.

#### Notes:

```COUNTRY``` is a country name.  
```COUNTRYCODE``` is a unique two-letter code for some country. See the list [here](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2#Officially_assigned_code_elements).  
```CITY``` is a city name (with more than 15k inhabitants in it).  
```CITY(COUNTRYCODE)``` makes you able to specify the country of the city, in case they are more than one city that have the same name.  
```TIMEZONE``` is a timezone identifier. See the list [here](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones#List) (column TZ, however please note that some may not work).  
```LOCATION``` is any of the five things mentioned above.  
```TIME``` is a time and/or date indicator.  

## gettime
```!gettime``` tells the current time at any city, country or timezone in the world.

## Syntax
```!gettime LOCATION```.

## Examples
```!gettime Athens``` tells the current time at Athens  
```!gettime China``` tells the current time at Beijing (being the capital of China  
```!gettime CET``` tells the current time in timezone CET (Central European Time)  
```!gettime Tripoli(LB)``` tells the current time at Tripoli, in Lebanon (Tripoli also being a Libyan city)  

## time
```!time``` convert a date or a time set in a timezone into another(s) timezone(s).

## Syntax
```!time TIME at LOCATION to LOCATION```.  
The "at" can be interchanged with "in" if it makes more sense.  

You can also specify more than one target location: ```!conv TIME at LOCATION to LOCATION, LOCATION, LOCATION``` and so on.

## Examples
```!time 15 at Marseille to Helsinki``` converts 15:00 in Marseille time to Helsinki time  
```!time 1am at Moscow to London``` converts 1:00 (or 1 AM)in Moscow time to London time  
```!time 11:03 in CET to PST``` converts 11:03 in Central European time to Pacific Standard Time  
```!time 21:00 in Reykjavík to Los Angeles, New York City, Moscow, JP``` converts 21:00 in Reyjavík time to Los Angeles, New York City, Moscow and Tokyo time  

## sun
```!sun``` displays some info about the sun in some city, like sunset or sunrise for that day.  

## Syntax
```!sun LOCATION```.  
Exception: obviously, LOCATION can not be a ```TIMEZONE``` here!  

## Examples
```!sun Berlin``` displays sun info about Berlin.  
```!sun SK``` displays sun info about Bratislava (capital of Slovakia, or SK).  

## sundetails
The same thing as ```!sun```, but with more detail.  

## Syntax
```!sundetails LOCATION```.  
Exception: obviously, ```LOCATION``` can not be a ```TIMEZONE``` here```!   

## Examples
```!sundetails India``` displays detailed sun info about New Delhi (capital of India).  
```!sundetails Lima``` displays detailed sun info about Lima.  

## help
Self-explanatory, I guess...  

Syntax
```!help```.