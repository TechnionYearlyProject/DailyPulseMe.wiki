in the Backend as i said we are using Postman that build and send http requests to our server to make the requests that we want.
for Example ( A testing Process) : 
* first off all we want to make a SignUp to the Server so we can send requests to the private links that we cant get it without a Token.
![signUp](https://user-images.githubusercontent.com/33095175/41782377-bdd7a69e-7642-11e8-9316-86f528efb49f.PNG)
* after that we need to send a log in request to get a Token.
![logIn](https://user-images.githubusercontent.com/33095175/41782381-c02415e0-7642-11e8-9ed5-c408e3ddc06a.PNG)
* we take this token from responose
![token](https://user-images.githubusercontent.com/33095175/41782554-4306a68a-7643-11e8-8049-8d43066aea3c.PNG)
* now we can send a Requests like addEvent
first off all we need to put the token
![headers](https://user-images.githubusercontent.com/33095175/41782683-98252920-7643-11e8-8dd5-d454373e6158.PNG)
then we write a json like the object is it for example add Event is look like this
![addevent](https://user-images.githubusercontent.com/33095175/41782694-a2550884-7643-11e8-965b-0751594ecdad.PNG)