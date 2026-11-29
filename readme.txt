SAIGONBITE - TEAM 3 - PART 3 SUBMISSION
=======================================

1. SOURCE CODE (GitHub)
   Repository : https://github.com/rumnopro0809/saigonbite-group3
   Release tag: v1.0-part3 (created from branch main)
   Release    : https://github.com/rumnopro0809/saigonbite-group3/releases/tag/v1.0-part3
   A source-code .zip of the same tag is submitted as a backup.

2. DEPLOYED WEB APPLICATION
   Main link  : https://qtan1401-001-site1.dtempurl.com/
   Backup demo video (YouTube, in case the host is down):
                https://youtu.be/xCG6grLebYo
   Note: the first request after idle time may take ~15-30 seconds
   (the app migrates and seeds the database on first start).

3. DEMO ACCOUNTS (all use the password  Saigon123!)
   Sign in at /Account/Login
   Role                            Account                      Main pages
   ------------------------------  ---------------------------  ------------------------------------------
   System Admin                    admin@saigonbite.vn          Menu, Brands, Vouchers, R1 revenue, Users,
                                                                UC03 Hubs + rain flag (/Hubs),
                                                                R2 Hub Utilization (/HubReports/HubUtilization),
                                                                Dispatch (/Dispatch)
   Kitchen Staff (District 1 hub)  kitchen.d1@saigonbite.vn     Kitchen board (/Kitchen)
   Shipper                         shipper1@saigonbite.vn       Assigned deliveries (/Shipper)
   Local Customer                  local@saigonbite.vn          Hub menu, place / edit / cancel / track orders
   Foreign Tourist                 tourist@saigonbite.vn        Same as Local Customer + tourist payment methods

4. LOCAL SETUP (SQL Server + EF6 Migrations)
   Stack: ASP.NET MVC 5, Entity Framework 6 Code First, SQL Server, .NET Framework 4.7.2, Windows only.
   Requirements:
     - Visual Studio 2022 with the "ASP.NET and web development" workload
       (or Build Tools 2022 + .NET Framework 4.7.2 targeting pack).
       "dotnet build" does NOT work for these classic MVC 5 projects.
     - SQL Server Express as the named instance .\SQLEXPRESS.
   Steps:
     1. git clone https://github.com/rumnopro0809/saigonbite-group3
        (or unzip the source zip) and open SaigonBite.sln in Visual Studio.
        NuGet packages restore automatically.
     2. Connection string (src/SaigonBite.Web/Web.config):
          Data Source=.\SQLEXPRESS;Initial Catalog=SaigonBiteDb;
          Integrated Security=True;MultipleActiveResultSets=True
        With LocalDB only: change Data Source to (localdb)\MSSQLLocalDB in
        src/SaigonBite.Web/Web.config AND tests/SaigonBite.Tests/App.config.
     3. Set SaigonBite.Web as startup project and press F5 (IIS Express).
        Alternative: powershell -ExecutionPolicy Bypass -File scripts\run-local.ps1
        (builds with MSBuild, serves http://localhost:5099/).
     4. EF6 Migrations: no manual Update-Database is needed. On the first request
        the app (MigrateDatabaseToLatestVersion) creates SaigonBiteDb, applies all
        migrations (InitialCreate, Uc03HubRowVersion) and runs the seeder
        (hubs, brands, menu, vouchers, the 5 demo accounts above).
        Manual alternative in Package Manager Console (default project
        SaigonBite.Infrastructure, startup project SaigonBite.Web):
          Update-Database
   Tests: 170 MSTest tests (Visual Studio Test Explorer). They use a separate
   database, SaigonBiteTests, so data entered in the web app never affects them.

5. TEAM AND USE CASE OWNERS
   UC01 Place and Manage Orders  - Nguyen Hai Trieu   - 524H0072 - GitHub rumnopro0809
   UC02 Manage Menu and Brands   - Duong Pham Thai    - 524H0189 - GitHub ThaiDuong06
   UC03 Manage Hubs and Capacity - Le Quang Tan       - 524H0188 - GitHub qtan1401

6. FILES IN THIS SUBMISSION
   1. Source code: GitHub release v1.0-part3 (+ backup .zip)
   2. readme.txt (this file)
   3. Team03_Part3_Report.pdf (single PDF with bookmarks)
   4. Signed Contribution Statement (1 page, signed by all 3 members)
   Part 3 report sources: docs/part3/*.md in the repository.
   Payments, refunds, OTP and e-mail codes are simulated (Tier 3).
