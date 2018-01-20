**Download the binaries to install Quickpaste [here](https://github.com/Beyhum/Quickpaste/releases/tag/v1.0.0).**


Quickpaste runs on [.NET Core 2](https://www.microsoft.com/net/download).
However, you can run Quickpaste as an executable without installing the .NET Core Runtime if you have Windows 7/8.1/10 or Ubuntu 14.04/16.04.

### Table of Contents
[Easy Install with Runtime (All Operating Systems)](#easy-install-with-runtime)  
[Easy Install as Executable (Only Windows 7/8.1/10, Ubuntu 14.04/16.04)](#easy-install-as-executable)  
[Setting up an account](#setting-up-an-account)  
[Changing Host Name](#changing-host-name)  
## Easy Install With Runtime

1. Download and install the [.NET Core 2 Runtime](https://www.microsoft.com/net/download) 
2. Download the [Quickpaste binaries](https://github.com/Beyhum/Quickpaste/releases/tag/v1.0.0) for your OS
3. Extract the binaries to the directory in which you want Quickpaste to run
4. Go into the extracted directory
5. Use the `dotnet` command to run the Quickpaste.dll file (`dotnet Quickpaste.dll`) to launch the server (Read/Write/Execute rights required)  
**If running Quickpaste on a server: `dotnet Quickpaste.dll Hosting:Hostname=http://mywebsite.com`** (not recommended, see [running behind reverse proxy](#running-quickpaste-behind-a-reverse-proxy) for more secure setup)
6. [Initialize your database with the username/password that you want to use](#setting-up-an-account)


Ubuntu one liner to install and run Quickpaste (Make sure to install .NET Core Runtime first):
```
wget "https://github.com/Beyhum/Quickpaste/releases/download/v1.0.0/quickpaste-linux-x64.tar.xz" && tar -xf quickpaste-linux-x64.tar.xz && chmod -R 700 linux-x64 && cd linux-x64 && dotnet Quickpaste.dll
```

## Easy Install As Executable

1. Download the [Quickpaste binaries](https://github.com/Beyhum/Quickpaste/releases/tag/v1.0.0) prefixed with **"contained"** for your OS
2. Extract the binaries to the directory in which you want Quickpaste to run
3. Go into the extracted directory
4. Run the Quickpaste executable (`./Quickpaste`) to launch the server (Read/Write/Execute rights required)  
PS: For Ubuntu 14.04, you might need to install libunwind8 first.  
**If running Quickpaste on a server: `dotnet Quickpaste.dll Hosting:Hostname=http://mywebsite.com`** (not recommended, see [running behind reverse proxy](#running-quickpaste-behind-a-reverse-proxy) for more secure setup)
5. [Initialize your database with the username/password that you want to use](#setting-up-an-account)  

On Ubuntu **14.04** you can execute the following one liner to install and run Quickpaste:
```
sudo apt-get install libunwind8 && wget "https://github.com/Beyhum/Quickpaste/releases/download/v1.0.0/contained-quickpaste-ubuntu.14.04-x64.tar.xz" && tar -xf contained-quickpaste-ubuntu.14.04-x64.tar.xz && chmod -R 700 contained-quickpaste-ubuntu.14.04-x64 && cd contained-quickpaste-ubuntu.14.04-x64 && ./Quickpaste
```
On Ubuntu **16.04**:
```
wget "https://github.com/Beyhum/Quickpaste/releases/download/v1.0.0/contained-quickpaste-ubuntu.16.04-x64.tar.xz" && tar -xf contained-quickpaste-ubuntu.16.04-x64.tar.xz && chmod -R 700 contained-quickpaste-ubuntu.16.04-x64 && cd contained-quickpaste-ubuntu.16.04-x64 && ./Quickpaste
```

## Setting up an account
Quickpaste lets you have 1 account per host to manage your pastes. If no account exists, you can initialize your database by using the default username/passcode specified in the 
[appsettings.json](https://github.com/Beyhum/quickpaste/blob/master/Quickpaste/appsettings.json) file's [User Section](https://github.com/Beyhum/quickpaste/wiki/Configuration#user) (default values are `quickpaste` and `quickpaste`).  


To create an account, go to your server's hostname (default `http://localhost:44340`), select `Login` then `Setup account`. Enter the default username/passcode and the credentials you want to use, then select `Create`. You can now login with the username/password you chose.  
The default username/passcode are **only used** for creating the **actual** username/password to login to your server as a user and manage pastes.


## Changing Host Name
By default Quickpaste runs on localhost:44340 and localhost:5000. You can change Quickpaste's Host Name through the command line with the `Hosting:Hostname` argument (e.g. `./Quickpaste Hosting:Hostname=http://localhost:3030`) or the [appsettings.json](https://github.com/Beyhum/quickpaste/blob/master/Quickpaste/appsettings.json) file (see [Configuration](https://github.com/Beyhum/quickpaste/wiki/Configuration) for more info). However it's advisable to run Quickpaste using SSL and a reverse proxy (nginx, apache, IIS, etc...) if you're exposing it to the internet. 


## Running Quickpaste behind a reverse proxy
A reverse proxy (e.g. nginx, apache, IIS) provides additional security and lets you easily [setup SSL](#securing-quickpaste-with-ssl-and-https). The reverse proxy forwards incoming requests to the Quickpaste server. Make sure that your reverse proxy forwards requests to the value [`Hosting:ReverseProxyHost`](https://github.com/Beyhum/quickpaste/wiki/Configuration#reverseproxyhost) in the [appsettings.json](https://github.com/Beyhum/quickpaste/blob/master/Quickpaste/appsettings.json) file. (default value is `http://localhost:5000`).  
### **You can find examples on how to run an ASP.NET Core web app (like Quickpaste) behind a reverse proxy [here](https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/linux-nginx?tabs=aspnetcore2x).**  
In this section, we'll see how to do this with Nginx on Ubuntu 16.04:
1. Complete the steps for the Easy Installation (running Quickpaste and initializing the database can be done later though)
2. Install Nginx: `sudo apt-get install nginx`
3. Start Nginx: `sudo service nginx start` (If you go to your website's URL, you should now see a "welcome to Nginx" page)
4. Change the Nginx configuration found in `/etc/nginx/sites-available/default` to the following **(Make sure to set the server_name directive to your domain name)**:
    ```
    server {
        # UNCOMMENT (Remove the hash symbol) THE LINE BELOW AND REPLACE mywebsite.com WITH YOUR DOMAIN NAME
        #server_name mywebsite.com;
        listen 80;
        location / {
            # client_max_body_size is the maximum request size in bytes that Nginx accepts 
            # You must set this value along with the MaxFileBytes setting in appsettings.json
            client_max_body_size 10M;
            # proxy_pass value "http://localhost:5000" is the default ReverseProxyHost setting in appsettings.json
            proxy_pass http://localhost:5000;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection keep-alive;
            proxy_set_header Host $http_host;
            proxy_cache_bypass $http_upgrade;
        }
    }
    ```
    We can do this using the nano text editor: `sudo nano /etc/nginx/sites-available/default`  
5. Reload Nginx: `sudo nginx -s reload`  
6. Change "Hosting:Hostname" value in the appsettings.json file (found in the Quickpaste binaries folder) to your website's URL (e.g. "http://mywebsite.com"). When in the Quickpaste folder, you can edit the file using nano: `nano appsettings.json`
7. Run Quickpaste: `./Quickpaste` or `./dotnet Quickpaste.dll`

## Securing Quickpaste with SSL and HTTPS
It is recommended that you run Quickpaste over HTTPS by installing an SSL certificate. You can get a free certificate through [LetsEncrypt](https://letsencrypt.org/).  
If you want to easily install an SSL certificate, you can use [certbot](https://certbot.eff.org/#ubuntuxenial-nginx) which automatically configures SSL for you. Simply choose the OS and web server you're using and follow the instructions.  
Once you've enabled HTTPS, consider changing the `Hostname` setting to start with `https` instead of `http`.