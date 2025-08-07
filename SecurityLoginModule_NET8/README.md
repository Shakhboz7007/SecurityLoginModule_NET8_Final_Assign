# Security & Login Module (.NET 8 MVC)
- Local Login/Registration using ASP.NET Core Identity
- Facebook Login integration (placeholder App ID/Secret)
- MVC with Controllers and Views

Replace `AppId` and `AppSecret` in `appsettings.json` before deploying.

[

For local: https://localhost:<port>/signin-facebook

For Azure: https://<yourapp>.azurewebsites.net/signin-facebook


]

⚙️ Dependencies to Install:
Run this in the project folder:

dotnet add package Microsoft.AspNetCore.Authentication.Facebook
dotnet add package Microsoft.EntityFrameworkCore.Sqlite


# 🧪 Test the Security Module:

Run the app locally

Go to /Home/Index and try:

Register/login with ASP.NET Identity

Click Facebook Login

Visit /Home/Profile (should only work when logged in)

Log out and log back in to confirm session handling
