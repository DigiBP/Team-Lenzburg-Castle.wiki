# Introduction
 
In this assignment the team tackles the challenge to digitize part of the medication prescription process. The focus lies on the moment a prescription is created by a doctor until the moment patients receive their medication and the bill is sent to the patient’s health insurance provider. Users of this process are:  

* patients in post hospitalisation which are released from the hospital with a medication prescription  
* as well as patients who just visited their family doctor or a specialist and received a medication prescription. 

## Background
 
The handling of patient information in Switzerland shows great potential for innovation, since fully digitized and patient focused process flows for this kind of tasks are rare – even inside single institutions. However, digitalisation efforts are being undertaken in the recent decade. Good examples are the Lucerne Cantonal Hospital, which will go paperless from fall 2020 and process all information with the clinical information system “Lukis”, and the Canton of Geneva which has set up a centralized storage for medical information (www.MonDossierMedical.ch) which is used by many health care institutions in the canton.  

On a national level since 2010, every person with health insurance receives a health insurance card and is identified with a unique and consistent insurance number. This card facilitates the billing processes between the insurer and the service provider. The insurance card stores administrative data on the embedded chip, which can be accessed over the insurance company’s online processing system. Besides the administrative data, patients can allow healthcare professionals to store their personal or medical data on the card. With the patient's permission, this data can be accessed by trained healthcare professionals during a treatment. Not only a complete medication list can be stored on the card, but also data about blood groups and transfusions, allergies, vaccines, diseases and incidents, and information about a relative that can be contacted in an emergency (Federal Office of Public Health FOPH, 2019).  

Another service will be introduced on a national level - the Electronic Patient Dossier (short EPD). The EPD will be rolled out incrementally starting in the spring of 2020. Hospitals, rehab centres, mental institutions, birthing centres, and care homes must be affiliated to the EPD. For other health professionals and patients, an affiliation is voluntary. The EPD enables the storage of a patient's medical information and allows trained and authorized health professionals access via a secure internet connection (patientendossier.ch, 2018). In this assignment the team assumes that the EPD is fully implemented and used by most health care professionals and providers as the centralized storage for reliable patient information. For this assignment the EPD will be simulated by a database the team set up for this purpose, as described below in Digital Data.  

The health industry undertakes huge efforts to adapt to digital technologies so that better, safer and more affordable health care can be provided. The process developed in this assignment contributes to these ongoing efforts. 

# AS IS Process 

The process begins at a consultation between patient and doctor. The doctor will document the outcomes of the documentation in an information system or a paper record. If a medication is prescribed the doctor will fill out a handwritten paper-based prescription and hand it over to the patient. The patient will visit a pharmacy, show the medication prescription. When the prescription is valid, the patient receives the prescribed medication if it is in stock. If the medication is not in stock, the patient can order it to the pharmacy or go to another pharmacy. In the following days the patient will also receive a letter bill from the doctor(?). This bill has to be sent by the patient to the health insurance provider. If done so and the costs for the medication are covered by the insurance, the paid money will be credited to the patient(?). If the patient needs more medication, in many cases the process has to be repeated all over again. 

The following figure illustrates the as is process. 

-----

## Pain points and improvement solutions 

In the following crucial process steps, the identified pain points as well as possible improvement suggestions are listed. Digitalisation of these process steps can address many of the associated pain points. 

--- insert table ---


# TO BE Process 

## Overview of the main process 

The to be-Process digitizes this process as far as possible and automates certain steps. The new process will consider the pain points and improvement suggestions mentioned before and address all of them. The process begins at a consultation and diagnosis between patient and doctor. The consultation can take place physically at the doctor’s office or remote through a phone or video call. The doctor will document the outcomes of the consultation directly in the EPD (Electronic Patient Dossier). If a medication is prescribed the doctor will also add a digitally signed prescription into the EPD.  

The next step for the patient is to acquire the medication. For this task the patient opens the application / web interface. Upon authentication the application / web interface automatically checks the EPD for new entries concerning medication. If a new medication is recognized it will be displayed, together with information about the medication. The patient can then choose to get a “suggestion” from the app. Upon doing so, a list of options will be displayed. This list shows different packages of the medication which vary in quantity. Also, generic alternatives will be displayed. Moreover, the patient can see which pharmacies have the medications on stock. Now the patient can decide which option he or she wants to order. Upon doing so, a QR-Code which contains the order information will be generated. The patient can then visit a pharmacy which has the medication on stock and simply show the QR-Code with the order information to the pharmacist. When the patient receives the medication, the EPD will be updated with the medication information and the prescription (if there was one) will be marked as fulfilled. The change in the EPD will also be visible for the doctor.  

In addition to the described case, patients also have the possibility to order medication at home, even those which need a prescription, since a verified digital prescription is available. The generated QR-Code can also be used to get medication from automated self-service stations which operate outside of the pharmacy’s opening hours. In those cases, the EPD will be updated as well, as soon an order is fulfilled. 

## Ordering medication based on symptoms 

The developed application / web interface and the process flow also allow the patient to get a suggestion for medication based on symptoms. To initialize this, the patient can choose the corresponding option in the application / web interface. The patient can then describe the symptoms (or choose from a list?) and after doing so, medications are suggested. The patient can then proceed as described above to receive the medication. If a medication needs a prescription, the patient can contact the doctor and start a consultation (in presence or remote). The process then continues as described above.  

----- Graphic


# Digital data  

## Overview of the databases in PostgreSQL 

Customer 

Doctor 

Order 

Prescription (EPD?) 

Product 

 

# Service integration 

Description of the service integration with Integromat. Documentation of the different scenarios.  

Beispiel: https://github.com/DigiBP/DigiBP_Grottino/wiki/8.2-Service-Integration-(Camunda)  

 

# Web interface 

Description of the developed web interface / application 

 

# DMN Table 

Description of the DMN table which is used to recommend products for the identified symptoms 

 

# Conclusion 