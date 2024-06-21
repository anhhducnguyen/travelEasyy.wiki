# Authentication

## Concept Session PHP: 
- Allows storing user information in the browser
browse (username, product category, ...) throughout
their working process.
- Session information is temporary and will be deleted later
when the user leaves the Web application.
- If necessary, information must be stored in the database.

## How it works
- Sessions work by creating a unique address
(UID) for each user.
- UID has a value of a random number sequence.
- UID can be stored in COOKIE or otherwise
transmit to URL.
- In addition to a UID, it is possible to declare, initialize, and use one
number of other session variables, all of which have prices
value for each user when they access the application
Web application.

## Session lifetime
- Configure session lifetime in Laravel by going to `config\session.php`

```php
// The default value of 120 minutes will be used.
'lifetime' => env('SESSION_LIFETIME', 120),
```

`UserController.php`
## Authenticates users based on their email, password, and role.
```php
use Illuminate\Support\Facades\Auth;

    public function storeLogin(Request $req)
    {
       if(Auth::attempt(['email'=>$req->email,'password'=>$req->password,'role'=> "user"]))
       {
            return redirect()->route('index')->with('success','Logged in successfully');
       } else {
            return redirect()->back()->with('error','Login failed, please log in again!');
       }
    }
```
## Logs out the currently authenticated user.
```php
    public function logout()
    {
        Auth::logout();
        return redirect()->back()->with('success','Logout in successfully');
    }
```
## Store user information
```html
@if(Auth::check())
   <!-- Displayed if the user is logged in -->
   <a href="{{route('account')}}" id="account">{{ Auth::user()->name }}</a>
   <a href="{{route('logout')}}" id="a_logout">Log out</a>
@else
   <!-- Displayed if the user is not logged in -->
   <a href="{{route('login')}}" id="login">Log in</a>
   <a href="{{route('register')}}" id="register">Register</a>
@endif
```