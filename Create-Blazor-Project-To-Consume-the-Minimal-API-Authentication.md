Now its time to create a Blazor Full Stack Project to consume the Minimal API and get the token.

Create Blazor WebAssembly

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-601.png]]

Give a name to the project:

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-602.png]]

and be sure to check "ASP.NET Host Core Hosted"

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-603.png]]

You'll see new 3 projects:

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-604.png]]

Rename the existing control that come with template and rename it to AccountController.cs:

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-605.png]]

Add User class in this controller:

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-606.png]]

Then edit the Get method to be able to create a User class and set sample values (Simulate the calling from Login razor page).
and will use the Url of the minimal API address with the route /Login to post the body of user to this method:
to be like this:

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-607.png]]


in the Client Project, just edit the Index.razor:


![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-608.png]]

Then add a simple button to call Login() function.

In the Login there is a call to the AccountController /Get to get the token:


![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-609.png]]

Then show the token in the page

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-610.png]]

Is it nice!