**Download the binaries to install Quickpaste [here](https://github.com/Beyhum/Quickpaste/releases/tag/v1.0.0).**


Quickpaste runs on [.NET Core 2](https://www.microsoft.com/net/download).
However, you can run Quickpaste as an executable without installing the .NET Core Runtime if you have Windows 7/8.1/10 or Ubuntu 14.04/16.04.

### Table of Contents
[Easy Install with Runtime (All Operating Systems)](#easy-install-with-runtime)  
[Easy Install as Executable (Only Windows 7/8.1/10, Ubuntu 14.04/16.04)](#easy-install-as-executable)  
[Setting up an account](#setting-up-an-account)  
[Changing Host Name](#changing-host-name)  
## Easy Install With Runtime

1. Download and install the [.NET Core 2 Runtime](https://www.microsoft.com/net/download) (Skip if running as executable)
2. Download the [Quickpaste binaries](https://github.com/Beyhum/Quickpaste/releases/tag/v1.0.0) for your OS
3. Extract the binaries to the directory in which you want Quickpaste to run
4. Go into the extracted directory
5. Use the `dotnet` command to run the Quickpaste.dll file (`dotnet Quickpaste.dll`) to launch the server (Read/Write/Execute rights required)  
6. [Initialize your database with the username/password that you want to use](#setting-up-an-account)


Ubuntu one liner to install and run Quickpaste (Make sure to install .NET Core Runtime first):
```
wget "https://github.com/Beyhum/Quickpaste/releases/download/v1.0.0/quickpaste-linux-x64.tar.xz" && tar -xf quickpaste-linux-x64 && chmod -R 700 linux-x64 && cd linux-x64 && dotnet Quickpaste.dll
```

## Easy Install As Executable

1. Download the [Quickpaste binaries](https://github.com/Beyhum/Quickpaste/releases/tag/v1.0.0) prefixed with **"contained"** for your OS
2. Extract the binaries to the directory in which you want Quickpaste to run
3. Go into the extracted directory
4. Run the Quickpaste executable (`./Quickpaste`) to launch the server (Read/Write/Execute rights required)  
PS: For Ubuntu 14.04, you might need to install libunwind8 first.
5. [Initialize your database with the username/password that you want to use](#setting-up-an-account)  

On Ubuntu **14.04** you can execute the following one liner to install and run Quickpaste:
```
sudo apt-get install libunwind8 && wget "https://github.com/Beyhum/Quickpaste/releases/download/v1.0.0/contained-quickpaste-ubuntu.14.04-x64.tar.xz" && tar -xf contained-quickpaste-ubuntu.14.04-x64 && chmod -R 700 contained-quickpaste-ubuntu.14.04-x64 && cd contained-quickpaste-ubuntu.14.04-x64 && ./Quickpaste
```
On Ubuntu **16.04**:
```
wget "https://github.com/Beyhum/Quickpaste/releases/download/v1.0.0/contained-quickpaste-ubuntu.16.04-x64.tar.xz" && tar -xf contained-quickpaste-ubuntu.16.04-x64 && chmod -R 700 contained-quickpaste-ubuntu.16.04-x64 && cd contained-quickpaste-ubuntu.16.04-x64 && ./Quickpaste
```

## Setting up an account
Quickpaste lets you have 1 account per host to manage your pastes. If no account exists, you can initialize your database by using the default username/password specified in the 
appsettings.json file's [User Section](https://github.com/Beyhum/Quickpaste/blob/87a2ce0e597431c1dfca8525eb47ac310ebb4dd1/Quickpaste/appsettings.json#L36) (default values are `quickpaste` and `quickpaste`).  


To create an account, go to your server's hostname (default `http://localhost:44340`), select `Login` then `Setup account`. Enter the default username/password and the credentials you want to use, then select `Create`. You can now login with the username/password you chose.  
The default username/password are **only used** for creating the **actual** username/password to login to your server as a user and manage pastes.


## Changing Host Name
By default Quickpaste runs on localhost:44340 and localhost:5000. You can change Quickpaste's Host Name through the command line with the `Hosting:Hostname` argument (e.g. `./Quickpaste Hosting:Hostname=http://localhost:3030`) or the appsettings.json file. However it's advisable to run Quickpaste using SSL and a reverse proxy (nginx, apache, IIS, etc...) if you're exposing it to the internet. 