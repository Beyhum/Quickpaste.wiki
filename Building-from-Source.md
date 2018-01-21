## Requirements
- [.NET Core 2 SDK](https://www.microsoft.com/net/download/windows)
- [NodeJS 6.9.0 or higher and NPM 3 or higher](https://nodejs.org/en/download/)

Quickpaste is built using ASP.NET Core 2 for the backend and Angular 4 for the frontend. You'll therefore need the above dependencies to build Quickpaste from source.

## Developing
**Make sure to [set the ASP.NET Core environment variable to Development](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/environments#setting-the-environment)**.  


After downloading the source code, go to the [Angular](https://github.com/Beyhum/quickpaste/tree/master/Quickpaste/Angular) folder and run `npm install` to download the Angular application's dependencies.  
The Angular client app is built and packaged through Webpack, which bundles the frontend source code and places it in the `wwwroot/dist/` folder. These bundles are then referenced by the Index.cshtml (created when running webpack) in the `Views/Home/` folder. When Quickpaste is running, the Home Controller serves the Index.cshtml file which references the bundles necessary to run the Angular application.  
In a development environment, webpack is run on server startup and whenever changes are made to the Angular application's source code.

To run Quickpaste from the source code, use `dotnet run` in the Quickpaste folder (same folder that contains `Quickpaste.csproj`).

To manually run webpack for development: `npm run build` (from the Angular folder). Uses [webpack.config.js](https://github.com/Beyhum/quickpaste/blob/master/Quickpaste/Angular/webpack.config.js)  
To manually run webpack for production: `npm run build-prod` (from the Angular folder). Uses [webpack.config-prod.js](https://github.com/Beyhum/quickpaste/blob/master/Quickpaste/Angular/webpack.config-prod.js)


## Building Quickpaste for Production (publishing)
From the Quickpaste folder, run: `dotnet publish -c Release -r [your_target_platform]`  
where `[your_target_platform]` is a [Runtime Identifier](https://docs.microsoft.com/en-us/dotnet/core/rid-catalog) for your target platform (e.g. win7-x64, linux-x64, etc...).  
A folder with the Quickpaste binaries will be created inside the `bin/Release/netcoreapp2.0/` folder of the project.
