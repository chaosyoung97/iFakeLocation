# 虚拟定位工具

![](https://i.imgur.com/ELFifkA.png)

## 系统要求:
### Windows:
* .NET Framework 4.5 或更新版本（Windows 8 和 Windows 10 预装）  
https://dotnet.microsoft.com/download/dotnet-framework

* iTunes（Microsoft Store版本或Win32/Win64版本均可）  
https://www.apple.com/itunes/download/
  
* Visual C++ Redistributable for Visual Studio 2015  
https://www.microsoft.com/en-us/download/details.aspx?id=48145
  
### Mac OSX:
* .NET 6.0 Runtime（macOS 10.13 "High Sierra" 或更新版本）- **确保是x64版本，即使你使用M1/M2 Mac**
https://dotnet.microsoft.com/en-us/download/dotnet/6.0

### Ubuntu:
* .NET 6.0 Runtime（只需要dotnet-runtime-6.0包）  
https://docs.microsoft.com/en-gb/dotnet/core/install/linux-ubuntu
  
## 下载:
查看 [Releases](https://github.com/master131/iFakeLocation/releases) 页面。

## 运行:
### Windows:
运行名为 iFakeLocation.exe 的可执行文件。

### Mac OSX
打开DMG文件并将应用程序拖拽到桌面或应用程序文件夹。双击运行应用。

### Ubuntu
```
chmod +x ./iFakeLocation
./iFakeLocation

# 或者

dotnet ./iFakeLocation.dll
```

## 如何在iOS X.X上使用？

如果自动开发者镜像获取功能无法正常工作，你可以手动下载它们以在虚拟定位工具中使用。
在虚拟定位工具可执行文件旁边创建一个名为"DeveloperImages"的文件夹，在该文件夹内为你正在运行的iOS版本创建一个文件夹（例如"12.4"、"13.0"等）。从以下Github仓库下载匹配的开发者镜像，并将DeveloperDiskImage.dmg + DeveloperDiskImage.dmg.signature文件解压到你创建的文件夹中。

https://github.com/haikieu/xcode-developer-disk-image-all-platforms/tree/master/DiskImages/iPhoneOS.platform/DeviceSupport

## 使用方法:

* 将你的iOS设备连接到电脑。点击"刷新"按钮并从列表中选择你的iOS设备。

* 在输入框中输入所需位置（例如：北京市朝阳区）并点击"搜索"（如果结果不准确，请尝试更具体的描述）。

  你也可以通过双击地图上的任意位置来手动放置标记。

* 点击"设置虚拟定位"。如果这是第一次使用此工具，需要下载一些文件来在你的iOS设备上启用开发者模式。

* 使用苹果地图、谷歌地图等应用确认你的虚拟位置。要停止虚拟定位，点击"停止虚拟定位"。如果你的设备仍然卡在虚拟位置，请在设置 > 隐私中关闭并重新开启定位服务。

* 你的设备现在也会在设置中显示开发者菜单。你可以通过重启iOS设备来移除它。

## 帮助:
问：我的设备没有出现在列表中？  
答：确保设备已插入，你已信任你的PC，并且设备在iTunes中可见。

问：帮助，它说无法挂载镜像或其他一般性错误？  
答：确保你的iOS设备已信任PC/Mac，如果你尝试的所有方法都不起作用，通常重启设备可以解决问题。

问：无法加载共享库'imobiledevice'或其依赖项之一
答：设置环境变量`DYLD_LIBRARY_PATH`为包含`libimobiledevice`文件的文件夹，并使用指定的框架和运行时运行项目，例如：
```shell
export DYLD_LIBRARY_PATH=$HOME/iFakeLocation/iFakeLocation/bin/Debug/net6.0/runtimes/osx-x64/native
dotnet run --project ./iFakeLocation/iFakeLocation.csproj --framework net6.0 --runtime osx-x64
```

## 特别感谢:
* [idevicelocation by JonGabilondoAngulo](https://github.com/JonGabilondoAngulo/idevicelocation)
* [Xcode-iOS-Developer-Disk-Image by xushuduo](https://github.com/xushuduo/Xcode-iOS-Developer-Disk-Image/)
