## Azure time triggered function for sending weekly emails:
We used Azure's functions to send weekly emails to our subscribed users, using time triggered functions allows us to send emails to our subscribers automatically once a week at a certain time of our choice.
### - Accessing the time triggered function:
1- Go to https://portal.azure.com/ and log in with your username and password after you have received access from our team.
2- On the main page of the portal, click on **All services** from the list on the right (shown in the red circle)
3- Click on **Function Apps** from the pop up list (shown in the purple circle)
<photo1 here>
4- Open the TimeTriggerJS1 function by clicking on **DailyPulseMe** -> **Functions** -> **TimerTriggerJS1** on the right side of the screen as shown in the red circle
(photo2 here)
Here you can edit the function's body. It's already configured to send an HTTPS request to our server on azure using a special key for the request saved in a variable named "PostData".

### - Integrating the function's timer:
To integrate how often the function is going to run, go to **Integrate** as shown in the red circle then change the schedual field shown in the purple circle. The format should be as specified [here](https://docs.microsoft.com/en-us/azure/azure-functions/functions-bindings-timer).
(photo3 here)

### - Enable or disable function:
To enable, disable or delete the function go to **Manage** shown in the red circle and then you can find those settings as shown in the purple circle.
(photo4 here)