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
[[https://github.com/anmalkov/imhungry/blob/feature/returnpoints/docs/images/ImHungry-arch.png|alt=ImHungry architecture]]

## Components

### Facade

It's a Minimal API that is responsible to receive a request, parse/validate the input and call the MobileFoodPointsService to process it. In case the parse/validation process for the incoming parameters is not successful, it returns HTTP 400 (Bad request) code.
After the processing the service returned the results that Facade is transform to Data Transfer Objects (DTOs) and returns them to a caller.

You can find the code of Facade in [Program.cs](https://github.com/anmalkov/imhungry/blob/feature/returnpoints/src/ImHungry.Api/ImHungry.Api/Program.cs) file.

### Service

The Service layer is responsible to get all data of the all food trucks from the Repository, cache it in memory, find the distance from the received location to all the trucks and then return the nearest ones. To calculate the distance, the service uses the Helper (GeoHelper.GetDistance method). The service is using AbsoluteExpiration cache policy to keep the received data from the Repository for 12 Hours.

You can find the code of the Service in [MobileFoodPointsService.cs](https://github.com/anmalkov/imhungry/blob/feature/returnpoints/src/ImHungry.Api/ImHungry.Api/Services/MobileFoodPointsService.cs) file.

#### Remarks

I'm not 100% sure about the memory effectiveness of the service. If I would have more time I would do the analysis (eg using [BenchmarkDotNet](https://github.com/dotnet/BenchmarkDotNet) or a profiler) and probably change how it works. I'm talking about this part:
```
        var points = await GetAllMobileFoodPointsAsync();

        var pointsWithDistance = points
            .Select(p => new { p.Id, Distance = GeoHelper.GetDistance(location, p.Location, Unit.Miles) })
            .OrderBy(p => p.Distance)
            .Take(count)
            .ToList();

        var nearestPoints = new List<MobileFoodPoint>();
        foreach (var point in pointsWithDistance)
        {
            var p = points.First(p => p.Id == point.Id);
            p.Distance = point.Distance;
            nearestPoints.Add(p);
        }

        return nearestPoints;
```

### Repository

The repository is responsible to get the CSV data from an external service (using HTTP call), parse it to a business model (MobileFoodPoint) and return the list. To parse the CSV it is using Helper (CsvHelper.MapCsvData method).

The Repository takes the URL to call external service from the environment variable IMHUNGRY_CSV_DATA_URL. See Configuration section below.

You can find the code of the Service in [MobileFoodPointsService.cs](https://github.com/anmalkov/imhungry/blob/feature/returnpoints/src/ImHungry.Api/ImHungry.Api/Services/MobileFoodPointsService.cs) file.

You can find the code of the Repository in [MobileFoodPointsRepository.cs](https://github.com/anmalkov/imhungry/blob/feature/returnpoints/src/ImHungry.Api/ImHungry.Api/Repositories/MobileFoodPointsRepository.cs) file.

### Models

The models contains the domain model classes as well as DTO classes/records.

### Helpers

There are three helpers:
- CsvHelper: it responsible to map a CSV data to a domain model. During the process it also do the filtering of incorrect records, like CSV records that do not have proper coordinates. Code is in [CsvHelper.cs](https://github.com/anmalkov/imhungry/blob/feature/returnpoints/src/ImHungry.Api/ImHungry.Api/Helpers/CsvHelper.cs)
- GeoHelper: it responsible to calculate the distance between two geo points on the Earth. It can return result in Miles and in Kilometers (who needs that in San Francisco?). The code is in [GeoHelper.cs](https://github.com/anmalkov/imhungry/blob/feature/returnpoints/src/ImHungry.Api/ImHungry.Api/Helpers/GeoHelper.cs)
- Mapper: it responsible for mapping between domain model and DTO. The code is in [Mapper.cs](https://github.com/anmalkov/imhungry/blob/feature/returnpoints/src/ImHungry.Api/ImHungry.Api/Helpers/Mapper.cs)

## Configuration

The Repository takes the URL to call external service from the environment variable IMHUNGRY_CSV_DATA_URL. The Azure App Service as well as integration tests ([ApiTests.cs](https://github.com/anmalkov/imhungry/blob/feature/returnpoints/src/ImHungry.Api/ImHungry.Api.Tests/ApiTests.cs)) configured to use the next URL: https://data.sfgov.org/api/views/rqzj-sfat/rows.csv

## DevOps

There is a GitHub workflow to build and test the application in the main branch. The code is here: [api-ci.yml](https://github.com/anmalkov/imhungry/blob/main/.github/workflows/api-ci.ymlhttps://github.com/anmalkov/imhungry/blob/main/.github/workflows/api-ci.yml)

I also added the Deploy step to Azure App Service inside the feature/returnpoints branch. The code is here: [api-ci.yml](https://github.com/anmalkov/imhungry/blob/feature/returnpoints/.github/workflows/api-ci.yml)
