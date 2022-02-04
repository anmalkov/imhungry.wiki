# Timing

For me it took a little bit more than 3 hours to write what you can see in [main](https://github.com/anmalkov/imhungry) branch.

Unfortunately, it was not enough time to finish even an API part, initially I wanted to make an API and CLI and a web site. That's why I spend 40 minutes to make API workable. You can find the last version in [feature/returnpoints](https://github.com/anmalkov/imhungry/tree/feature/returnpoints) branch. This code is deployed to Azure App Service (Linux). You can find it here: [https://imhungry.azurewebsites.net/v1/latitude,longitude](https://imhungry.azurewebsites.net/v1/37.77638040110528,-122.42590558289392)
I didn't merge it to main branch, because I want to follow the rules and show you the real work that I did in 3 hours. Please feel free to look at the both branches to get the full picture.

# Technologies

Just from the beginning, I decided to use this exercise as a learning opportunity. That's why I choose the components that I didn't work before:
- .NET 6 and Minimal API - I worked previously with .NET 5 and MVC
- xUnit - I worked previously with MSTest only
- Microsoft.AspNetCore.Mvc.Testing - This is the first time when I use it

# Architecture

I designed the application that way:

## Components

### Facade

It's a Minimal API that is responsible to receive a request, parse/validate the input and call the MobileFoodPointsService to process it. In case the parse/validation process for the incoming parameters is not successful, it returns HTTP 400 (Bad request) code.
After the processing the service returned the results that Facade is transform to Data Transfer Objects (DTOs) and returns them to a caller.
You can find the code of Facade in [Program.cs](https://github.com/anmalkov/imhungry/blob/feature/returnpoints/src/ImHungry.Api/ImHungry.Api/Program.cs) file.

### Service

The Service layer is responsible to get all data of the all food trucks from the Repository, cache it in memory, find the distance from the received location to all the trucks and then return the nearest ones. To calculate the distance, the service uses the Helper (GeoHelper.GetDistance method). The service is using AbsoluteExpiration cache policy to keep the received data from the Repository for 12 Hours.

###







# Code location
You can find the code here:
- []()
