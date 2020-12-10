Description of the service integration with Integromat. Documentation of the different scenarios.  

[Login Scenario](https://github.com/DigiBP/Team-Lenzburg-Castle/wiki/6-Service-Integrations#login-process)


[x] Postgres
[] Google Drive
[] Google Gmail
[] PDF Monkey
[] Qr-Code
[] Dialogflow
[] Website (Angular.js)

## Login Scenario
The login process serves as the starting point as soon as a customer opens and initiates logins on the web interface. This scenario checks the login credentials of the user and ensures that there is only one running order process instance at a time. The Integromat scenario checks if there are any active orders available if yes the process identification (Business Key) is returned. Otherwise, a new order is created, a Camunda process is started and the new process identification (Business Key) is returned.

![](https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/Integromat_Login.png)

Following only essential components of the integration scenario are presented

The user is verified by checking the information in the Postgres database. If the user does not exist, the router proceeds with the not found webhook returning the failed login attempt.

<img src="https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/Integromat_Login_Postgres.png" width="300">


When the user is logged in and there is now current order instance available the scenario starts a new order process on Camunda. Via HTTP Post request the Rest-API of Camunda is called and the information for the new process are passed. 

<img src="https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/Integromat_Login_HTTP.png" width="300">


As soon as the process identification (Business Key) of the existing or from the newly created process is created or collected, the key is returned. With the business key the web application can interact with the Camunda workflow engine directly.

<img src="https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/Integromat_Login_Webhook.png" width="300">



Beispiel: https://github.com/DigiBP/DigiBP_Grottino/wiki/8.2-Service-Integration-(Camunda)  