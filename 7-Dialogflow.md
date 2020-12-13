Description and documentation of the Chatbot build with Dialogflow.

[Intents](https://github.com/DigiBP/Team-Lenzburg-Castle/wiki/7-Dialogflow#intents)

-----------


## Intents

Overall there are four intents which have been build in dialogflow:

1. welcome
2. customerid (follow-up intent for welcome)
3. symptoms
4. detail (follow-up intent for symptoms)

The chatbot interaction starts with the "welcome" intent, which is triggered by phrases like "hello", "hi there", "howdy" or similiar greetings:
<br></br>
<img src="https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/dialogflow-welcome-intent.PNG" width="400">

the then initiated follow-up intent "customerid" (triggered by a 5-digit number which is stored as a parameter "number") gathers the customerid from the customer which is using the chatbot. This is neccessary to, in a later step, match the product suggestion with the correct order and customer:

<img src="https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/dialogflow-customerid-intent.PNG" width="400">

After the customer has been identified, it is time to ask the customer for the symptoms he experiences - the "symptoms" intent is triggered. This intent reacts to phrases such as "i have pain", "i experience nausea" or similar ones. The named symptom is then stored in a parameter "symptom" and in the intent response the customer is asked for mor details regarding the symptoms he experiences:

<img src="https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/dialogflow-symptoms-intent.PNG" width="400">




