# Medical card description

Here, you'll find a documentation for Apixmed medical card and possibility of integration with it.

### For whom
This guide is intended for individuals who are responsible for decision-making regarding third-party integrations of our system.
It also serves as an official document describing the provided functionality from a legal perspective.

### How It Works

Apixmed implements a medical record system based on the HL7 FHIR protocol (https://www.hl7.org/fhir/overview.html), and provides optional additional functionality on top of it which may be used or ignored depending on integration requirements.

The medical record uses a subset of the HL7 FHIR specification — limited to the resources required to generate treatment recommendations and to compute patient-specific cautions.

Apixmed medical records are interoperable with external EHR/EMR systems.
A medical card can be populated by importing data from existing clinical information systems (e.g. EPIC, Cerner).
This also works in the opposite direction: data collected within Apixmed can be exported back into those systems.

For medical card analysis, Apixmed requires the following clinical information:

- Patient profile
- Doctor encounters
- Medication intakes
- Vacciation card   
- Genetic card 
- Health issues

This information enables Apixmed to provide precise, patient-contextual recommendations, cautions and warnings.
> [IMPORTANT]
>
> Not all of these data categories are mandatory. However, the more information that is provided, the more precise the analysis and recommendations will be.
> 

## Patient profile

Patient Profile represents the personal data of the patient.  
This card stores identifying information, demographic attributes, contact details and communication preferences.  
The Patient Profile acts as the root entity — all other cards (encounters, medications, health issues, etc.) relate to this profile.

- **Patient Profile**
  - **Photo** – optional profile photo of the patient.
  - **Given Name** – (*required*) patient’s first name.
  - **Additional Name** – optional middle name / second given name.
  - **Family Name** – (*required*) patient’s last name / surname.
  - **Date of Birth** – (*required*) date when the patient was born.
  - **Population** – (*required*) population type / category (e.g. adult / child / infant / etc.).
  - **Sex** – (*required*) biological sex of the patient.
  - **Is Pregnant** – an indicator whether the patient is currently pregnant.
  - **Email** – (*required*) primary email address of the patient.
  - **Phone Number** – optional contact phone number.
  - **Preferred Language** – (*required*) preferred communication language of the patient.
  - **Languages** – list of languages that the patient speaks / understands.
  - **Home Address** – physical residential address.
  
## Doctor encounters
 
Doctor Encounter entries represent a patient’s visit or consultation with a healthcare professional.  
The card stores the diagnosis, encounter status, date, doctor and clinic details, as well as optional notes.  
Encounters may be linked to health issues, medications and documents to provide full clinical context.

- **Doctor Encounter**
  - **Diagnosis** – optional free-text description of the diagnosis / reason for visit.
  - **Status** – (*required*) current state of the encounter (selected from predefined statuses).
  - **Encounter Date** – date when the encounter happened.
  - **Comment** – optional free-text notes related to this encounter (may be filled by doctor or patient).

  **Doctor & Clinic information**
  - **Doctor Name** – full name of the doctor.
  - **Doctor Contacts** – contact information of the doctor (phone / email / other).
  - **Clinic Name** – name of the medical clinic.
  - **Clinic Contacts** – contact information of the clinic.
  - **Clinic Address** – physical address of the clinic.

  **Relations**
  - **Related Health Issues** – a problem/condition from the patient’s record that this encounter is linked to.
  - **Related Medication Intakes** – medications added as a result of this encounter.
  - **Related Documents** – files / documents attached to this encounter (PDF, image, scan, etc.).

## Medication intake

- **Medication Intake**
  - **Medication** – (*required*) the medication / drug name.
  - **Medication Type** – (*required*) classification / type of the medication.
  - **Status** – (*required*) current state of this medication intake (active / completed / stopped / etc.).
  - **Start Date** – date when taking this medication began.
  - **End Date** – date when taking this medication stopped (if applicable).

  **Additional Information**
  - **Dosage** – numeric or text value describing dose amount.
  - **Dosage Type** – measurement unit of dosage (e.g. mg, ml, units, etc.).
  - **Dosage Rate** – additional details describing the dosage frequency pattern.
  - **Dosage Rate Type** – type of dosing regimen (e.g. daily / weekly / PRN / etc.).
  - **Medication Administration Site** – where the drug is administered (e.g. oral, subcutaneous, intramuscular, etc.).
  - **Medication Route** – method of administration (oral, injection, infusion, etc.).
  - **Comment** – optional free-text notes related to this medication usage (may be filled by doctor or patient).

  **Relations**
  - **Related Health Issues** – a problem/condition from the patient’s record that this medication is linked to.
  - **Related Doctor Encounters** – other medical history entries associated with this intake.
  - **Related Documents** – files / documents attached to this encounter (PDF, image, scan, etc.).
  
  
## Vaccination card

Vaccination entries represent individual administered vaccine doses recorded for the patient.  
The card stores the vaccine name, dose index in the series, validity period and optional certificate information.  
Vaccinations may be linked to other elements of the medical card to provide full clinical context.

- **Vaccination**
  - **Vaccination Date** – (*required*) date when the vaccination was performed.
  - **Expiration Date** – date until which the vaccine dose is considered valid.
  - **Vaccine** – (*required*) the name of the vaccine.
  - **Dose Number in Series** – the dose index in the full vaccination course (e.g. 1 of 3).

  **Disease / Target**
  - **Protected Disease** – the disease(s) against which this vaccine protects.

  **Additional Information**
  - **Comment** – free-text comment related to the vaccination.
  - **Vaccination Location** – the place where the vaccination was performed (clinic / vaccination point / etc.).
  - **Certificate Issuer** – the organization / person who issued the vaccination certificate.
  - **Certificate UID** – unique identifier of the vaccination certificate.

## Genetic card

Genetic Test entries represent results obtained from genetic testing of a specific gene or genomic marker.  
The card stores the test date, the target gene, the result interpretation, and certificate metadata when available.  
Genetic data can be entered manually for a single gene — or imported as a file containing multiple variants.

- **Genetic Test**
  - **Gene** – (*required*) the gene / genomic marker that was tested.
  - **Genetic Test Date** – (*required*) the date when the genetic test was performed.

  **Genetic Test Result**
  - **Test Result Value** – results of the genetic test (e.g. mutation found / genotype / variant name / allele interpretation).

  **Additional Information**
  - **Comment** – free-text notes regarding this genetic test entry.
  - **Certificate Issuer** – organization or laboratory who issued the certificate / report.
  - **Certificate UID** – unique identifier of the issued certificate.

  **Alternative input**
  - Instead of adding results manually, you may upload a genetic data file containing all variants.  
    (For example: VCF, pharmacogenomics datasets, etc.)
	
## Documents

Document entries represent medical files or textual reports attached to the patient record.  
The card stores the document name, type and description, and may include one or more attached files.  
Documents can be linked to health issues, doctor encounters and medications to provide full clinical context.

- **Document**
  - **Document Name** – (*required*) title / name of the document.
  - **Document Type** – (*required*) classification of the document (e.g. lab result, medical note, referral, discharge summary, etc.).
  - **Document Description** – (*required*) free-text description / summary of the document content.

  **Attached Files**
  - Files may be attached to this document (PDF, image, scan, archive, etc.).
  - If no files are attached, the document entry still exists as metadata only.

  **Relations**
  - **Related Health Issues** – a problem/condition from the patient’s record that this document is linked to.
  - **Related Doctor Encounters** – other medical history entries associated with this docuemnt.
  - **Related Medication Intakes** – medications which this document is related to (e.g. prescription file).

## Health issues

A Health Issue entry represents a specific medical problem, symptom group, or diagnosis-level condition.  
The card stores the issue name, severity, status, time period, patient complaints, and additional notes.  
Health Issues may be linked to doctor encounters, medications, and uploaded documents to provide full clinical context.

- **Health Issue**
  - **Health Complaint** – free-text description of symptoms / patient complaints.
  - **Health Issue Name** – name / title of this medical problem.
  - **Severity** – (*required*) severity level of this issue (numeric scale).
  - **Status** – (*required*) current state of this problem (active / resolved / chronic / etc.).
  - **Start Date** – date when this health issue started.
  - **End Date** – date when this health issue ended (if applicable).
  - **Comment** – additional notes related to this issue.

  **Relations**
  - **Related Doctor Encounters** – clinical visits related to this health issue.
  - **Related Documents** – files / documents attached to this health issue (PDF, image, scan, etc.).
  - **Related Medication Intakes** – medications that are linked to this specific health issue.
  
> **IMPORTANT**
>
> Health Issues can be optional.  
> They exist to aggregate all medical data in FHIR under a single *issue entity* — the reason why the patient sought medical care.  
> FHIR by default does not define a unified “root issue” for the treatment process — Apixmed does.

