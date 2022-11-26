Create "ASP.NET Core Web API" project 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-1.png]]

 

Set the name of the project, and Location:  

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-2.png]]
 

Then uncheck the "Use Controller" checkbox to switch for Minimal API and OpenAPI: 


 ![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-3.png]]

 

Then build the EntityFramework [Building Database using EntityFramework](https://github.com/mhmd2015/JWTTokenMinimalApi/wiki/Generating-JWT-Token-in-Minimal-API-.NET-7)



So when you created the EntityFramework DBContet and connected to the Database, now it’s the time to create the Minimal API functions: 

 

Open the Program.cs 

And add the DbUsersContext to the Services collection of DependencyInjection 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-4.png]] 
 

 

And before app.run() method, add the functions of the API 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-5.png]] 


 

Add the Minimal API Method: 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-6.png]] 
 

Or the best option is adding the async/await style to this function: 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-7.png]] 
 

One more function and the testing will be easy and clear, by creating the Add function: 
So after the GetUsers, Add the AddUser 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-8.png]] 
 

Now its time to test, just run the app: 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-9.png]] 
 

And let's add a user: 

Click on "Post" to add the user: 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-10.png]] 

 

And then on the try: 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-11.png]] 

There is a structure of the class that created earlier in the EntityFramework section needs to fill and post: 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-12.png]] 

And hit "Execute" 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-13.png]] 
 

The result will be in the response, shows a successful submit (Post) 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-14.png]] 
 

 

Then we can test the first method "GetUsers" after we have a new record in the database 

Click on the GET 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-15.png]] 

 

And you'll see the result: 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-16.png]] 
 

This is in details how to interact with EntityFramework and Minimal API in .NET 7 

 

The next step is how to add a method in Minimal API that will create a token for user and return it simply through a POST call.