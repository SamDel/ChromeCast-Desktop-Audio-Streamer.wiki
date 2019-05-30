To get this project to work in Visual Studio (the packages don't install correctly after cloning for now):

- Install: [Microsoft Visual Studio Installer Projects (Visual Studio 2017, 2019)](https://marketplace.visualstudio.com/items?itemName=VisualStudioClient.MicrosoftVisualStudio2017InstallerProjects)
- Install: [Multilingual App Toolkit v4.0 (VS 2017)](https://marketplace.visualstudio.com/items?itemName=MultilingualAppToolkit.MultilingualAppToolkit-18308)
- go to GitHub - [https://github.com/SamDel/ChromeCast-Desktop-Audio-Streamer](https://github.com/SamDel/ChromeCast-Desktop-Audio-Streamer) - Clone in Visual Studio
- Open solution file
- Go to: Visual Studio - Tools - NuGet Package Manager - Package Manager Console

- Reinstall packages manually, one by one:
```
Update-Package -reinstall Unity
Update-Package -reinstall Zeroconf
Update-Package -reinstall Google.ProtocolBuffers
Update-Package -reinstall System.Reactive.Core
Update-Package -reinstall System.Reactive.Linq
Update-Package -reinstall System.Reactive.PlatformServices
Update-Package -reinstall System.Reactive.Windows.Threading
```