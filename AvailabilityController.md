Namespace: `FinalAssignment.Controllers`

The `AvailabilityController` provides methods and entry points for the Availability screens.

It provides the following methods:

```csharp
public IActionResult Configure()
```

**Returns**: `IActionResult` The Action Result for this method.

**Desc**: Returns the Application View preloaded with User's information.

```csharp
public IActionResult Create()
```

**Returns**: `IActionResult` The Action Result for this method.

**Desc**: Returns the Create View preloaded with information for use with the Dropdowns.

```csharp
public async Task<IActionResult> Create(Availability Model)
```
**Params**: 

`Availability Model` Availability Entity filled with information from the User's Input.

**Returns**: `Task<IActionResult>` The Action Result for this method (Async).

**Desc**: Creates an Availability Entry based on a provided entity.

```csharp
private List<Availability>[] _GetEventsListFromUser(int MedicKey)
```
**Params**: 

`int MedicKey` The Key for the User to fetch events from

**Returns**: `List<Availability>[]` Array containing Lists of Availability Entities.

**Desc**: Retrieves a formatted list containing Availability options for a given user, to be used on the Application.

```csharp
private List<Availability> _GetEventsFromUser(int MedicKey)
```
**Params**: 

`int MedicKey` The Key for the User to fetch events from

**Returns**: `List<Availability>` A list of Availabilities Object.

**Desc**: Retrieves a List Object containing all Availability Entities for a given user.

```csharp
private List<Availability>[] _InitializeAvailabilityList(List<Availability>[] AvailabilityList)
```
**Params**: 

`List<Availability>[]` Array containing Lists of Availability Entities.

**Returns**: `List<Availability>[]` The entry Array initialized with Initial Values.

**Desc**: Initializes a `List<Availability>[]` Object to be used with the application.
