Description of the service integration with Integromat. Documentation of the different scenarios.  

[] Postgres
[] Google Drive
[] Google Gmail
[] PDF Monkey
[] Qr-Code
[] Dialogflow
[] Website (Angular.js)

## Login Process
The login process serves as the starting point as soon as a customer opens and initiates logins on the web interface. This scenario checks the login credentials of the user and ensures that there is only one running order process instance at a time. The Integromat scenario checks if there are any active orders available if yes the process identification (Business Key) is returned. Otherwise, a new order is created, a Camunda process is started and the new process identification (Business Key) is returned.

![](https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/Integromat_Login.png)



Beispiel: https://github.com/DigiBP/DigiBP_Grottino/wiki/8.2-Service-Integration-(Camunda)  