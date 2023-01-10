We generate a Swagger scheme based on our API endpoints in our Django application. The Swagger scheme is very usefull to use and understand how the backend API works, without having to look at the code itself. 

Some of the have permissions like **Is Staff or Read Only**. To use these kind of endpoints you have to first authorize yourself in through Authorize button on top of the page.
![image](https://user-images.githubusercontent.com/9147456/211520529-33cb423e-fcd6-42cd-ad2a-9c0d64bd57d7.png)

Simply use the endpoint **/api/v1/token/obtain/** to get your access token. 
![image](https://user-images.githubusercontent.com/9147456/211520934-f6743e67-298e-41a4-a759-66addac098e6.png)

Then paste the access token to the jwt input on the Authorize modal.
![image](https://user-images.githubusercontent.com/9147456/211521080-2b155235-a84f-4d23-b82a-e7385a6c9583.png)


You can then use or learn the API directly in your browser.