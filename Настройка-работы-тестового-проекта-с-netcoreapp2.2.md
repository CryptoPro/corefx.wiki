В качестве проекта для проведения тестирования можно использовать тесты из https://github.com/KovtunovSergey/GostCryptography (fork проекта https://github.com/AlexMAS/GostCryptography, перенесенный на .Net Core)

**1.** Собираем CoreFX (Microsoft.Private.CoreFx.NETCoreApp.4.6.0-preview1-26622-0 и runtime.win-x64.Microsoft.Private.CoreFx.NETCoreApp.4.6.0-preview1-26622-0.nupkg)

**2.** Удаляем все установленные SDK и .NET Core runtimes

**3.** Устанавливаем .NET Core runtimes с версией 2.2 и выше отсюда https://github.com/dotnet/core-setup#daily-builds

**4.** Устанавливаем Latest Daily Build .NET Core SDK отсюда https://github.com/dotnet/cli/blob/master/README.md#looking-for-v1-of-the-net-core-tooling

**5.** Изменяем следующие файлы в соответствующей директории SDK (например,  в C:\Program Files\dotnet\sdk\2.1.400-preview-008942\Sdks\Microsoft.NET.Sdk\targets):

* в _Microsoft.NET.SupportedTargetFrameworks.props_ добавляем

`<ItemGroup>`
`...`
  `<SupportedTargetFramework Include=".NETCoreApp,Version=v2.2" DisplayName=".NET Core 2.2" />`
`</ItemGroup>`

* в _Microsoft.NET.TargetFrameworkInference.targets_ исправляем строку

`    <NETCoreAppMaximumVersion>2.1</NETCoreAppMaximumVersion>`

на строку

`    <NETCoreAppMaximumVersion>2.2</NETCoreAppMaximumVersion>`

**6.** В тестовом решении обновляем файлы проектов (если необходимо):

`  <ItemGroup>`

    <PackageReference Include="Microsoft.Private.CoreFx.NETCoreApp" Version="4.6.0-preview1-26622-0" />

  `</ItemGroup>`

  `<PropertyGroup>`

    <PackageConflictPreferredPackages>Microsoft.Private.CoreFx.NETCoreApp;runtime.win-x64.Microsoft.Private.CoreFx.NETCoreApp;$(PackageConflictPreferredPackages)</PackageConflictPreferredPackages>

    <TargetFramework>netcoreapp2.2</TargetFramework>

    <RuntimeFrameworkVersion>2.2.0-preview1-26525-01</RuntimeFrameworkVersion>

    <RuntimeIdentifier>win-x64</RuntimeIdentifier>

  `</PropertyGroup>`

* Значение версии `Microsoft.Private.CoreFx.NETCoreApp` берём из названия файла _Microsoft.Private.CoreFx.NETCoreApp.4.6.0-preview1-26622-0.nupkg_, расположенного в директории собранной версии CoreFX, например, ...\corefx\bin\packages\...(Debug или Release).

* Значение версии `<RuntimeFrameworkVersion>` берём из перечня установленных Microsoft.NETCore.App, выполнив `dotnet --info` (раздел .NET Core runtimes installed)