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
Finally, you'll need to connect to the **Old Dominion University CS VPN** in order to get access to our database. Instructions on how to download and use **Forticlient VPN** to connect to the ODU servers can be found [here](https://systems.cs.odu.edu/images/2/2c/FORTICLIENT_VPN.pdf). Once you're connected, make sure you select HardwareMonitor from the Startup Projects dropdown menu, then press play on the right of that menu. Assuming you did everything correctly, you should see an output similar to mine:
 
![2023-04-23 (6)](https://user-images.githubusercontent.com/98436674/233820560-34e45e83-41a5-45a8-a3a2-a8e01db49fc2.png)



 