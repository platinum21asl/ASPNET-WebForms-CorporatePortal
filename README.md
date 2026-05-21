# 🏢 ASP.NET Web Forms Corporate Portal

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![ASP.NET Web Forms](https://img.shields.io/badge/ASP.NET_Web_Forms-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![HTML/CSS/JS](https://img.shields.io/badge/Frontend-HTML_|_CSS_|_JS-E34F26?style=for-the-badge&logo=html5&logoColor=white)

## 📌 Project Description
**ASPNET Web Forms Corporate Portal** is a full-stack web application built on the **ASP.NET Web Forms** architecture and **C#**. This application is designed as a prototype for an Internal Corporate Management System that facilitates document management, organizational structure (companies and positions), and user management.

> *Historical Note: This project was initially developed as the final documentation (Fullstack Web Pre-Test) of the .NET Bootcamp Batch 7 at Techno Center, and has been refactored into a professional portfolio standard.*

## ✨ Key Features (CRUD)
This application features complete CRUD (Create, Read, Update, Delete) functionality divided into several main modules:
- 📊 **Dashboard:** Main page for data summaries and system navigation.
- 📁 **Document Management:** Manages corporate document archives (`Document`) and their categorization (`Document_Category`).
- 🏢 **Organization Management:** Module for managing subsidiary/branch data (`Company`) and employee roles/positions (`Position`).
- 👥 **User Management:** Module for user registration and access management (`User`).
- 🔌 **API Integration:** Provides basic endpoints for external/internal data communication (`API`).

## 🛠️ Tech Stack
- **Backend:** C# (.NET Framework)
- **Web Framework:** ASP.NET Web Forms
- **Frontend:** HTML, CSS, JavaScript
- **Database:** SQL Server (Scripts/Database files available in `Database_DanielRenato`)

## 📂 Repository Structure
- `/API` - Collection of API services or endpoints.
- `/App_Code` - Global code-behind files and helper classes.
- `/Company`, `/Document`, `/Document_Category`, `/Position`, `/User` - Presentation pages (UI) and specific logic for each business operation module.
- `/Dashboard` - Post-login homepage interface.
- `/Database_DanielRenato` - Contains database backup files or SQL scripts for local table initialization.
- `/assets` - Collection of supporting static files for the UI (CSS, images, external JS libraries).
- `Default.aspx`, `Global.asax`, `Web.config` - Standard core configuration files for an ASP.NET Web Forms application.

## 🚀 Getting Started

### Prerequisites
- [Visual Studio 2019/2022](https://visualstudio.microsoft.com/) with the "ASP.NET and web development" workload.
- [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) (Express or Developer Edition) & SQL Server Management Studio (SSMS).

### Installation Steps
1. **Clone this repository:**
   ```bash
   git clone [https://github.com/platinum21asl/ASPNET-WebForms-CorporatePortal.git](https://github.com/platinum21asl/ASPNET-WebForms-CorporatePortal.git)

2. Database Setup:
   - Open SSMS and create a new database.
   - Run the SQL script located in the /Database_DanielRenato folder to generate the required tables.
3. Project Configuration:
   - Open the Solution file (.sln) or open the folder directly using Visual Studio.
   - Open the Web.config file.
   - Find the <connectionStrings> tag and adjust the Data Source and authentication to connect to your local SQL Server instance.
  
Built to demonstrate .NET Web Forms capabilities.
