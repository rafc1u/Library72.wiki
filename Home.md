Sample of simple REST API for Library done in .NET 6

## Startup
Just download the code. Setup connection string to already provided database in [Library72/appsettings.json](https://github.com/rafc1u/Library72/blob/main/Library72/appsettings.json) and run. 
Application will start together with Swagger [https://localhost:7025/swagger/index.html](https://localhost:7025/swagger/index.html) as presented below. (Port is set in [Library72/Properties/launchSettings.json](https://github.com/rafc1u/Library72/blob/main/Library72/Properties/launchSettings.json))

API requests are available in source code in [/PostmanCollection](https://github.com/rafc1u/Library72/tree/main/PostmanCollection) folder.
They might be useful especially for /api/search endpoint this one was implemented as [OData](https://learn.microsoft.com/en-us/odata/webapi-8/overview) endpoint

![image](https://github.com/rafc1u/Library72/assets/8280926/889d7551-30cd-4a25-a187-f197c2015613)

## Key points
App has been developed using Onion Architecture with Queries and Commands seperated to allow introducing potential changes for example for Read performance in easy way.
MediatR was used to keep API layer thin and simple.
OData endpoint might be found controversial as it requires EF and exposing IQueryable however it speeds up development of this kind of feature and can be found useful in some scenarios. 

## Assumptions
I made an assumption that records in BooksTaken should have unique BookId. I expects that if book get returned to library then records is deleted.

## Potential pefromance issues
If tested using milions of record then 
* search critera should be reconsidered (missing indexes on filterd columns together with using contains vs starts)
* missing indexes in BooksTaken table on BookId column