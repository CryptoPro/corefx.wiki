## Предварительные настройки
1. Необходимо установить .NET Core SDK,например, загрузив и установив ночную сборку _https://github.com/dotnet/cli/blob/master/README.md#installers-and-binaries _на локальный компьютер.
2. Необходимо установить переменную среды DOTNET_MULTILEVEL_LOOKUP = 0
3. Необходимо поправить конфигурационный файл Nuget, расположенный по указанному пути -  %userprofile%\appdata\roaming\nuget\nuget.config. 
   В него необходимо добавить следующую строку:
   `<add key="dotnet-core" value="https://dotnet.myget.org/F/dotnet-core/api/v3/index.json" />`
4. Необходимо клонировать репозиторий https://github.com/KovtunovSergey/corefx.git в локальный репозиторий, например, в 
_%userprofile%\source\repos\corefxGit\_
5. Выполните в корне директории локального репозитория - _build.cmd_ (например, с параметрами _-framework=netcoreapp -debug)_ 
6. Выполните в корне директории локального репозитория - _build-tests.cmd_
7. В конфигурационный файл Nuget (см. п.3) необходимо добавить ключ с указанием пути к локальной сборке .Net Core,
например, `<add key="local coreclr" value="C:\Users\your_username\source\repos\corefxGit\bin\packages\Debug" />`
8. После каждого билда необходимо не забывать удалять существующую копию пакета из кеша Nuget - 
_%userprofile%\\.nuget\packages\runtime.win-x64.microsoft.private.corefx.netcoreapp_ и _%userprofile%\\.nuget\packages\microsoft.private.corefx.netcoreapp_

Дополнительную информацию можно получить тут - https://github.com/dotnet/corefx/blob/master/Documentation/project-docs/dogfooding.md
