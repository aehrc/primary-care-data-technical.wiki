Notes on requirements for forms population expressions commonly needed:


| item | usage | detail |
|------|-------|--------|
| Patient first name | interRAI |  %LaunchPatient.name.given[0] (core)|
| Patient middle name | interRAI| %LaunchPatient.name.given[1] (core)|
| Patient last name |interRAI | %LaunchPatient.name.family (core) |
| Patient title | interRAI | %LaunchPatient.name.prefix (core) | 
| Patient full name | MBS715 |  %LaunchPatient.name.prefix %LaunchPatient.name.given %LaunchPatient.name.family (core) |
| Patient administrative gender | interRAI, MBS715 | %LaunchPatient.gender (core) |
| Patient date of birth | interRAI, MBS715 | %LaunchPatient.birthDate (core) |
| Patient home phone | MBS715 | %LaunchPatient.telecom.where(use='mobile' and system='phone').first().value (core) | 
| Patient mobile phone | MBS715 | %LaunchPatient.telecom.where(use='home' and system='phone').first().value (core) |
| Emergency contact full name | MBS715 | |
| Emergency contact relationship | MBS715 | |
| Emergency contact phone | MBS715 | |
| Patient marital status | interRAI | |
| Patient IHI value | interRAI, MBS715 | %LaunchPatient.identifier.where(system='http://ns.electronichealth.net.au/id/hi/ihi/1.0').first().value (aubase) |
| Patient Medicare number (no individual reference number) value | MBS715 | %LaunchPatient.identifier.where(system='http://ns.electronichealth.net.au/id/medicare-number').first().value.substring(0,10) (aubase)|
| Patient Medicare individual reference number only value | MBS715 | %LaunchPatient.identifier.where(system='http://ns.electronichealth.net.au/id/medicare-number').first().value.substring(10, 1) (aubase)|
| Patient Medicare expiry date | MBS715 | %LaunchPatient.identifier.where(system='http://ns.electronichealth.net.au/id/medicare-number').first().period.end (aubase)|
| Pension/Healthcare card number | MBS715 | %LaunchPatient.identifier.where(system='http://ns.electronichealth.net.au/id/centrelink-customer-reference-number').first().value (aubase)|
| Patient registered for CTG | MBS715 | |
| Patient registered for NDIS | MBS715 | | 
| Provider Number | interRAI | |
| Country of birth / origin? | interRAI | |
| ATSI status | interRAI, MBS715 | |
| Primary Language | interRAI | |
| Patient residential address postcode | interRAI | |
| Patient residential address lines | MBS715 | |
| last Smoking status | interRAI, MBS715 | Observation?code=72166-2&_count=1&_sort=-date&patient={{%LaunchPatient.id}} |
| last Smoking quit date | MBS715 | |
| last Smoking started date | MBS715 | |
| last Smoking rate of use | MBS715 |
| last Height | interRAI, MBS715 | Observation?code=8302-2&_count=1&_sort=-date&patient={{%LaunchPatient.id}} (core)|
| last Weight | interRAI, MBS715 | Observation?code=29463-7&_count=1&_sort=-date&patient={{%LaunchPatient.id}} (core)|
| last Waist circumference  | MBS715 | Observation?code=8280-0&_count=1&_sort=-date&patient={{%LaunchPatient.id}} (core) |
| last Blood pressure value | MBS715 | /Observation?code= (core)|
| last Body Mass Index | MBS715 | /Observation?code= (core)|
| last Heart rate valye| MBS715 | Observation?code=8867-4&_count=1&_sort=-date&patient={{%LaunchPatient.id}} | 
| Absolute cardiovascular risk calculaion | MBS715 ||
| Current Medications | interRAI, MBS715 | |
| Current Diagnoses | interRAI, MBS715 | |
| Current Procedures | interRAI | |
| Allergies | interRAI, MBS715 |
| Most recent blood pressure | interRAI| |
| Last MBS claim for item N | MBS715 | | 
| Family member medical history | MBS715 | | 
| Current visual acuity result left | MBS715 | |
| Current visual acuity result right | MBS715 | |



