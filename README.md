

Dashboard
![Dashboard](project-images/dashboard.png)

Task Kanban Board
![Dashboard](project-images/all_task_kanban_board01.png)



Users can register and login.

They can create projects.

Each project has tasks.

Tasks have 3 states: Todo, InProgress, Done.

---

TaskFlow
A small task management website: 
projects, tasks, a board with To Do / In Progress / Done, login, and editing.

Time needed the first time: about 1 to 2 hours 
(most of it is waiting for downloads and installs). 
After that, starting the app takes 2 minutes.

---

## Table of Contents

1. [What TaskFlow is made of](#what-taskflow-is-made-of)
2. [Install the Programs](#install-the-programs)
3. [Put the project in the right place](#put-the-project-in-the-right-place)
4. [Tell the Project where the Database is](#tell-the-project-where-the-databse-is)
5. [Start the Backend (Window 1)](#start-the-backend-window-1)
6. [Start the Frontend (Window 2)](#start-the-frontend-window-2)
7. [Use the App](#use-the-app)
8. [Stop it and Start it again another day](#stop-it-and-start-it-again-another-day)
9. [Look inside the database (optional)](#look-inside-the-database)
10. [Run the Checks (Tests) (Optional)](#run-the-checks)
11. [Start over with an empty Database](#start-over-with-an-empty-database)
12. [Safety notes](#safety-notes)
13. [Every command in one place](#every-command-in-one-place)

---

## What TaskFlow is made of
```
TaskFlow/
├── TaskFlow.API/                            # Backend — ASP.NET Core Web API (.NET 8)
│   ├── Controllers/
│   │   ├── AuthController.cs                #   /api/auth — register, login
│   │   ├── ProjectsController.cs            #   /api/projects — CRUD
│   │   └── TasksController.cs               #   /api/tasks — CRUD
│   ├── Services/
│   │   ├── AuthService.cs                   #   Authentication logic
│   │   ├── IProjectService.cs               #   Project service interface
│   │   ├── ProjectService.cs                #   Project business logic
│   │   ├── ITaskService.cs                  #   Task service interface
│   │   └── TaskService.cs                   #   Task business logic
│   ├── Models/
│   │   ├── BaseEntity.cs                    #   Shared base (Id, timestamps)
│   │   ├── Project.cs                       #   Project entity
│   │   ├── TaskItem.cs                      #   Task entity
│   │   └── User.cs                          #   User entity
│   ├── DTOs/
│   │   ├── AuthDTOs.cs                      #   Register/Login request & response
│   │   ├── ProjectDTOs.cs                   #   Project request/response shapes
│   │   └── TaskDTOs.cs                      #   Task request/response shapes
│   ├── Data/
│   │   └── AppDbContext.cs                  #   EF Core DbContext
│   ├── Migrations/                          #   EF Core schema migrations
│   ├── Properties/
│   │   └── launchSettings.json              #   Dev server profiles
│   ├── Program.cs                           #   Entry point, DI, middleware pipeline
│   ├── appsettings.json                     #   Base configuration
│   ├── appsettings.Development.json         #   Dev-specific overrides
│   ├── appsettings.Example.json             #   Template for new environments
│   └── TaskFlow.API.csproj
│
└── taskflow-client/                         # Frontend — Angular 17 SPA
    ├── src/
    │   ├── app/
    │   │   ├── core/
    │   │   │   ├── guards/                  #   AuthGuard (route protection)
    │   │   │   ├── interceptors/            #   AuthInterceptor (JWT header)
    │   │   │   ├── models/                  #   TypeScript interfaces (API contracts)
    │   │   │   ├── services/                #   ApiService, AuthService, etc.
    │   │   │   └── utils/                   #   Helpers (token parse, date format…)
    │   │   ├── pages/
    │   │   │   ├── login/                   #   /login
    │   │   │   ├── register/                #   /register
    │   │   │   ├── dashboard/               #   /dashboard
    │   │   │   └── project-detail/          #   /projects/:id
    │   │   ├── app.component.ts
    │   │   ├── app.component.html
    │   │   ├── app.component.css
    │   │   ├── app.config.ts                #   provideRouter, provideHttpClient
    │   │   └── app.routes.ts                #   Route definitions + guards
    │   ├── assets/
    │   │   └── favicon.ico
    │   ├── index.html
    │   ├── main.ts
    │   ├── styles.css
    │   └── test.ts
    ├── angular.json
    ├── karma.conf.js
    ├── package.json
    ├── package-lock.json
    ├── tsconfig.json
    └── tsconfig.spec.json    
```

The three parts
```
  The browser (website on localhost:4200)
  
  Backend (https://localhost:7001)   
  
  Database (SQL Server Express)
```

What you can do in the app: 
register, log in, create projects, add tasks, move tasks between To Do / In Progress / Done, edit a project's name and description, edit a task's title and description, delete things, and see "Last updated" times.

---

## Install the Programs

Keep at least 10 GB of free disk space.


.NET 8 SDK
1. Open your browser and go to: `https://dotnet.microsoft.com/download/dotnet/8.0`

2. Under "SDK 8.0.xxx", find "Windows" and click the "x64" installer. (Choose "SDK")

3. Open the downloaded file. Click Next / Install until it finishes.
Check: `dotnet --list-sdks`


Node.js 22
1. Go to:`https://nodejs.org/en/download`

2. Choose an "LTS" version for Windows, and the "x64" installer (.msi). 

3. Open the file. Click Next. Accept the license. Keep the default options.
   If you see a checkbox about "automatically install the necessary tools", leave it UNTICKED. Click Install.
Check: `node -v`


Angular CLI
In the command prompt: `npm install -g @angular/cli@17`
Wait until it finishes (it can take a few minutes). 
Check: `ng version`


EF Core tool  (creates the database tables)
In the command prompt: `dotnet tool install --global dotnet-ef --version 8.0.10`
Check: `dotnet ef --version`


SQL Server Express  (the database)
1. Go to:   `https://www.microsoft.com/en-us/sql-server/sql-server-downloads`

2. Find "Express" and click "Download now".

3. Open the downloaded file. Choose "Basic".

4. Accept the license. 
Keep the default install location. 
Click Install.
This takes several minutes.

5. When it finishes, you see a screen with a "Connection string" and an instance name.

6. Click "Close".

Check: make sure the database program is running:
Press the Windows key, type  Services , press Enter.
In the list find SQL Server (SQLEXPRESS)
The Status column must say  Running.
If it is empty, right click it -> Start.


Optional: SQL Server Management Studio (SSMS)

SSMS is a window where you can SEE the tables and rows in the database.
You do not need it to run TaskFlow.
Download: `https://aka.ms/ssmsfullsetup`

---

## Put the project in the right place

Create a folder, for example:

Copy the whole TaskFlow folder into it:
`C:\Projects\TaskFlow\TaskFlow.API`
`C:\Projects\TaskFlow\taskflow-client`

Check: open the folder `C:\Projects\TaskFlow` in File Explorer. 
You must see exactly two folders:  `TaskFlow.API`  and  `taskflow-client` .

---

## Tell the Project where the Database is

Open this file with Notepad:
`C:\Projects\TaskFlow\TaskFlow.API\appsettings.json`

Find the line that starts with  `"DefaultConnection"` .
Replace the WHOLE line with this (it is one line):
`"DefaultConnection": "Server=localhost\\SQLEXPRESS;Database=TaskFlowDb;Trusted_Connection=True;TrustServerCertificate=True;"`
(If your SQL Server instance has a different name, replace `SQLEXPRESS` with that name.)

What the whole top of the file should look like:
```
{
 "ConnectionStrings": {
   "DefaultConnection": "Server=localhost\\SQLEXPRESS;Database=TaskFlowDb;Trusted_Connection=True;TrustServerCertificate=True;"
 },
 "Jwt": {
   "Secret": "TaskFlow_SuperSecret_Key_MinLength32Chars!",
   "Issuer": "TaskFlowAPI",
   "Audience": "TaskFlowClient"
 },
 ...
```
Save with Ctrl+S. 
Close Notepad.

Check: open the file again. 
The connection line must show `localhost\\SQLEXPRESS`  with two backslashes.

---

## Start the Backend (Window 1)

Open File Explorer -> go into  `C:\Projects\TaskFlow\TaskFlow.API` 
Click the address bar, type  `cmd` , press Enter.

Check the window shows:   
`C:\Projects\TaskFlow\TaskFlow.API>`

Trust the local security certificate (do this ONCE, ever):
`dotnet dev-certs https --trust`
A pop-up window asks if you want to install a certificate. 
Click Yes.
(This removes browser warnings for https://localhost. It is safe: it only works on your own computer.)

Look for the `Migrations` folder.
Look inside `TaskFlow.API` for a folder named  `Migrations` .
Type and wait until it finishes: `dotnet ef migrations add InitialCreate`

Start the backend:
`dotnet run --environment Development`

Check: wait until you see these lines:
Now listening on: https://localhost:7001
Now listening on: http://localhost:5000
Application started. Press Ctrl+C to shut down.

Leave this Window open. 
It must stay running. 
Do not type in it.

Optional check in the browser. 
Go to:
`https://localhost:7001/swagger`

---

## Start the Frontend (Window 2)

Open a second, new window. 
Easiest way:
File Explorer -> go into  `C:\Projects\TaskFlow\taskflow-client`
Click the address bar, type  `cmd` , press Enter.

Check the window shows:   
`C:\Projects\TaskFlow\taskflow-client>`

First time only, download the packages the website needs: `npm install`
This can take 2 to 10 minutes. 

Start the website: `ng serve`

Check: wait until you see
Local: http://localhost:4200/
and a line like "Application bundle generation complete".

Leave this Window open too.

Open the browser and go to:
`http://localhost:4200`
Espected: a Login page.

---

## Use the App


Create an Account

On the Login page ("Sign in to TaskFlow") click the link "Create one"
(under the Sign In button).

Fill in: Full Name, Email, Password.
- The email must look like an email: name@example.com
- The password needs at least 6 characters.
Click "Create Account". 
You are logged in and see the Dashboard.


Create a Project
Click "New Project". Type a Name (required) and optionally a Description.
Click "Create Project". A card appears.


Open a Project
Click the project's card (or its "Open" button). 
You see the board with three columns: To Do, In Progress, Done.
Under the title you see "Last updated: date, time".


Add a Task
Click "Add Task". Type a Title (required) and optionally a Description.
Click "Add Task". The task appears in the To Do column.


Move a Task
To Do         -> click "Start"  (moves to In Progress)
In Progress   -> click "Done"   (moves to Done) or the undo arrow (back to To Do)
Done          -> click "Reopen" (moves back to In Progress)


Fix a Mistake (Edit)

Project name or description:
Click the pencil icon next to the project title. 
Change the text. 
Click Save. 
(Cancel closes the form without changing anything.)
    
Task title or description:
Click the pencil icon on the task card. Change the text. Click Save.
The "Last updated" time changes to now. 
A title cannot be empty or only spaces: the Save button stays grey until it is valid.
Only one thing can be edited at a time.
Moving a task with Start / Done / Reopen also changes its "Last updated".


Delete
Click the red trash icon. 
A small box asks you to confirm. 
Click OK.
WARNING: deleting a PROJECT also deletes ALL its tasks. 
This cannot be undone.


Log Out
Top right, click the arrow-out icon (Logout).


Times
"Last updated" is shown in YOUR computer's local time. 
The database stores the time in UTC (world time).


Your Data is Private
Each person only sees their own projects.

---

## Stop it and Start it again another day


To Stop:
Click inside each black window and press Ctrl+C. 
If it asks "Terminate batch job (Y/N)?" type  Y  and press Enter.
Then close the windows.
Your data is NOT lost. 
It is saved in the database.

To Start again:
1. Make sure SQL Server is running (Services -> SQL Server (SQLEXPRESS) -> Running). 
It normally starts by itself when Windows starts.

2. Window 1: 
open cmd inside `TaskFlow.API`, then type `dotnet run --environment Development`
and wait for `"Now listening on: https://localhost:7001"`.

3. Window 2: 
open cmd inside taskflow-client, then type `ng serve`
and wait for `"Local: http://localhost:4200/"`.

4. Open  `http://localhost:4200`  in the browser.

If logged out: that is normal after 24 hours. 
Log in again.

---

## Look inside the database (optional)

1. Open SSMS. 
In the connection window:
```
Server type:     Database Engine
Server name:     localhost\SQLEXPRESS
Authentication:  Windows Authentication
```

2. Click "Options >>" at the bottom left, then tick the box
`"Trust server certificate"`. (This fixes the red certificate error.)

3. Click Connect.

4. On the left open: Databases -> TaskFlowDb -> Tables.
You see: dbo.Users, dbo.Projects, dbo.Tasks, dbo.__EFMigrationsHistory.

5. To see the rows: right-click a table -> "Select Top 1000 Rows".
Or click "New Query" at the top and type:
```
SELECT Id, Name, Email FROM Users;
SELECT Id, Name, Description, CreatedAt, UpdatedAt FROM Projects;
SELECT Id, Title, Description, Status, UpdatedAt FROM Tasks;
```
Then press F5 (or the "Execute" button).

6. IMPORTANT: In the Users table the password is NOT readable. 
It is shown as a long scrambled text (a "hash"). That is intentional and correct.

7. Do not edit rows by hand while the app is running.

---

## Run the Checks (Tests) (Optional)

1. 
Website tests (needs Google Chrome installed):
In Window 2's folder (taskflow-client), open a new window there and
type:
ng test
A Chrome window opens, the tests run, and the window shows a line like
TOTAL: ... SUCCESS
(the number is how many tests the project has; it is 75 if the new edit feature tests were added. 
What matters: it says SUCCESS and no FAILED.)
Press Ctrl+C to stop.

---

## Start over with an empty Database

WARNING: this DELETES every user, project and task.

1. Stop the backend (Window 1: Ctrl+C).
2. In Window 1 (folder TaskFlow.API) type:
`dotnet ef database drop --force`

3. Start the backend again:
`dotnet run --environment Development`
It re-creates the tables by itself. 
The site is empty again, register a new account.

If the tables ever go missing and you see  Invalid object name 'Users' :
stop the backend, then in TaskFlow.API type
`dotnet ef database update`
and start it again.

---

## Safety notes

1. This app is for use on your own computer (localhost). 

2. The file `appsettings.json` contains a "Jwt Secret". 

3. Never type your real email password into the Register page. 
Use a test password. (Passwords are stored scrambled, but this is a practice app.)

4. "npm install" warnings about vulnerabilities are normal for an older Angular version. 
Do not run "npm audit fix --force".

5. .NET 8 reached end of support on 10 November 2026.

---

## Every command in one place

One time install checks
`dotnet --list-sdks`                       -> a line starting with 8.
`dotnet --list-runtimes`                   -> Microsoft.AspNetCore.App 8.x.x
`node -v`                                  -> v22 or higher
`npm -v`                                   -> a number
`ng version`                               -> Angular CLI: 17.x.x
`dotnet ef --version`                      -> 8.0.10


One time setup
`npm install -g @angular/cli@17`
`dotnet tool install --global dotnet-ef --version 8.0.10`
`dotnet dev-certs https --trust`           (click Yes)
(inside taskflow-client)  `npm install`


Every time Window 1 (folder: TaskFlow.API)
`dotnet run --environment Development` -> wait for `"Now listening on: https://localhost:7001"`

Every time Window 2 (folder: taskflow-client)
`ng serve` -> wait for `"Local:http://localhost:4200/"`

Open in the Browser
`http://localhost:4200`                    the app
`https://localhost:7001/swagger`           the backend's test page

Stop
Ctrl+C in each black window.

Database
`dotnet ef database update`                create / update the tables
`dotnet ef database drop --force`          DELETE the database (!)
`dotnet ef migrations add InitialCreate`   only if there is no Migrations folder

Tests
`ng test`                                  (in taskflow-client)

Addresses
Website ........ `http://localhost:4200`
Backend(API) ... `https://localhost:7001`
Swagger ........ `https://localhost:7001/swagger`
Database ....... `localhost\SQLEXPRESS`  ->  TaskFlowDb  (one backslash when typing it in SSMS, two backslashes inside appsettings.json)
