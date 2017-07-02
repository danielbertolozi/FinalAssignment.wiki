Namespace: `FinalAssignment.Util`

Class `EventManager` is responsible for validating all User Inputs that might cause some kind of conflict; e.g. overlapping events or a wrong consultation type.

It possess the following constructor:

```csharp
public EventManager(string UserMail, UserManager UserManager, DatabaseContext Context);
public EventManager(Patients Patient, UserManager UserManager, DatabaseContext Context)
```

**Params**: 

`string UserMail` String containing the Email of the User which is going to be managed.

`Patients Patient` Patient Entity to be managed.

`UserManager UserManager` Instance of UserManager

`DatabaseContext DatabaseContext` Instance of DatabaseContext

It provides the following public methods:

```csharp
public void CheckAgainst()
```

**Desc**: (Not implemented) Check against another User to see whether there are incompatibilities between their agendas.

```csharp
public int ReClassifyConsult()
```

**Returns**: `int` The new type of the consult.

**Desc**: Performs several validations to identity the best option for a consultation for a given user. It may be of type `First Consult` (1), `ReConsult` (2) or `Routine Consult` (3).

***

```csharp
private bool _CheckAgainstFirstConsult(int PatientKey)
```
**Params**:

`int PatientKey` The key for the patient to be checked against.

**Returns**: `boolean` True if the consult should be of type 1 (First Consult)

```csharp
private bool _CheckAgainstReConsult(int PatientKey)
```
**Params**:

`int PatientKey` The key for the patient to be checked against.

**Returns**: `boolean` True if the consult should be of type 2 (Routine Consult)