This page will walk you through how to download, install, and use the hardware monitor application. The easiest way to start using this application is through **Visual Studio 2022**, as it has helpful error messages and a simple user interface to get started. You can download Visual Studio 2022 [here](https://visualstudio.microsoft.com/vs/). Make sure you download the community version (unless you're willing to pay). You'll also need to make sure to download the **.NET SDK 6.0** or higher (6.0 is recommended), which you can get [here](https://dotnet.microsoft.com/en-us/download). Depending on your version of Windows and your CPU, you'll need to choose either the x86, x64, or ARM64 version. Once these are both downloaded, you can use Visual Studio's **"Clone a Repository"** option to clone this repo:

![image](https://user-images.githubusercontent.com/98436674/233819489-0cdf4f6a-0712-4b2e-a452-170538935aad.png)

Then copy and paste the HTTPS link from this repo's **"clone"** option. 

![2023-04-23 (2)](https://user-images.githubusercontent.com/98436674/233819658-180eea81-9022-4c7b-b1e7-69345f53cbf1.png)

# NuGet Packages
After the repo is cloned, open the project's solution file (.sln) from the **hardware-monitor** folder. After that, you'll need to download some NuGet packages needed to run some of the code. You should see these in the **"Dependencies"** dropdown in the solution explorer, probably with an exclamation mark next to them showing they are not downloaded. 

![2023-04-23 (3)](https://user-images.githubusercontent.com/98436674/233819850-0a64d666-4660-4b22-9143-6cd708269ef2.png)

Let's start by downloading the **LibreHardwareMonitorLib**. To do this, first open the Tools dropdown from the top of the window. Then, navigate to **NuGet Package Manager>Package Manager Console**. This will open a new console at the bottom of the window. Copy and paste this command into the console: **NuGet\Install-Package LibreHardwareMonitorLib -Version 0.9.2**, then hit Enter.

It should look like this:
 
![2023-04-23 (4)](https://user-images.githubusercontent.com/98436674/233820044-7c501c38-37fa-4552-aa44-1754d39c7a81.png)

Congratulations! You've downloaded the first NuGet package to get this application started! Next, we need to download the service hosting extension from Microsoft. This should be a bit simpler since you already downloaded one package. Once again, navigate to **Tools>NuGet Package Manager**, but now open up **Manage NuGet Packages for Solution**. This should open up a window where you can search and browse for packages to install. First search for **Microsoft.Extensions.Hosting.WindowsService**. Click on it, navigate to the sidebar and check all the boxes, make sure you're getting the latest version, then hit **install**. 

![2023-04-23 (5)](https://user-images.githubusercontent.com/98436674/233820239-cb5dc7ee-039e-4c7e-8813-fbee2f5862a0.png)

Repeat this process one more time for the third package needed to run the application, **NewtonSoft.Json (13.0.3)**. At this point, you should have all the packages necessary for running the app downloaded. 

# ODU VPN
Finally, you'll need to connect to the **Old Dominion University CS VPN** in order to get access to our database. Detailed instructions on how to download and use **Forticlient VPN** to connect to the ODU servers can be found [here](https://systems.cs.odu.edu/images/2/2c/FORTICLIENT_VPN.pdf), but an example installation and connection to ODU servers on a Windows machine will be included here. 

First go to this [link](https://www.fortinet.com/support/product-downloads) to download the FortiClient VPN. Scroll down until you see the following part of the page which is where you get the proper version of the client for your machine. In this case we would download the Windows version

![fortinet download page](https://user-images.githubusercontent.com/92037227/235222830-70c46f08-9bf8-4dd8-8f26-e38ea95d72fa.PNG)

Now run the installation wizard and choose what folder you want to install the VPN into, and accept the license agreement. 

![vpn1](https://user-images.githubusercontent.com/92037227/235224126-121a4af9-be4f-4c08-bdeb-0a7cd4c6efd9.PNG)

Once you've done that the installation should begin, after installation is done, hit the finish button and congratulations you have successfully downloaded and installed the FortiClient VPN. 

![vpnfinish](https://user-images.githubusercontent.com/92037227/235224505-443ed055-2baf-46b1-98a1-67475a6430e0.PNG)

Now that you have FortiClient VPN installed, we have to configure the connection to the ODU servers. To do this run your newly installed Fortinet application and click on **Configure VPN** as shown: 

![configure](https://user-images.githubusercontent.com/92037227/235225913-2d802262-1db2-4446-b6b2-e391917a8dc3.PNG)

In the screen that follows, enter the following configuration as described and as shown in the image: 

a. VPN: Select **IPsec VPN**.

b. Connection Name: Name of your choosing (e.g. CS VPN)

c. Description: Any

d. Remote Gateway: **128.82.11.11**

e. Authentication Method: Pre-shared key (**DnS6fS7Zm^&***)

![vpnconfigsettings](https://user-images.githubusercontent.com/92037227/235226999-398dd80b-1a52-406d-bf1c-3ff529dc117f.PNG)

Below the configuration settings you just input, click on the **+** next to the **Advanced Settings** option, then click on the **+** next to the **VPN settings** option and set the **IKE **to **mode 1**, the **Mode** to **Main**, and **Options** to **Mode Config** as pictured below: 

![advancedsettings](https://user-images.githubusercontent.com/92037227/235227734-9c697825-17aa-40c5-96c1-c5809b244f88.PNG)

Now below that, click on the + next to Phase 1 and set the settings exactly as pictured below. Phase 2 will be left alone. 

![phase1](https://user-images.githubusercontent.com/92037227/235228145-b277f5e3-7e52-4040-acb8-0b69802a68ca.PNG)

Once your settings have all been configured and matches the settings above, click on save at the bottom of the client. This will allow you to select the ODU servers as your desired connection. 

![save](https://user-images.githubusercontent.com/92037227/235228897-619fc3a7-7902-43ff-94d9-6d2f6101d2fd.PNG)

This should bring you back to the home screen where you can select your newly configured VPN from the dropdown menu. Then you need to put your ODU CS credentials in the username and password boxes, and hit connect.

![vpnhome](https://user-images.githubusercontent.com/92037227/235229772-d642669a-c387-45aa-81e4-fb7c87995d8d.PNG)

After hitting connect, you should get a duo mobile login notification that you need to confirm, and once you do that congratulations you have successfully connected to the ODU VPN and are now ready to run HardwareMonitor. 







 