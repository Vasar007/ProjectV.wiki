# ThingAppraiser set up guide

**Note**: this page are actual only for master branch. Other branches can have own dependencies which are not covered by this guide.

Content:

- [Dependencies](#dependencies)
- [Installation guide](#installation-guide)
	- [.NET Framework](#net-framework)
	- [.NET Core](#net-core)
	- [Database](#database)
	- [Google Drive](#google-drive)
	- [Environment variables](#environment-variables)
		- [Settings for Telegram bot service](#settings-for-telegram-bot-service)
		- [TMDB service](#tmdb-service)
		- [OMDB service](#omdb-service)
		- [Steam](#steam)
	- [Matlab](#matlab)
		- [Set up Matlab](#set-up-matlab)
		- [Additional MathWorks Resources](#additional-mathworks-resources)
- [Launch](#launch)

## Dependencies

Target .NET Standard is 2.0 for libraries, .NET Core is 2.2 for web services and .NET Framework is 4.7.2 for desktop app. Version of C# is 7.1.

You can install all dependencies using NuGet package manager.

## Installation guide

### .NET Framework

Download and install [**.NET Framework 4.7.2**](https://dotnet.microsoft.com/download/dotnet-framework/net472).

### .NET Core

Download and install [**.NET Core 2.2**](https://dotnet.microsoft.com/download). Feel free to install any minor version of .NET Core but we recommend to use .NET Core SDK latest version that is compatible with [Visual Studio 2017](https://dotnet.microsoft.com/download/thank-you/dotnet-sdk-2.2.107-windows-x64-installer).

**Note**: also this .NET Core SDK allows you to create .NET Standard libraries.

**Note 2**: if you change ports and addresses of .NET Core projects, do not forget to also change same options in App.config files ([ConfigurationWebService](https://github.com/Vasar007/ThingAppraiser/blob/master/ThingAppraiser/WebServices/ConfigurationWebService/App.config), [Core](https://github.com/Vasar007/ThingAppraiser/blob/master/ThingAppraiser/Libraries/Core/App.config), [ConsoleApp](https://github.com/Vasar007/ThingAppraiser/blob/master/ThingAppraiser/Applications/ConsoleApp/App.config), [DesktopApp](https://github.com/Vasar007/ThingAppraiser/blob/master/ThingAppraiser/Applications/DesktopApp/App.config)).

### Database

ThingAppraiser uses MS SQL database to store some intermediate data during appraising. That means you should install Microsoft SQL Server. You can install any edition that you want but we use MS SQL Server 2017 Express. All instructions can be found [here](https://www.microsoft.com/en-us/sql-server/sql-server-downloads).

After installation you should create database with name "**thing_appraiser**" and run SQL script from folder:

- [ThingAppraiser/Libraries/DAL/SQLScripts/InitialScript.sql](https://github.com/Vasar007/ThingAppraiser/blob/master/ThingAppraiser/Libraries/DAL/SQLScripts/InitialScript.sql)

Then specify your connection string (i.e. node which key is "**ConnectionString**" and value is content of connection string, example you can see [here](https://github.com/Vasar007/ThingAppraiser/blob/master/ThingAppraiser/Libraries/Core/App.config)) in files:

- [ThingAppraiser/WebServices/ConfigurationWebService/App.config](https://github.com/Vasar007/ThingAppraiser/blob/master/ThingAppraiser/WebServices/ConfigurationWebService/App.config)
- [ThingAppraiser/Libraries/Core/App.config](https://github.com/Vasar007/ThingAppraiser/blob/master/ThingAppraiser/Libraries/Core/App.config)
- [ThingAppraiser/Applications/ConsoleApp/App.config](https://github.com/Vasar007/ThingAppraiser/blob/master/ThingAppraiser/Applications/ConsoleApp/App.config)
- [ThingAppraiser/Applications/DesktopApp/App.config](https://github.com/Vasar007/ThingAppraiser/blob/master/ThingAppraiser/Applications/DesktopApp/App.config)

**Note**: we recommend to install [SQL Server Management Studio](https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-2017) because it actually makes it much easier to work with MS SQL Server.

### Google Drive

One of option to load user data is Google Drive. We use OAuth 2.0 Protocol to interact with it. You should read instructions how to acquire client IDs and secrets [here](https://developers.google.com/api-client-library/dotnet/guide/aaa_oauth). Choose "**Installed application client IDs**" and follow the steps. When you get credentials download it as json-file and rename to "_credentials.json_". Put this file to:

- [ThingAppraiser/Libraries/Core/](https://github.com/Vasar007/ThingAppraiser/tree/master/ThingAppraiser/Libraries/Core)
- [ThingAppraiser/WebServices/ProcessingWebService/](https://github.com/Vasar007/ThingAppraiser/tree/master/ThingAppraiser/WebServices/ProcessingWebService)

Finally, when users (or you during debugging) connect to Google Drive at first time they should enter their account login and password and allow ThingAppraiser app use files from Google Drive if they want to load data from Google Drive directly.

### Environment variables

Depends on what services you want to use, almost always you need to get API keys/tokens for them. All keys and tokens set as environment variable value with key "ThingAppraiser" (we are going to add other ways to configure service later). Further you can find some instructions how to get credentials for some of the services with which the ThingAppraiser can interact.

You should set environment variable for project on your machine. **Variable name (key)** is "_ThingAppraiser_", variable value is depend on services and should separate from each other by ";" symbol. Example of some services keys/tokens format (for Windows): "BotToken=YOUR_BOT_TOKEN;TmdbApiKey=YOUR_TMDB_API_KEY;OmdbApiKey=YOUR_OMDB_API_KEY;SteamApiKey=YOUR_STEAM_API_KEY".

**Note**: you also can set almost variables in [Options class](https://github.com/Vasar007/ThingAppraiser/blob/master/ThingAppraiser/Libraries/Core/Options.cs) but some values can be placed in other "Options" classes (e.g. you can set bot token in [BotConfiguration](https://github.com/Vasar007/ThingAppraiser/blob/master/ThingAppraiser/WebServices/TelegramBotWebService/BotConfiguration.cs) class and so on).

#### Settings for Telegram bot service

If you want to use **Telegram bot** as one of the ThingAppraiser means of communication with the user, you should create bot and set token in environment variable values (remember that variable name (key) is "ThingAppraiser"). Official guide [how to create bot and get token](https://telegrambots.github.io/book/1/quickstart.html). Example: "BotToken=YOUR_BOT_TOKEN".

Next step is set Webhook because it is the way in which Telegram sends notifications and other messages to ThingAppraiser services. Full instruction you can read [here](https://github.com/TelegramBots/telegram.bot.examples/tree/master/Telegram.Bot.Examples.DotNetCoreWebHook).

**Note**: in addition, Telegram is banned in some countries. So you should configure your VPN or Proxy to get around the lockdown (now we does not support such option).

#### TMDB service

For movie and series processing ThingAppraiser can use **TMDB** service. Official introduction guide you can read [here](https://developers.themoviedb.org/3/getting-started/introduction). Also you should set your API key in environment variable values (remember that variable name (key) is "ThingAppraiser"). Example: "TmdbApiKey=YOUR_TMDB_API_KEY".

**Note**: please, do not forget that such services as TMDB (or OMDB) have own limits on API calls per day or month. More information you can read in official resources of services that you use in ThingAppraiser.

#### OMDB service

Other way to work with movie and series for ThingAppraiser is **OMDB**. Official guide you can read [here](http://www.omdbapi.com/apikey.aspx). Set your API key in environment variable values (remember that variable name (key) is "ThingAppraiser"). Example: "OmdbApiKey=YOUR_OMDB_API_KEY".

#### Steam

It is important to mention that ThingAppraiser do not use Steam API key for API calls because Steam allows some calls without specifying key. But if you want to use all opportunities of Steam API, which is not officially documented by the way, you should get API key. Instructions you can find [here](https://steamcommunity.com/dev). Set your API key in environment variable values (remember that variable name (key) is "ThingAppraiser"). Example: "SteamApiKey=YOUR_STEAM_API_KEY".

### Matlab

You can note that one of our appraisers call MATLAB runtime to compute rating of Things. This appraiser use [Fuzzy Logic Toolbox](https://www.mathworks.com/products/fuzzy-logic.html) based on trained model for movies. Looking at results feature works pretty good.

Unfortunately, MATLAB runtime consumes a lot of memory and first calls are really slow (at this point of time, may be we will try to optimize it). That is why we do not recommend use this appraiser in service. But if no matter what you decide to use _FuzzyAppraiser_, further you can find steps to configure MATLAB environment for this feature.

#### Set up Matlab

1. [Install and Configure the MATLAB Runtime](https://www.mathworks.com/help/compiler/install-the-matlab-runtime.html).
Complete this step only if you have not installed the MATLAB Runtime while installing the .NET Assembly. 

2. [Configure the .NET Environment](https://www.mathworks.com/help/compiler_sdk/dotnet/matlab-builder-ne-prerequisites.html).
You can find all necessary libs in [ThingAppraiser/ThingAppraiser/Libraries/FuzzyLogicSystem/MATLAB libs/](https://github.com/Vasar007/ThingAppraiser/tree/master/ThingAppraiser/Libraries/FuzzyLogicSystem/MATLAB%20libs). Add reference to all three libs in this folder to [**Appraisers**](https://github.com/Vasar007/ThingAppraiser/blob/master/ThingAppraiser/Libraries/Appraisers/Appraisers.csproj) project.

#### Additional MathWorks Resources

- [.NET Assembly Integration](https://www.mathworks.com/help/compiler_sdk/dotnet_assemblies.html);
- [.NET MWArray API](https://www.mathworks.com/help/dotnetbuilder/MWArrayAPI/html/N_MathWorks_MATLAB_NET_Arrays.htm).

**Note**: you can compile project with MATLAB only in "x64" solution platform. Check that you set up right platform in your project properties.

### Launch

ThingAppraiser has three ways of communication with user:

- [Desktop application](https://github.com/Vasar007/ThingAppraiser/tree/master/ThingAppraiser/Applications/DesktopApp);
- [Console application](https://github.com/Vasar007/ThingAppraiser/tree/master/ThingAppraiser/Applications/ConsoleApp);
- [Telegram bot service](https://github.com/Vasar007/ThingAppraiser/tree/master/ThingAppraiser/WebServices/TelegramBotWebService).

Desktop app and Telegram bot service cannot appraise data and used for data visualization. They send requests to ThingAppraiser Web services and process responses. On the other hand, Console app uses ThingAppraiser Libraries directly (at this moment). That is why you should launch desktop app and Telegram bot service with Web services but Console can be started without other services.
