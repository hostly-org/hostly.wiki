# Quickstart
## Install Packages
1. Install Hostly

```
Install-Package Hostly -Version 1.1.2
```
2. Install platform specific package

*For Android:*
```
Install-Package Hostly.Android -Version 1.1.2
```
*For iOS:*
```
Install-Package Hostly.iOS -Version 1.1.2
```
Run the Xamarin host builder in your activity (Android) Or app delegate (iOS):
```
new XamarinHostBuilder()
                .UseApplication<App>()
                .UseStartup<Startup>()
                .UsePlatform(this)
                .Build()
                .StartAsync().Wait();
```
# Installation
## Packages
Please install all of the packages described below
### Hostly [NuGet link](https://www.nuget.org/packages/Hostly/)
This is the core package and is necessary on any Xamarin app.

#### Package manager
```
Install-Package Hostly -Version 1.1.2
```
#### .NET CLI
```
dotnet add package Hostly -Version 1.1.2
```
#### PackageReference
```
<PackageReference Include="Hostly" Version="1.1.2" />
```
#### Paket CLI
```
paket add Hostly --version 1.1.2
```
### Hostly.Android [NuGet link](https://www.nuget.org/packages/Hostly.Android/)
This is the Android platform specific package and is necessary for any Android apps

#### Package manager
```
Install-Package Hostly.Android -Version 1.1.2
```
#### .NET CLI
```
dotnet add package Hostly.Android -Version 1.1.2
```
#### PackageReference
```
<PackageReference Include="Hostly.Android" Version="1.1.2" />
```
#### Paket CLI
```
paket add Hostly.Android --version 1.1.2
```
### Hostly.iOS [NuGet link](https://www.nuget.org/packages/Hostly.iOS/)
This is the iOS platform specific package and is necessary for any iOS apps

#### Package manager
```
Install-Package Hostly.iOS -Version 1.1.2
```
#### .NET CLI
```
dotnet add package Hostly.iOS -Version 1.1.2
```
#### PackageReference
```
<PackageReference Include="Hostly.iOS" Version="1.1.2" />
```
#### Paket CLI
```
paket add Hostly.iOS --version 1.1.2
```
