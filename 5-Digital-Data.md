## Overview of the databases in PostgreSQL

The following databases are set up to provide and store the necessary data for the execution of the service. The databases are created by using the  open source object-relational database system PostgreSQL and are attached to the cloud platform Heroku.

**Customer**:
This database contains personal information about the customer/patient as well as the patients login credentials to the Electronic Patient Dossier (EPD) - in our case the web interface which serves as a substitute. 

**Doctor**:
This database contains personal information about the treating doctor as well as the doctors login credentials to the Electronic Patient Dossier (EPD) - in our case the web interface which serves as a substitute. 

**Order**: 
The order database is used to store and retrieve information about a particular customer order. It contains information about who ordered what product and when, and also the status of the payment. 

**Prescription**: 
This database acts as a substitute database of the Electronic Patient Dossier (EPD) which would be used in a real implementation. It contains information about the patient, symptoms as well as prescribed medication and it can be accessed by doctor and patient over the developed web interface. 

**Product**:  
This database contains information about medication. It is used to check which products are in stock (theoretically also in which pharmacy) and to suggest medication based on symptoms.