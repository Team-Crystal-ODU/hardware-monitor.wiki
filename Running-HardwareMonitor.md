This page will go through the process of actually running HardwareMonitor now that all of the necessary tools are downloaded and ready to go. 

First you will open Visual Studio and click on the HardwareMonitor project that you cloned earlier. 

![visualintro](https://user-images.githubusercontent.com/92037227/235246141-9cee46b5-e490-4537-96ad-829ea947ea0a.PNG)

Once you have the project open all you have to do is click the Green run triangle at the top of the IDE. 

![run](https://user-images.githubusercontent.com/92037227/235246900-549c6cc1-a639-4902-b1b7-4a0c37886f78.PNG)

That's all that needs to be done, if everything was setup correctly you should now see output such as the following: 

![2023-04-23 (6)](https://user-images.githubusercontent.com/98436674/233820560-34e45e83-41a5-45a8-a3a2-a8e01db49fc2.png)

The output above is showing us three things, and it should populate every 5 seconds as that is the frequency that HardwareMonitor is sampling CPU and GPU wattages. 

The first sensor reading listed is showing the CPU wattage that was sampled. 

The second sensor reading listed is showing the GPU wattage that was sampled.

The third line of output is showing the return message from the API which means the sample of data collected was successfully accepted. 

This process and series of 3 line outputs will continue every 5 seconds until the program is terminated. 


**You are now successfully running HardwareMonitor**
