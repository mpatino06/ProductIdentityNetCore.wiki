Welcome to the ProductIdentityNetCore wiki!


API
Libreria:

 PackageReference Include="Microsoft.AspNetCore.Identity.EntityFrameworkCore" Version="5.0.4" * 

agregar en startup.cs -> ConfigureServices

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

luego en  startup.cs -> ConfigureServices

 services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
                .AddJwtBearer(option => option.TokenValidationParameters = new TokenValidationParameters
                {
                    ValidateIssuerSigningKey = true,
                    IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(Configuration["JWT:key"])),
                    ValidateIssuer = false,
                    ValidateAudience = false
                });

luego en startup.cs -> Configure

 app.UseAuthentication();

-------------
Azure Translator
---------
1.   Ir a Azure.
2.   Seleccionar crear recurso.
3.   Escribir translator y seleccionar crear.
4.   Una ves creado el recuso lo seleccionas (abre) y da click en "Keys and Endpoint"
5.   Copiar una de las claves

luego configurar en appsettings.json

  "Translator": {
    "url": "https://api.cognitive.microsofttranslator.com/translate?api-version=3.0&to=es",
    "key": "Ocp-Apim-Subscription-Key",
    "value": "175cb23ac5634a0d8d0649866e5f56d3"
  },
  


-------------
Configuración de CORS 
---------
permite acceder a la api.

en  startup.cs -> ConfigureServices

  services.AddCors();

en startup.cs -> Configure

  app.UseCors(a => a.AllowAnyHeader().AllowAnyMethod().AllowAnyOrigin());

