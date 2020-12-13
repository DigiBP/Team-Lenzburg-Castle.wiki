Description and documentation of the Chatbot build with Dialogflow.

[Intents](https://github.com/DigiBP/Team-Lenzburg-Castle/wiki/7-Dialogflow#intents)

[Fulfillment](https://github.com/DigiBP/Team-Lenzburg-Castle/wiki/7-Dialogflow#fulfillment)

-----------


## Intents

Overall there are four intents which have been build in dialogflow:

1. welcome
2. customerid (follow-up intent for welcome)
3. symptoms
4. detail (follow-up intent for symptoms)

The chatbot interaction **starts with the "welcome" intent**, which is triggered by phrases like "hello", "hi there", "howdy" or similiar greetings:


<img src="https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/dialogflow-welcome-intent.PNG" width="300">


Then the **initiated follow-up intent "customerid"** (triggered by a 5-digit number which is stored as a parameter "number") gathers the customerid from the customer which is using the chatbot. This is neccessary to, in a later step, match the product suggestion with the correct order and customer:


<img src="https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/dialogflow-customerid-intent.PNG" width="300">


After the customer has been identified, it is time to ask the customer for the symptoms he experiences - the **"symptoms" intent is triggered**. This intent reacts to phrases such as "i have pain", "i experience nausea" or similar ones. The named symptom is then stored in a parameter "symptom" and in the intent response the customer is asked for more details regarding the symptoms he experiences:


<img src="https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/dialogflow-symptoms-intent.PNG" width="300">

As soon as the customer specifies his symptoms with phrases like "in my head", "high blood pressure" or "strong nausea" **the last intent "detail" is triggered**. The details the customer names are stored in a parameter "detail". As soon as the customer entered his details, a custom fulfillment is triggered which starts an integromat scenario to get a decision for a product recommendation from a decision table on heroku. Therefore three parameters "symptom", "detail" and "customerid" are sent to the integromat scenario.

<img src="https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/dialogflow-detail-intent.PNG" width="300">


The result is a product recommendation and the Dialogflow is finished. The next step for the customer is to proceed into the selection and payment of products which is handled oustide of Dialogflow

-----------

## Fulfillment

After all necessary information has been gathered by the chatbot, the parameters are sent to the Integromat scenario [Chatbot to DMN and back](https://github.com/DigiBP/Team-Lenzburg-Castle/wiki/6-Service-Integrations#dialogflow-and-dmn-integration-scenario). The fulfillment is called "getProduct" and triggered as soon as the "detail" intent is finished:


<img src="https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/dialogflow-fulfillment.png" width="700">










