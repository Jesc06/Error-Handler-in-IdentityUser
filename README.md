# Error-Handler-in-IdentityUser
Asp.Net Core Error handler in IdentityUser

<br>

```csharp
 UserIdentity userData = new UserIdentity
 { 
     FirstName = registerAccount.Firtsname,
     MiddleName = registerAccount.MiddleName,
     LastName = registerAccount.LastName,
     Email = registerAccount.Email,
     UserName = registerAccount.Email
 };
 var register = await _userManager.CreateAsync(userData, registerAccount.Password);
 if (register.Succeeded)
 {
     var roles = await _userManager.AddToRoleAsync(userData,"Student");
     if (!roles.Succeeded)
     {
         var errors = string.Join(", ", roles.Errors.Select(e => e.Description));
         throw new Exception(errors);
     }
 }
 else
 {
     var errors = string.Join(", ", register.Errors.Select(e => e.Description));
     throw new Exception($"Failed to create user: {errors}");
 }
```
