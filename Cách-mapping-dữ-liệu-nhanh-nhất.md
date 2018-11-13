# Cách mapping dữ liệu
<!-- TOC -->

- [SqlServer](#sqlserver)
- [DB2](#db2)

<!-- /TOC -->
### SqlServer


    1.)insert package nuget :
		1) Microsoft.EntityFrameworkCore
		2) Microsoft.EntityFrameworkCore.SqlServer
		3) Microsoft.EntityFrameworkCore.SqlServer.Design
		4) Microsoft.EntityFrameworkCore.Tools.DotNet
    
```
2.)Edit pj.cs //cmd tai pj :
        <ItemGroup>
        <DotNetCliToolReference Include="Microsoft.EntityFrameworkCore.Tools.DotNet" Version="2.0.0" />
        </ItemGroup>

```
```

3.)Run cmd :
    *Là docker :
	dotnet ef dbcontext scaffold "Server=localhost, 1401;Database=tomssl_sql;User Id=sa;Password=Str0ngPassword!;" Microsoft.EntityFrameworkCore.SqlServer -o Model
    *Là Sql :
    dotnet ef dbcontext scaffold "Server=PHUCTHINH\SQL;Database=DBCommon;User Id=sa;Password=1;" Microsoft.EntityFrameworkCore.SqlServer -o Model -f


```
### DB2

```
    1. Create a folder for the project

mkdir SampleScaffold

    2. Then navigate to newly created folder (SampleScaffold).

          cd SampleScaffold

    3. Create .NET Core console project using the .NET Core command-line interface (CLI)

dotnet new console 

    4. Add a reference to the IBM.EntityFrameworkCore Nuget package

          dotnet add package IBM.EntityFrameworkCore -v 1.2.2.100      

    5. Add a reference to Microsoft.EntityFrameworkCore.Tools.DotNet as a DotNetCliToolReference entry in the SampleScaffold.csproj file as follows:

         <ItemGroup> 
             <DotNetCliToolReference Include="Microsoft.EntityFrameworkCore.Tools.DotNet" Version="2.0.0" />
         </ItemGroup>

    6. Restore dependencies and project-specific tools that are specified in the .csproj project file.

                    dotnet restore 

    7. To generate model use the dbcontext Scaffold command. The command has two required arguments i.e. a connection string and a provider.
	
trong linux thi truoc khi chay lenh scaffold thi chay lenh nay truoc :
export LD_LIBRARY_PATH=~/.nuget/packages/ibm.data.db2.core-lnx/1.2.2.100/build/clidriver/lib

dotnet ef dbcontext scaffold "server=localhost:60000;uid=user1;pwd=pass1;database=sample" IBM.EntityFrameworkCore -o  samplemodel  --schema   myschema  -f



*************example: dotnet ef dbcontext scaffold "server=localhost:50000;uid=db2inst1;pwd=db2inst1-pwd;database=hibern8" IBM.EntityFrameworkCore -o  samplemodel  --schema   DB2INST1  -f

    8. Once you have executed the command, you will see that a samplemodel folder has been created in the project folder, containing a collection of class files corresponding to all tables mapped to entities in addition to a file for the DbContext class.
```