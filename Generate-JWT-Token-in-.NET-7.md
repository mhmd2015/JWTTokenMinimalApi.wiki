Add a new function after the app.run() , its better to add in a separated class but I added to the Program.cs for demo purposes: 

 
![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-501.png]]

 

use a private key like ( but for best working it should be read from appsetting.json) 

    String K = "12345678901234567890123456789012345678901234567890123456789012345678901234567890"; 

     

Then Convert to bytes 

    var key = Encoding.UTF8.GetBytes(K); 

    

And convert to symmetric Security key 

    var skey = new SymmetricSecurityKey(key); 

     

And lastly to SignCredential  

 

    var SignedCredential = new SigningCredentials(skey,SecurityAlgorithms.HmacSha256Signature); 

 

Then Add some Claims 

    var uClaims = new ClaimsIdentity(new[] 

    { 

        new Claim(JwtRegisteredClaimNames.Sub,user.Name), 

        new Claim(JwtRegisteredClaimNames.Email,user.Email) 

    }); 

 

//Add of course the expire date (how long this token will be valid): 

    var expires = DateTime.UtcNow.AddDays(1); 

  

Now to build the token, we need to use the TokenDescriptor and JwtTokenHandler 

    //Create the token Descriptor 

    var tokenDescriptor = new SecurityTokenDescriptor 

    { 

        Subject = uClaims, 

        Expires = expires, 

        Issuer = "MasterBlazor", 

        SigningCredentials = SignedCredential, 

    }; 

    //initiate the token handler 

    var tokenHandler = new JwtSecurityTokenHandler(); 

    var tokenJwt = tokenHandler.CreateToken(tokenDescriptor); 

    var token = tokenHandler.WriteToken(tokenJwt); 

  

   The token now is available and ready to return to the user: 

 

 

 

 

And will add the Minimal API to Build that token and returns it when the email and password are correct in the time of calling /Login function 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-502.png]]
 

 

And now let's test it: 

 

Just run the app and will see a new API method has been listed: 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-503.png]]
 

Just need the email and password to fill then post it to the /Login API 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-502.png]]
 

In the response body it will be a beautiful string that represent to token 

![[https://raw.githubusercontent.com/mhmd2015/JWTTokenMinimalApi/master/Images/b1-502.png]]
 

In the next article I will use this token in Blazor application to authenticate a user there. 

 

 