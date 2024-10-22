# Emergency Health data

Improve the quality of Emergency health data in OpenStreetMap. 

1. Define [user stories](https://github.com/healthsites/emergency-health-data/issues) that describe the need for emergency care data  
1. Identifying priority baseline health attributes. 
1. Run campaigns to improve the data [Get in contact to support/start a campaign](https://healthsites.io/contact)

# Saint Louis campaign

* Healthsites  - Emergency health data validation campaign
* Date: 01/01/22 - 30/03/22
* Location: Medical District of Saint Louis - Senegal
* Project: COVIDaction Vaccine Data Co-Lab

[Blog](https://healthsites.akuko.io/post/d14d7cd6-0614-426d-b0af-7b8ba8f11c58)

## Objectives

* Accurate emergency health facility data

**'Definition of the scope, service provision capacities, laboratory capacities, and optimal catchment populations for emergency hospital care should be a priority.'** 
- [Access to emergency hospital care provided by the public sector in sub-Saharan Africa in 2015: a geocoded inventory and spatial analysis](https://www.thelancet.com/journals/langlo/article/PIIS2214-109X(17)30488-6/fulltext)

[Maternal Mortality in Sierra Leone](https://vimeo.com/48075598) - A short video that presents the challenge being faced as well as the personas we are thinking about.

![sierra-leone-maternal-services-human-right](https://user-images.githubusercontent.com/38838/210539940-e43e69f7-3950-443d-ae88-b1385e924126.png)

[No Woman Should Die Giving Birth: Maternal Mortality in Sierra Leone](https://youtube.com/watch?v=oHjwc4a57Vo&si=EnSIkaIECMiOmarE)

[Developing a data validation method with OpenStreetMap Senegal and the Ministry of Health](https://youtu.be/L1L8mBiQOao?si=2ibHvgdSjnm1XC-i)

## Open development
Healthsites interprets Open development in a number of ways.

* We invite stakeholders in the health cluster to share baseline health facility under an open data license.
* We invite specialists to share user stories, participatory video that communicate emergency health needs in parts of the world where service is poor.
* We invite National statistics offices to work with us in measuring the improvement of health outcomes.

[Contact us to share user stories, data or run a campaign](https://healthsites.io/contact)

Presentations

* [Building baseline health facility data with healthsites.io and OpenStreetMap (Slide deck)](https://docs.google.com/presentation/d/1SzLQb8BQItQ3TdmSSopHtrp72rF94yqA44_OTfNyHbI/edit?usp=sharing)
* [Building baseline health facility data with healthsites.io and OpenStreetMap (Youtube) ](https://youtu.be/LKiS_sHjpdc)

Method
* [Human Centered Design to drive the development of baseline health facility data with Healthsites](https://www.missingmaps.org/blog/2020/05/29/a-year-of-blogs/)

## User stories

Example: As a < type of user >, I want < some goal including health facility attributes > so that < some reason >.

### Epidemiologist

1. As an epidemiologist I want to know where the **diagnostic services** are so that I can perform **clinical_pathology and sample analysis**.
1. As an epidemiologist I want to know which facilities have **isolation rooms** so that I can **reduce transmission of a disease**
1. As an epidemiologist I want to know which health facilities have **ventilators** so that I can **support patients suffering from disease**
1. As an epidemiologist I want to know which health facilities have **ICU beds** so that I can **support patients suffering from disease**
1. As an epidemiologist I want to know the **number of Doctors and nurses** at a health facility so that I can **assess the capacity to manage a disease outbreak event**
1. As an epidemiologist I want to know the **number of hospital beds** at a health facility so that I can **assess the capacity to manage a disease outbreak event**
1. As an epidemiologist I want to identify the presence of a COVID19-TEST-Facility in my facility so that people can find me and do the test. (this tag is not yet available in OSM)

Epidemiologist - Electricity-focused User Stories
Electricity Type and Availability
1. As an epidemiologist, I want to know the electricity type (grid, generator, solar, other, none) at a health facility so that I can plan my interventions during a disease outbreak event.

Electricity Reliability
1. As an epidemiologist, I want to know how reliable the electricity supply is at a health facility (e.g., frequency of outages) so that I can anticipate challenges for diagnostic equipment and patient care during a disease outbreak.

Backup Power Sources
1. As an epidemiologist, I want to know if a health facility has backup power sources (e.g., generators or solar panels) so that I can ensure uninterrupted care during critical times, especially in intensive care or for ventilator-dependent patients.

Power Requirements for Cold Storage
1. As an epidemiologist, I want to know if a health facility has electricity to support cold storage facilities so that I can ensure the safe storage of vaccines and other temperature-sensitive medical supplies during a disease outbreak.

Electricity for Medical Devices
1. As an epidemiologist, I want to know if the health facility has sufficient electricity to power essential medical devices (e.g., diagnostic machines, ventilators) so that I can assess the readiness of the facility to handle severe disease cases.

[backlog](https://github.com/healthsites/emergency-health-data/issues?q=is%3Aissue+is%3Aopen+label%3AEpidemiologist)

### Pregnant mom

1. As a pregnant mom I would like to know if a facility has a well staffed **operating theatre** should I need a C-section. 
1. As a mother with a newborn baby that has health issues I would like to know if a facility has **Paediatric surgery** so that I can give my baby the best care possible.
1. As a mother with a newborn baby that has health issues I would like to know if a facility has** NICU or neonatal unit or  Providers skilled in emergency obstetric and newborn care (EmONC)** so that I can give my baby the best care possible. 
1. As a pregnant mom preparing for birth I would like to visit a facility with an **ultrasound** so that I can give my baby the best care possible.
1. As a pregnant mom, I want to know how long it would take me to get to the nearest emergency obstetric care facility, so that me and my unborn child have access to emergency care when needed.

[backlog](https://github.com/healthsites/emergency-health-data/issues?q=is%3Aissue+is%3Aopen+label%3A%22women+and+girls%22)

### Road accident victim

1. As a citizen responding to a road accident I want to know where the nearest emergency facility is so that I can take the person I’m helping to the right facility
1. As a emergency care specialist I want to make use of an ultrasound to correctly diagnose a condition so that the patient can be referred correctly for the appropriate care

[backlog](https://github.com/healthsites/emergency-health-data/labels/Emergency%20care%20facility)


### Emergency health attributes

https://wiki.openstreetmap.org/wiki/Global_Healthsites_Mapping_Project#Complete

* ICU unit - healthcare:speciality=intensive
* Ventilators - healthcare:speciality=ventilators
* Hospital beds - beds:*
* Number of Doctors - staff_count:doctors:*
* Number of Nurses - staff_count:nurses:*
* Operating theatre - healthcare:speciality=surgery
* Emergency care facility - healthcare:speciality=emergency
* Paediatric surgery - healthcare:speciality=paediatric_surgery
* Neonatal unit - healthcare:speciality=Neonatal unit 
* Imaging equipment - healthcare:speciality=diagnostic_radiology 
* Diagnostics available - healthcare:speciality=diagnostic_radiology, MRI, Ultrasound, X-ray, MRI/CT-scans, Microscopy, Basic haematology analyses, Serology (ELISA), Molecular detection
* Electricity type - electricity=grid, generator, solar, other, none
* healthcare:equipment ultrasound
* Emergency = yes, no



**Key | Value	 | Description
------------ | ------------- | -------------
health_amenity:type | clinic, doctors, hospital, dentist, pharmacy  | For describing useful and important facilities for visitors and residents
healthcare:speciality= | anaesthetics, cardiac_surgery, diagnostic_radiology, emergency, emergency_medicine,  infectious_diseases, intensive, obstetrics:antenatal, obstetrics:caesarean_section, obstetrics:postnatal, paediatrics paediatric_surgery, surgery, tropical, tropical_medicine, vaccination   | Emergency Health data attributes
Beds | *<number of beds> | Indicates the number of beds in a hotel or hospital
staff_count:doctors | * | Indicates the number of Doctors at a hospital
staff_count:nurses | * | Indicates the number of Nurses at a hospital
Electricity type | grid, generator, solar, other, none | Used to indicate the source of the power generated
Emergency | yes, no | This key describes various emergency services

### Emergency health attributes (DRAFT)

* ICU beds 
* Ventilators
* Hospital beds 
* Number of Doctors 
* Number of Nurses
* Operating theatre 
* Emergency care facility
* > Triage facility
* Paediatric surgery
* Neonatal unit 
* Imaging equipment
* > Ultrasound
* > X-ray
* > MRI/CT-scans
* Electricity type
* Diagnostics available
* > Microscopy
> > * Parasitology determination 
> > * Basic blood slide reads (WBC/RBC counts)
> * Basic haematology analyses
> > * Haemoglobin measurements
> > * CRP Measurement
> * Serology (ELISA)
> * Molecular detection
> > * Basic PCR
> > * Quantitative PCR


# Useful links

* [A rapid and reproducible picture of open access health facility data in Africa to support the COVID-19 response [version 1; peer review: awaiting peer review]](https://wellcomeopenresearch.org/articles/5-157/v1)
* [Health Resources and Services Availability Monitoring System (HeRAMS)](https://www.who.int/initiatives/herams)

