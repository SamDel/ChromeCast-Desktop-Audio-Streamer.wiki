To get this project to work in Visual Studio 2022:

- Install: [Microsoft Visual Studio Installer Projects (Visual Studio 2022)](https://marketplace.visualstudio.com/items?itemName=VisualStudioClient.MicrosoftVisualStudio2022InstallerProjects)
- Install: [Multilingual App Toolkit v4.0 (VS 2022)](https://marketplace.visualstudio.com/items?itemName=dts-publisher.mat2022)
- Go to [GitHub](https://github.com/SamDel/ChromeCast-Desktop-Audio-Streamer) - Code - Clone - Open in Visual Studio
- Open the solution file
- Reinstall packages manually:

     Go to: Visual Studio - Tools - NuGet Package Manager - Package Manager Console

```
     Update-Package -reinstall
```