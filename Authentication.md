# Authentication
`UserController.php`
- Authenticates users based on their email, password, and role (role must be 0).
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
- Logs out the currently authenticated user.
```php
    public function logout()
    {
        Auth::logout();
        return redirect()->back()->with('success','Logout in successfully');
    }
```