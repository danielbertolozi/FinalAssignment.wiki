Namespace: `FinalAssignment.Util`

Class `MedicsUniqueValidator` and `PatientsUniqueValidator` implements the Email UNIQUE Constraint for the Medics and Patients Entity. It is based over `FluentValidation`.

```csharp
private bool BeUniqueEmail (string Email)
```
**Params**:

`string Email` The Email to be verified.

**Desc**: Verifies if an Email isn't already being used.