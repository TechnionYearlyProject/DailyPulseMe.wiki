## Azure time triggered function for sending weekly emails:
We used Azure's functions to send weekly emails to our subscribed users, using time triggered functions allows us to send emails to our subscribers automatically once a week at a certain time of our choice.
### Accessing the time triggered function:
1- Go to https://portal.azure.com/ and log in with your username and password after you have received access from our team.

2- On the main page of the portal, click on **All services** from the list on the right (shown in the red circle)

3- Click on **Function Apps** from the pop up list (shown in the purple circle)

![photo1](https://user-images.githubusercontent.com/33088990/41772543-a725bfa6-7621-11e8-9ef8-4ad21daa8d3b.png)

4- Open the TimeTriggerJS1 function by clicking on **DailyPulseMe** -> **Functions** -> **TimerTriggerJS1** on the left side of the screen (shown in the red circle).

![photo2](https://user-images.githubusercontent.com/33088990/41772583-d83bda58-7621-11e8-8b57-06e2dcd2e45c.png)

Here you can edit the function's body. It's already configured to send an HTTPS request to our server on Azure.

### Integrating the function's timer:
To integrate how often the function is going to run, go to **Integrate** shown in the red circle then change the **schedule** field (shown in the purple circle). The format should be as specified [here](https://docs.microsoft.com/en-us/azure/azure-functions/functions-bindings-timer).

![photo3](https://user-images.githubusercontent.com/33088990/41772580-d7cc882e-7621-11e8-8b88-0990b95af34e.png)

### Enable or disable function:
To enable, disable or delete the function go to **Manage** (shown in the red circle) and there you can find those settings (shown in the purple circle).

![photo4](https://user-images.githubusercontent.com/33088990/41772581-d7f2d678-7621-11e8-9465-3574668101c1.png)

### Creating a new trigger function:
To add a new trigger function, click on the **+** button next to the **Functions** button (shown in the red circle).
Then chose the type of function trigger you would like to use and continue the process depending on which trigger you chose.

![photo5](https://user-images.githubusercontent.com/33088990/41772918-10bbbafa-7623-11e8-89d6-8ba43ef6437a.png)