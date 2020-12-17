## Overview of the main process 

The following figure illustrates the To Be Process.

![BPMN Model of the To Be Process](https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/ToBe_2020_12_15.png)

The to be-Process digitizes the chosen process as far as possible and automates certain steps. The new process will consider the digitization possibilities mentioned before and address all of them. The process begins at a consultation and diagnosis between patient (customer) and doctor. The consultation can take place physically at the doctor’s office or remote through a phone or video call. The doctor will document the outcomes of the consultation directly into the EPD (Electronic Patient Dossier). If a medication is prescribed the doctor will also add a digitally signed prescription into the EPD.  

The next step for the patient is to acquire the medication. For this task the patient opens the application / web interface. Upon authentication the application / web interface automatically checks the EPD for new entries concerning medication. If a new medication is recognized it will be displayed, together with information about the medication. The patient can then choose to get a “suggestion” from the app. Upon doing so, a list of options will be displayed. This list shows different packages of the medication which vary in quantity. Also, generic alternatives will be displayed. Moreover, the patient can see which pharmacies have the medications on stock. Now the patient can decide which option he or she wants to order. Upon doing so, a QR-Code which contains the order information will be generated. The patient can then visit a pharmacy which has the medication on stock and simply show the QR-Code with the order information to the pharmacist. When the patient receives the medication, the EPD will be updated with the medication information and the prescription (if there was one) will be marked as fulfilled. The change in the EPD will also be visible for the doctor.  

In addition to the described case, patients also have the possibility to order medication at home, even those which need a prescription, since a verified digital prescription is available. The generated QR-Code can also be used to get medication from automated self-service stations which operate outside of the pharmacy’s opening hours. In those cases, the EPD will be updated as well, as soon an order is fulfilled. 

### Ordering medication based on symptoms 

The also allows the patient to get a suggestion for medication based on symptoms. Instead of choosing an existing prescription the patient can interact with the application to the implemented chatbot and describe the existing symptoms. The application will then suggest medication based on these symptoms. After that, the patient can proceed as described above to receive the medication. If a medication needs a prescription, the patient can contact the doctor and start a consultation first. 

![DMN Table for medication suggestion based on symptoms. ](https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/dmn_getProductforSymptom.png)

### Diagnosis and creation of the medication prescription

The workflow for the creation of the prescription is modeled in a second model. While the focus in the presentation is on the patient side, the creation of a medication prescription by the doctor is functionally implemented as well. If necessary for the treatment the doctor creates a prescription and stores it directly in the Electronic Patient Dossier. From there, the patient can receive and use it as described in the model above. 

![Medication prescription creation workflow]( https://github.com/DigiBP/Team-Lenzburg-Castle/blob/master/src/main/resources/images/Diagnose_ToBe.png)