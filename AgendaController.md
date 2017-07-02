Namespace: `FinalAssignment.Controllers`

The `AgendaController` is used for every operation related to the Agenda screen

It contains the following public methods:

```csharp
public IActionResult Agenda()
```
**Returns**: `IActionResult` The Action Result for this method.

**Desc**: Returns the Agenda View.


```csharp
public IActionResult Create()
```
**Returns**: `IActionResult` The Action Result for this method.

**Desc**: Returns the Create New Assignment View.

```csharp
public IActionResult Create(CreateAssignmentViewModel Model)
```
**Params**:

`CreateAssignmentViewModel Model` The ViewModel object containing the Assignment Info.

**Returns**: `IActionResult` The Action Result for this method.

**Desc**: Creates a new Assignment for the current user and the specified Patient/Medic. Attaches manually the correspondent Key/ID to the entities and pass validations before doing anything.

```csharp
private List<Consults> _FetchEventsFromUser()
```
**Returns**: `List<Consults>` List of consults related to the Current User.

**Desc**: Gets the Events for the current user.

```csharp
private List<SelectListItem> _GetMedicsSelectList()
```
**Returns**: `List<SelectListItem>` List of SelectListItem containing all available Medics registered in the Database.

**Desc**: Gets the available Medics to feed the Dropdown in the Creation Screen.

```csharp
private List<SelectListItem> _GetPatientsSelectList()
```
**Returns**: `List<SelectListItem>` List of SelectListItem containing all available Patients registered in the Database.

**Desc**: Gets the available Patients to feed the Dropdown in the Creation Screen.

```csharp
private List<SelectListItem> _GetClassificationsSelectListItem()
```
**Returns**: `List<SelectListItem>` List of SelectListItem containing all available Consult Classifications registered in the Application.

**Desc**: Gets the available Classifications to feed the Dropdown in the Creation Screen.

```csharp
private int _AttachMedicKey(string MedicKey)
```
**Params**:

`string MedicKey` The key for the current Medic

**Returns**: `int` Returns the Key for the current medic.

**Desc**: Fetches the Current Logged Medic Key.

```csharp
private int _AttachPatientKey(string PatientKey)
```
**Params**:

`string PatientKey` The key for the current Patient

**Returns**: `int` Returns the Key for the current patient.

**Desc**: Fetches the Current Logged Patient Key.

```csharp
private AgendaViewModel _LoadAgendaData()
```
**Returns**: `AgendaViewModel` Returns an AgendaViewModel to be used with the view.

**Desc**: Gets a ViewModel loaded with Consults from the current user.

```csharp
private void _LoadCreateData()
```

**Desc**: Loads values into the ViewBag to be used with each DropDown, or to display/hide some fields in the screen.