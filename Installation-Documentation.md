# Prerequisites
## Web Server Requirements

> * Windows Server 2016 or higher
> * IIS 7.0 or Higher
> * [Asp.Net Core 3.1 Hosting Bundle](https://dotnet.microsoft.com/download/dotnet-core/3.1)

## Database Server Requirements

> * MariaDB 10.5 or higher or MySQL 8.0 or higher

# Installation

1. On your chosen database server execute the [Generate Schema File](https://github.com/openhousedev/OpenHouse.Core.Web/blob/master/dist/SQL/Generate%20Schema.sql) located in the [/dist/SQL folder](https://github.com/openhousedev/OpenHouse.Core.Web/tree/master/dist/SQL)

2. Create a fresh IIS site for your application. The IIS Application Pool must have the following settings configured:

`Manage Pipeline Mode - Classic`\
`.NET CLR Version - No Managed Code`

3. Copy all other files located in the [/dist/APP folder](https://github.com/openhousedev/OpenHouse.Core.Web/tree/master/dist/APP) folder over to the chosen hosting location

4. Amend the following parameters in the appSettings.json file to point to your chosen database:

`dbServer - Database Server Name`\
`dbCatalog - Created Database Name`\
`dbUser - Database username`\
`dbPassword - Database Password`



