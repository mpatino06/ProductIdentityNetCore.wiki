Welcome to the ProductIdentityNetCore wiki!


API
Libreria:

 PackageReference Include="Microsoft.AspNetCore.Identity.EntityFrameworkCore" Version="5.0.4" * 

agregar en startup

          `  services.AddIdentity<IdentityUser, IdentityRole>()`
                `.AddDefaultTokenProviders()`
                `.AddEntityFrameworkStores<ApplicationDbContext>();`
