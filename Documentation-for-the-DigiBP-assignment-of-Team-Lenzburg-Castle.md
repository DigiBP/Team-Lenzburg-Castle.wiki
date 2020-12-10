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
