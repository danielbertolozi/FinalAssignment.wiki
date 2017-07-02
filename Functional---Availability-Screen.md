The Availability Screen is used by Medics to inform when they are not available for scheduling consultations.

The application is divided between two views:

## Configure

The Configure View is the entry point of the application.
It contains a table, which informs the events per day of week that are already registered by the User.
The table is loaded by an Array of Lists of Entities (`List<Availability>[]`), where the Lists contains the events and the Array represents the Day of the Week.
The view also provides a button to go to the Create Screen.

## Create

The Create View enables the user to create a new Availability Object.
It allows the user to select the day of the week, the Start and End Time or select if it's an All Day Event.