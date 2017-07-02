Welcome to the FinalAssignment wiki!

The documentation for this application will cover the following aspects:
- [ER diagram](https://github.com/danielbertolozi/FinalAssignment/wiki/ER-Diagram)
- [Screen Flow](https://github.com/danielbertolozi/FinalAssignment/wiki/Screen-Flow)
- [Class + Methods Documentation](https://github.com/danielbertolozi/FinalAssignment/wiki/Class---Methods-Documentation)
- [Functional Knowledge](https://github.com/danielbertolozi/FinalAssignment/wiki/Functinal-Knowledge)
## Basic Structure
```
.
├── Controllers
│   ├── AccountController.cs
│   ├── AgendaController.cs
│   ├── AvailabilityController.cs
│   └── HomeController.cs
├── Data
│   └── DbInitializer.cs
├── FinalAssignment.csproj
├── FinalAssignment.csproj.user
├── GlobalSuppressions.cs
├── Models
│   ├── Availability.cs
│   ├── Consults.cs
│   ├── DatabaseContext.cs
│   ├── Mappings
│   │   ├── AvailabilityMap.cs
│   │   ├── ConsultsMap.cs
│   │   ├── MedicsMap.cs
│   │   └── PatientsMap.cs
│   ├── Medics.cs
│   └── Patients.cs
├── Program.cs
├── Startup.cs
├── Util
│   ├── EventManager.cs
│   ├── UniqueValidator.cs
│   └── UserManager.cs
├── ViewModels
│   ├── AgendaViewModel.cs
│   ├── AvailabilityViewModel.cs
│   ├── CreateAssignmentViewModel.cs
│   ├── CreateAvailabilityViewModel.cs
│   ├── CreateViewModel.cs
│   └── LoginViewModel.cs
├── Views
│   ├── Account
│   │   ├── Create.cshtml
│   │   └── Login.cshtml
│   ├── Agenda
│   │   ├── Agenda.cshtml
│   │   └── Create.cshtml
│   ├── Availability
│   │   ├── Configure.cshtml
│   │   └── Create.cshtml
│   ├── Home
│   │   ├── About.cshtml
│   │   ├── Contact.cshtml
│   │   └── Index.cshtml
│   ├── Shared
│   │   ├── Error.cshtml
│   │   └── _Layout.cshtml
│   ├── _ViewImports.cshtml
│   └── _ViewStart.cshtml
├── appsettings.Development.json
└── appsettings.json
```