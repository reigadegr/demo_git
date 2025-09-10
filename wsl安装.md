本教程于Ubuntu-22.04版本成功，理论上其他版本也可以

### 开启hyper-v

```bat
pushd "%~dp0"

dir /b %SystemRoot%\servicing\Packages\*Hyper-V*.mum >hyper-v.txt

for /f %%i in ('findstr /i . hyper-v.txt 2^>nul') do dism /online /norestart /add-package:"%SystemRoot%\servicing\Packages\%%i"

del hyper-v.txt

Dism /online /enable-feature /featurename:Microsoft-Hyper-V-All /LimitAccess /ALL
```

- 非win专业版系统。需要把这个写进一个bat，例如`Enable-hyper-v.bat`。执行，需要使用管理员权限执行。

- 之后，管理员权限一条一条执行：（powershell）

  ```powershell
  Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
  Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform
  Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
  ```

  

- 保险起见，cmd执行(管理员)：

```cmd
bcdedit /set hypervisorlaunchtype auto
```

然后去微软商店下载wsl Ubuntu-22.04

迁移

```txt
wsl --import Ubuntu-22.04 E:\wsl_file E:\wsl\wsl-ubuntu22.04.tar
```

```txt
1.查看WSL发行版本
在Windows PowerShell中输入命令:
wsl -l -v
2.导出分发版为tar文件到d盘
wsl --export Arch E:\wsl\wsl-ubuntu22.04.tar
3.注销当前分发版
wsl --unregister Arch
4.重新导入并安装WSL在d:\wsl-ubuntu20.04（可以修改成你自己想要的目录）
wsl --import Arch E:\wsl_file E:\wsl\wsl-arch.tar
5.设置默认登陆用户为安装时用户名
arch config --default-user reigadegr
```

## 设置默认发行版

```shell
wsl --setdefault Arch
```

## 修复wsl2联网

按照以上操作执行之后，进行 ping www.baidu.com。

- 如果可以正常通信，则不需要进行以下步骤。
- 如果可以正常通信，则不需要进行以下步骤。
- 如果可以正常通信，则不需要进行以下步骤。
- 如果可以正常通信，则不需要进行以下步骤。


```txt
https://github.com/sakai135/wsl-vpnkit
```

下载.gz包

同级目录打开powershell（不需要admin)

```powershell
wsl --import wsl-vpnkit $env:USERPROFILE\wsl-vpnkit wsl-vpnkit.tar.gz --version 2
wsl -d wsl-vpnkit
wsl.exe -d wsl-vpnkit service wsl-vpnkit start
```

wsl2地址：

```txt
ssh reigadegr@172.24.89.168
```

登录后再提权su，存在不明bug无法直接su登录
