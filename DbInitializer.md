Namespace: `FinalAssignment.Data`

Class `DbInitializer` is responsible for providing Test Data for the application.
It loads the SQLite Database with users (both Medics and Patients).

It provides the following entry point:

```csharp
public static void Initialize(DatabaseContext Context)
```

Which then will proceed with the whole process.

It also provides the following private methods:

```csharp
private static Boolean _VerifyExistingData (DatabaseContext Context)
```
**Returns**: `boolean` True if there is already data populated in the Database.

**Desc**: Verifies if running the `Initialize` method is really necessary.

```csharp
private static List<Medics> _GenerateMedicsList ();
private static List<Patients> _GeneratePatientsList ()
```
**Returns**: `List<Entity>` A list of the appropriate entity.

**Desc**: Returns a list object containing all the Medics or Patients registered in the Database.