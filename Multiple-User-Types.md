An array of `UserType` can be passed in `AngularTokenOptions` during `init()`.
The user type is selected during sign in and persists until sign out.
`.currentUserType()` returns the currently logged in user.

#### Example:
```javascript
this.tokenService.init({
    userTypes: [
        { name: 'ADMIN', path: 'admin' },
        { name: 'USER', path: 'user' }
    ]
});

this.tokenService.signIn({
    email:    'example@example.com',
    password: 'secretPassword',
    userType: 'ADMIN'
})

this.tokenService.currentUserType; // ADMIN
```