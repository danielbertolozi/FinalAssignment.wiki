Namespace: `FinalAssignment.Util`

Class `UserManager` provides methods to ease User Management.


```csharp
public Medics RetrieveMedicByEmail(string Email);
public Patients RetrievePatientByEmail(string Email)
```

**Params**:

`string Email` The EMail to be searched.

**Returns**: `Medics/Patients` Object containing the located entity.

```csharp
public List<Medics> RetrieveMedicsList();
public List<Patients> RetrievePatientsList()
```

**Returns**: `List<Entity>` A List Object of the respective Entity.

**Desc**: Retrieves from the Database all registered Entities of a given type.

```csharp
public string GetUserEmail(ClaimsPrincipal User)
```
**Param**: `ClaimsPrincipal User` The User Object from the User to be searched. (Accessible through this.User)

**Returns**: `string` The Email of a given user.

```csharp
public Medics VerifyMedicLogon(string Email, string Password);
public Patients VerifyPatientLogon(string Email, string Password)
```
**Params**:

`string Email` String containing the Email to be searched for.
`string Password` String containing the Password to be compared to.

**Returns**: `Entity` An Object of the respective Entity containing the User Information.

```csharp
public Claim GetUserRole(ClaimsPrincipal User)
```
**Params**:

`ClaimsPrincipal User` The User Object from where the Roles will be retrieved.

**Returns**: `Claim` Claims containing the User Information.

```csharp
public int GetMedicKeyByEmail(string Email);
public int GetPatientKeyByEmail(string Email)
```

**Params**:
`string Email` String containing the Email to be searched for.

**Returns**: `int` The Key of the given Entity.

**Desc** Gets the IDKey from each Medic or Patient.