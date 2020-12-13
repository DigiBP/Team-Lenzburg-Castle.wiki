Description and documentation of the Chatbot build with Dialogflo.

[Intents](https://github.com/DigiBP/Team-Lenzburg-Castle/wiki/7-Dialogflow#intents)

-----------


## Intents

Overall there are four intents which have been build in dialogflow:

1. welcome
2. customerid (follow-up intent for welcome)
3. symptoms
4. detail (follow-up intent for symptoms)

The chatbot interaction starts with the "welcome" intent, which is triggered by phrases like "hello", "hi there", "howdy" or similiar greetings:

<img src="https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/dialogflow-welcome-intent.PNG" width="400">

the then initiated follow-up intent "customerid" (triggered by a 5-digit number) gathers the customerid from the customer which is using the chatbot. This is neccessary to, in a later step, match the product suggestion with the correct order and customer:

<img src="https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/dialogflow-customerid-intent.PNG" width="400">






