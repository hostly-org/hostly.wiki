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