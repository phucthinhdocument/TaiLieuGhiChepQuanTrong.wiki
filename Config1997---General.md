# Cấu hình các nuget trong asp.net core web api 
<!-- TOC -->

- [Swagger](#swagger)
- [AutoMapper](#automapper)

<!-- /TOC -->
### Swagger 
    1.)intall nuget [swashbuckle.AspNetCore]
    2.)Vao file stapup.cs và vào ConfigService thêm :
        services.AddSwaggerGen(c =>
            {
                c.SwaggerDoc("v1", new Info
                {
                    Version = "v1",
                    Title = "ToDo API",
                    Description = "Mo ta service",
                    TermsOfService = "None",
                    Contact = new Contact
                    {
                        Name = "Shayne Boyer",
                        Email = string.Empty,
                        Url = "https://twitter.com/spboyer"
                    },
                    License = new License
                    {
                        Name = "Use under LICX",
                        Url = "https://example.com/license"
                    }
                });

                // Set the comments path for the Swagger JSON and UI.
                var xmlFile = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
                var xmlPath = Path.Combine(AppContext.BaseDirectory, xmlFile);
                c.IncludeXmlComments(xmlPath);
            });
    3.)Ở phần config thêm đoạn code sau :
                    app.UseSwagger();
                                app.UseSwaggerUI(c=> {
                                    c.SwaggerEndpoint("/swagger/v1/swagger.json", "Core API");
                                });
    4.)Vào edit file.csproj thêm :
        <PropertyGroup>
    <GenerateDocumentationFile>true</GenerateDocumentationFile>
    <NoWarn>$(NoWarn);1591</NoWarn>
    </PropertyGroup>


        Vào những api muốn có note ghi như vd :

        /// <summary>
                /// Deletes
                /// </summary>
                /// <param name="id"></param>
    5.)F5->thưởng thức

### AutoMapper 
    1.) Install : AutoMapper.Extensions.Microsoft.DependencyInjection
    2.) Create class :
    ---------------------------------------------------------------------------
    public static class IMapperConfig
        {
            public static void ImapperConfigService(IServiceCollection services)
            {
                // Auto Mapper Configurations
                var mappingConfig = new MapperConfiguration(mc =>
                {
                    mc.AddProfile(new MappingProfile());
                });

                IMapper mapper = mappingConfig.CreateMapper();
                services.AddSingleton(mapper);
            }	
        }
        -----------------------------------------------------------------------------
        3.) Add in ConfigService :

                IMapperConfig.ImapperConfigService(services);


