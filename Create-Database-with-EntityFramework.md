Create a folder in the project, name it "Data" 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-401.png]]
 

Create a new class, name it User 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-402.png]]
 

Simply add required fields for identify the user in the system, in general the email and password is the traditional but you can use different type, and this is the good time to build the way you need by modifying the User class. 


 ![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-403.png]]

Also there is possible to add more classes like Roles, Permission but the goal of this blog is just to demo the generating token in simple way. 



Now it's time for creating the DBContext class that will represent the tables for user class, let's call it DbUsersContext: 

 
 ![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-404.png]]

 

And will build this class manually to understand the minimum requirement to build class in "Code First DB Model" 



First of all, let's add the classes that expecting to see table for each of them in the Database. 

To create a table for any class requires to use DbSet type, but this one is a type inside the Microsoft.EntityFramework.Core, so its required to add from Nuget 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-405.png]]


From Nuget select the 3 packages that will make the connection to SQL  

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-406.png]]
 

But for "testing purposes" its possible to use the Sqlite database base instead of SQL, so its required to install that related package: 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-407.png]]
 

After installing all these packages, let's return to the DbContext Class, and when try to solve the DbSet, the using option is now in the solving list: 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-408.png]]
 

If there is more tables you need to add, just create a class and a new line in the DbUsersContext a line of DbSet: 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-409.png]]
 

That's it. 

 

Let's try to tell the DbContext where is the data that should create these tables and be connected with this project 

There is an overridable function should add to the DbUsersContext to choose what type of database and whre is that database 


 ![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-410.png]]

 

Then inside this function, if you decided to use the SQL server, then it should be like this: 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-411.png]]
 

But for quick test its possible to use Sqlite, like this: 


 ![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-412.png]]

 

Now its time to create the DB and with all tables that add to the DbUsersContext 



In the Package Manager Console type this command: 

 ![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-413.png]]
 

The result should be like this: 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-414.png]]
 

And there is a new folder been create called "Migration" under the project, contains 2 files: 


![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-415.png]]

And now we are ready to create the database by issuing this command : 

 
 ![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-416.png]]

 

The result will be like this: 

 ![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-417.png]]
 

And there is a new file "users.db" has been created inside the project: 


  ![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-418.png]]

 

 

 

 

 