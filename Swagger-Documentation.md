We generate a Swagger scheme based on our API endpoints in our Django application. The Swagger scheme is very usefull to use and understand how the backend API works, without having to look at the code itself. 

Some of the have permissions like **Is Staff or Read Only**. To use these kind of endpoints you have to first authorize yourself in through Authorize button on top of the page. Simply use the endpoint **/api/v1/token/obtain/** to get your access token. Then paste the access token to the jwt input on the Authorize modal.

You can then use or learn the API directly in your browser.