###  Azure services we used: 
 * App Services- for running front-end code and back-end code server-less without managing virtual machines and other resources. ([About Serverless computing ](https://en.wikipedia.org/wiki/Serverless_computing))


![Overview](https://user-images.githubusercontent.com/33042263/41787380-e88d8db4-7650-11e8-9d61-ad8e6480b2a9.png)

 * Storage Account- for storing our big binary file that used in NLP analysis. 

![Overview](https://user-images.githubusercontent.com/33042263/41787442-23433710-7651-11e8-93a9-81756cca7e54.png)

***
### How to deploy back-end code to our web app: 

 * First you should get permissions from our subscription group admin.
 * Install Azure ToolKit for IntelliJ [from here.](https://plugins.jetbrains.com/plugin/8053-azure-toolkit-for-intellij)(or any IDE you use, here we will explain how to deploy project using IntelliJ).   
 * Open IntelliJ, right click on your project directory, choose Azure -> Run on Web App.
    * ![](https://user-images.githubusercontent.com/33042263/41787903-83ce9c4a-7652-11e8-945e-cacf161ba9ce.png)
 * Sign in to your account, choose subscribtion group: 

![](https://user-images.githubusercontent.com/33042263/41788442-41b4f9ce-7654-11e8-8bc5-a8ac2e932488.png)

 * Choose specific web app or create new one and hit run: 

![](  https://user-images.githubusercontent.com/33042263/41788371-1b2690b0-7654-11e8-8ab3-251757bf0f8e.png) 

 * Wait until project is deployed and everything is set:

![](https://user-images.githubusercontent.com/33042263/41788734-51a3cefe-7655-11e8-8551-64dfdaaf5fb2.png) 
***

### How to deploy front-end code to a web app:

 * Go to the project main directory, run cmd, and run "npm run build". 
  
![](https://user-images.githubusercontent.com/33042263/41791137-865af07a-765d-11e8-8e1e-77e20c4fee0d.png)

* A dist folder is created, this folder contains a deploy-able version of the project. 

![](https://user-images.githubusercontent.com/33042263/41791207-c1fbbdd0-765d-11e8-8e77-40c057a4649a.png) 

* We deployed the front-end project using Visual Studio, after downloading visual studio, all you need to do is to choose "deploy to web App" and choose the dist folder that was created earlier: 

![](https://user-images.githubusercontent.com/33042263/41791281-fd0f84ce-765d-11e8-8860-249ce569f1ae.png)

Sign in to your account, choose subscription group as before Wait until you get the message "Deployment completed" press the link, and you'll see that everything is set and running as expected.