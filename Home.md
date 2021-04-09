Welcome to the ProductIdentityNetCore wiki!


API
Libreria:

 PackageReference Include="Microsoft.AspNetCore.Identity.EntityFrameworkCore" Version="5.0.4" * 

agregar en startup.cs

         services.AddIdentity<IdentityUser, IdentityRole>()
                .AddDefaultTokenProviders()
                .AddEntityFrameworkStores<ApplicationDbContext>();
----------
Agregrar en Packages manager console el siguiente comando para genera la tablas identity
PM> add-migration AddIdentity

luego
PM> update database

-------------
JWT
---------
agregar packages Microsoft.AspNetCore.Authentication.JwtBearer

luego en  startup.cs

 services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
                .AddJwtBearer(option => option.TokenValidationParameters = new TokenValidationParameters
                {
                    ValidateIssuerSigningKey = true,
                    IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(Configuration["JWT:key"])),
                    ValidateIssuer = false,
                    ValidateAudience = false
                });
