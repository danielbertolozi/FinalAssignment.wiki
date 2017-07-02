The `AccountController` is used for every operation related to Account Login and Creation.

It contains the following public methods:

```csharp
public IActionResult Login()
```
**Returns**: `IActionResult` The Action Result for this method.

**Desc**: Returns the Login View.

```csharp
public async Task<IActionResult> Login(LoginViewModel Model)
```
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
**Returns**: `IActionResult` The Action Result for this method (Async).

**Desc**: Handles the input information to execute an Account Creation.

```csharp
public async Task<IActionResult> Logout()
```
**Returns**: `IActionResult` The Action Result for this method (Async).

**Desc**: Executes Logoff.