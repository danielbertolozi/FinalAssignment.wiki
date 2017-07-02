Namespace: `FinalAssignment.Controllers`

The `AccountController` is used for every operation related to Account Login and Creation.

It contains the following methods:

```csharp
public IActionResult Login()
```
**Returns**: `IActionResult` The Action Result for this method.

**Desc**: Returns the Login View.

```csharp
public async Task<IActionResult> Login(LoginViewModel Model)
```
**Params**:

`LoginViewModel Model` LoginViewModel instance loaded with information for Login.

**Returns**: `IActionResult` The Action Result for this method (Async).

**Desc**: Handles the input information to execute Login.

```csharp
public IActionResult Create()
```
**Returns**: `IActionResult` The Action Result for this method.

**Desc**: Returns the Create Account View.

```csharp
public async Task<IActionResult> Create(CreateViewModel Model)
```
**Params**:

`CreateViewModel Model` CreateViewModel instance loaded with information for Account Creation.

**Returns**: `IActionResult` The Action Result for this method (Async).

**Desc**: Handles the input information to execute an Account Creation.

```csharp
public async Task<IActionResult> Logout()
```
**Returns**: `IActionResult` The Action Result for this method (Async).

**Desc**: Executes Logoff.

```csharp
private Object _MapViewModel(CreateViewModel Model);
private Object _MapViewModel(LoginViewModel Model)
```
**Params**:
`CreateViewModel Model` Instance of CreateViewModel with informations to be converted
`LoginViewModel Model` Instance of LoginViewModel with informations to be converted

**Returns**: `Object` The Mapped Model (Medic or Patient)

**Desc**: Maps a CreateViewModel or LoginViewModel into an usable Medic or Patient Model.

```csharp
private Object _VerifyLogon(DatabaseContext Database, LoginViewModel Model)
```
**Params**:

`DatabaseContext Database` An instance of DatabaseContext

`LoginViewModel Model` The Model loaded with Login Information

**Returns**: `Object` Object containing an Entity that matches the Logon Information

**Desc**: Validates Logon information in the Database

```csharp
private ClaimsPrincipal _GetClaimsPrincipal(char AccountType, string Email)
```
**Params**:

`char AccountType` Char indicating the AccountType

`string Email` String containing the User's Email

**Returns**: `ClaimsPrincipal` ClaimsPrincipal Object containing roles and Identities

**Desc**: Gets the Claims Object for authentication