Description of the service integration with Integromat. Documentation of the different scenarios.  

[Login Scenario](https://github.com/DigiBP/Team-Lenzburg-Castle/wiki/6-Service-Integrations#login-process)

[Prescription Creation Scenario](https://github.com/DigiBP/Team-Lenzburg-Castle/wiki/6-Service-Integrations#prescription-creation-scenario)

[Dialogflow and DMN Integration Scenario](https://github.com/DigiBP/Team-Lenzburg-Castle/wiki/6-Service-Integrations#dialogflow-and-dmn-integration-scenario)

[Generate Barcode and Send to Customer Scenario](https://github.com/DigiBP/Team-Lenzburg-Castle/wiki/6-Service-Integrations#generate-barcode-and-send-to-customer-scenario)

----------------

[x] Postgres

[x] Google Drive

[x] Google Gmail

[x] PDF Monkey

[x] Qr-Code

[x] Dialogflow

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

## Prescription Creation Scenario
Within the prescription creation scenario, the information entered for the prescription is passed to PDF Monkey and a PDF document is created. Finally, the document is stored on the on Google Drive.

<img src="https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/Integromat_Prescription.png">

After the information of the prescription in scope is retrieved from the database. The information is passed to the PDF Monkey API. A customized template of the prescription is filled with the prescription data is populated and the URL to the created PDF is returned.

<img src="https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/Integromat_Prescription_PDFMonkey.png" width="300">

The PDF is downloaded via HTTP and passed to the Google Drive API. The prescription is stored in the respective folder.

<img src="https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/Integromat_Prescription_GoogleDrive.png" width="300">

## Dialogflow and DMN Integration Scenario

The following scenario gets the symptom and detail variables from dialogflow, passes them to the DMN for evaluation and afterwards updates the order table and sends back a response with the product name to display this product suggestion in the chat to the customer:

<img src="https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/Chatbot-to-DMN-and-back.PNG" width="1000">

Through a custom coded fulfillment in DIalogflow, this Integromat scenario is triggered and the two variables gathered by the chatbot are passed to the workflow. With the http task below, a call to the DMN "getProductforSymptom" (which is deployed on Heroku) is triggered and a decision for a product is made based on the symptoms and details defined by the customer in conversation with the chatbot:

<img src="https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/dmn-fulfillment.PNG" width="300">


## Generate Barcode and Send to Customer Scenario

In the Integromat scenario shown below, a barcode with all order information is generated, uploaded to google drive and then sent to the customer via E-Mail:

<img src="https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/barcode-scenario.PNG" width="1000">

In a first step, based on the passed order_id, the corresponding order data is selected from the order table and then saved in the form of a barcode as shown below in the barcode task:

<img src="https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/barcode-task.PNG" width="300">

After it has been uploaded to the cloud of the digital pharmacy as a png-file and saved with the corresponding order id, it is then sent out to the customer by utilizing a gmail task with custom styled content to keep the customers happy and enable a convenient pick-up of the order:

<img src="https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/gmail-task-barcode-scenario.png" width="600">


-------------


Beispiel: https://github.com/DigiBP/DigiBP_Grottino/wiki/8.2-Service-Integration-(Camunda)  