# Hi, I'm Ethan Kistan

Graduate software developer working in C#, .NET and Kotlin. I build back ends and the desktop and Android apps that use them.

Bachelor of Computer and Information Sciences in Application Development, The IIE at Emeris: all modules completed December 2026, 84% average with distinctions in 20 modules.

**Open to graduate and junior developer roles from January 2027.** Based in Durban, South Africa; open to relocating or working remotely.

**Portfolio:** [ethankistan.github.io](https://ethankistan.github.io) · **LinkedIn:** [ethan-kistan](https://www.linkedin.com/in/ethan-kistan-b04353339/) · **Email:** ethankistan25@gmail.com

## Featured project

### [Sacks Packaging LMS](https://github.com/EthanKistan/sacks-packaging-lms)

A logistics management system for a Durban packaging manufacturer, live on Microsoft Azure. It replaces a shared Excel distribution sheet, a fleet spreadsheet and WhatsApp with one desktop app for planning, dispatch, live tracking and proof of delivery, plus an Android app for drivers. I lead the team of six and am the top contributor (125 of 227 commits).

[![Live tracking screen](https://raw.githubusercontent.com/EthanKistan/sacks-packaging-lms/main/screenshots/tracking.png)](https://github.com/EthanKistan/sacks-packaging-lms)

My part:

- Led the team: planned the project, assigned work and made the key technical and design decisions.
- Worked directly with the client's customer services and logistics staff to rework how they plan and dispatch deliveries.
- Designed and built the ASP.NET Core API and EF Core data layer, moved the database from SQLite to Azure SQL, and migrated six areas of the app onto the API.
- Built the Distribution Plan (which imports customer services' own Excel order files), Logistics and Messaging screens.
- Integrated live fleet tracking from the Cartrack API on Google Maps: truck positions every 5 seconds (down from 30), fuel and battery telemetry, geofences and ETA.
- Added JWT sign-in and per-screen permissions enforced on every request.
- Cut update downloads from about 110 MB to about 20 MB with Velopack delta updates, released through a tag-driven GitHub Actions pipeline.
- Contributed to the team's 138-test CI suite, which runs against a real SQL Server in a container (Testcontainers).

[Case study](https://github.com/EthanKistan/sacks-packaging-lms) · [Presentation video](https://youtu.be/2Im0VTIoqD8)

### [MyCircle](https://github.com/EthanKistan/mycircle)

A native Android app for finding local hobby groups and organising meetups. Built in a team of four; I was the UI developer.

- Built the interface in Kotlin and Jetpack Compose: 12 screens, the navigation graph, the theme and the shared components.
- Defined the repository interface the screens read from, so teammates could replace mock data with the live API without changing the UI.
- Added English, Afrikaans, isiZulu and isiXhosa, and made the date and time pickers work with screen readers.

[Case study](https://github.com/EthanKistan/mycircle) · [Demo video](https://youtu.be/yUldSx-1WgI)

## Other projects

- **[Smart-X IoT Mesh Gateway](https://github.com/EthanKistan/smart-x-iot-gateway)** (solo): .NET 10 Minimal API and Blazor WebAssembly console that takes in sensor readings from a simulated ESP32 network, with priority-queue alerting and Docker Compose.
- **[TechMove GLMS](https://github.com/EthanKistan/techmove-glms)** (solo): ASP.NET Core MVC front end and JWT-secured Web API with EF Core and SQL Server in Docker Compose, tested with xUnit.
- **[HustleHub+](https://github.com/EthanKistan/hustlehub-plus)** (team of four): MERN freelance marketplace with role-based access; I built the gig data model and API, and the Postman/Newman tests.
- **[DimeTime](https://github.com/EthanKistan/dimetime)** (team of four): Kotlin budget-tracking Android app on Firebase; top contributor (29 of 53 commits).

## Tech stack

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET_10-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF_Core-512BD4?style=for-the-badge&logo=nuget&logoColor=white)
![Blazor](https://img.shields.io/badge/Blazor-512BD4?style=for-the-badge&logo=blazor&logoColor=white)
![WPF](https://img.shields.io/badge/WPF-0C54C2?style=for-the-badge&logo=windows&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![xUnit](https://img.shields.io/badge/xUnit-5E1F87?style=for-the-badge&logo=dotnet&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

## How I work

I use Claude Code as a tool I direct: I ask it for options, make every decision myself, and check what it produces with automated tests and by reviewing changes before they are merged.

## Get in touch

Email me at ethankistan25@gmail.com. I'm happy to walk through the code or the architecture of anything here.
