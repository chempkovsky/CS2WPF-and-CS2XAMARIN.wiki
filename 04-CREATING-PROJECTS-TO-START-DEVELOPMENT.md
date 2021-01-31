## Any application has two main parts:
- Client side
- Server side

This presentation explains how to create projects **for the client and server sides**.
- Let's start by organizing folders:
  - **Suppose**, the root folder name for all projects will be

     `C:\Development\WpfDemo`

## Creating C# projects for the Server side.
- CS2WPF is solution level tool. So, let's create four projects, one for each type of object (**Only for cross-project demonstration**):
  - Dm01Entity for Entities Framework Entity classes
  - Dm02Context for Entities Framework DB Context Classes
  - Dm03Views for Views (or ViewModels)
  - Dm04WebApp for Web-Api services
#### Creating Blank Solution.
  - Run Visual Studio
  - Click File/New/Project menu item
  - In the dialog select “**Blank Solution**” and click “next”
  - Enter “WpfDemo” for the Solution name
  - Select “C:\Development\” for the location
  - Click “Create”
#### Creating "ServerProjects" Solution folder.
  - Run Visual Studio
  - Open “WpfDemo” solution
  - In the Solution Explorer right-click the solution node and select “Add/New Solution Folder”-menu item
  - name the folder as "ServerProjects"
#### Creating "ClientProjects" Solution folder.
  - Run Visual Studio
  - Open “WpfDemo” solution
  - In the Solution Explorer right-click the solution node and select “Add/New Solution Folder”-menu item
  - name the folder as "ClientProjects"
#### Creating C# project for Entity classes (Server side).
  - Run Visual Studio
  - Open “WpfDemo” solution
  - In the Solution Explorer right-click "ServerProjects"-folder of the solution node and select “Add/New Solution Folder”-menu item
- Dm01Entity for Entities Framework Entity classes:
  - Run Visual Studio
  - Click File/New/Project menu item
  - In the dialog select “**Class library (.Net Framework)**” and click “next”
  - Enter “Dm01Entity” for the Project name
  - Select “C:\Development\WpfDemo\” for the location
  - Enter “DemoLit” for the solution name
  - Click “Create”
#### Creating C# project for Entity Framework Dbcontext classes (Server side).
- Dm02Context for Entity Framework dbcontext classes:
  - Run Visual Studio
  - Open “DemoLit” solution
  - In the Solution Explorer right-click the solution node and select “Add/New Project”-menu item
  - In the dialog select “**Class library (.Net Framework)**” and click “next”
  - Enter “Dm02Context” for the Project name
  - Click “Create”
#### Creating C# project for Views(or ViewModels) classes (Server side).
- Dm03Views for for Views (or ViewModels) :
  - Run Visual Studio
  - Open “DemoLit” solution
  - In the Solution Explorer right-click the solution node and select “Add/New Project”-menu item
  - In the dialog select “Class library (.Net Framework)” and click “next”
  - Enter “Dm03Views” for the Project name
  - Click “Create”
#### Creating C# projects for Web-Api services (Server side).
- Dm04WebApp for Web-Api services:
  - Run Visual Studio
  - Open “DemoLit” solution
  - In the Solution Explorer right-click the solution node and select “Add/New Project”-menu item
  - In the dialog select “Asp.Net Web Application (.Net Framework)” and click “next”
  - Enter “Dm04WebApp” for the Project name
  - Click “Create”
  - On the “Create a New Asp.Net Web Application”-dialog
  - Select Web Api
  - Under “Authentication” click change and select
  - Individual user account
  - Click “Create”

## PREPARATION STEPS AFTER CREATING PROJECTS
- Step #1:
    - Run Visual Studio 2019
    - Open the “DemoLit” solution, which is located in the folder:
        - C:\Development\Demo\DemoLit
    - Remove "Class1.cs" from each project:
    - Dm01Entity
    - Dm02Context
    - Dm03Views
- Step #3:
    - Run Visual Studio 2019
    - Open the “DemoLit” solution, which is located in the folder:
        - C:\Development\Demo\DemoLit
    - Add “Literature” folder to each project:
        - Dm01Entity
        - Dm02Context
        - Dm03Views

- Step #4:
    - Open the “DemoLit” solution
    - Add reference to
        - System.ComponentModel.DataAnnotations
    - to each project:
        - Dm01Entity
        - Dm02Context
        - Dm03Views
- Step #5:
    - Open the “DemoLit” solution
    - For Dm02Context project add the following NuGet package:
        - EntityFramework
    - For Dm03Views project add the following NuGet package:
        - Newtonsoft.Json
    - For Dm04WebApp project add the following NuGet package:
        - Microsoft.AspNet.WebApi.Cors
- Step #6:
    - Open the “DemoLit” solution
    - In Dm04WebApp project open file:
        - App_Start\WebApiConfig.cs
        - Add “using”:
            - using System.Web.Http.Cors;
        - In the body of the “Register” method add:
            - `config.EnableCors(new EnableCorsAttribute("*", headers:"*", methods:"*"));`
    - In Dm04WebApp project open file:
        - Providers\ApplicationOAuthProvider.cs
        - In the body of the “GrantResourceOwnerCredentials” method add:
          - `context.OwinContext.Response.Headers.Add("Access-Control-Allow-Origin", new[] { "*" });`


- Step #7:
    - It is highly recommended to install in your network or virtual environment the following software:
        - MSSQL 2019 Developer Edition (Free Server)
        - SQL Server Management Studio 18.5 (Free Studio)
