
## FHIR Link Patient Resource Test Case
***

## Pre-Condition
Your FHIR system is configured to handle the following three domains: <br>
**1. Hospital A**
```json
{  
   "use":"official",
   "type":{  
      "coding":[  
         {  
            "system":"http://www.hospital-a/localid",
            "code":"MRN",
            "display":"MRN Hospital A"
         }
      ],
      "text":"Hospital A"
   },
   "system":"urn:oid:2.16.840.1.113883.3.72.5.9.1",
   "value":"XXXXXXXXXX",
   "assigner":{  
      "display":"Hospital A"
   }
}
```
**2. Hospital B**
```json
{  
   "use":"official",
   "type":{  
      "coding":[  
         {  
            "system":"http://www.hospital-b/localid",
            "code":"MRN",
            "display":"MRN Hospital B"
         }
      ],
      "text":"Hospital B"
   },
   "system":"urn:oid:2.16.840.1.113883.3.72.5.9.2",
   "value":"XXXXXXXXXX",
   "assigner":{  
      "display":"Hospital B"
   }
}
```
**3. EMPI Master Domain** <br>
The EMPI master domain is to assign a global unique patient identifier by the underlying EMPI for a golden patient resource:
```json
{  
   "use":"official",
   "type":{  
      "coding":[  
         {  
            "system":"http://www.patient-master.com/empi",
            "code":"EMPI",
            "display":"EMPI Patient Master Domain"
         }
      ],
      "text":"EMPI Patient Master Domain"
   },
   "system":"urn:oid:1.3.6.1.4.1.21367.2010.1.1",
   "value":"XXXXXXXXXX",
   "assigner":{  
      "display":"EMPI Patient Master Domain"
   }
}
```

## Description

The goal is to check if your FHIR system can perform $link operation to link two existing patient resources when two patient resources are found to refer to the same patient from two different patient identification source domains (or the same patient identification source systems or the same patient identification assigners).

According to FHIR specification (https://www.hl7.org/fhir/patient.html), there are three scenarios of linking patients: duplicate patient records, distributed patient records, and patient record in a Patient index. The third scenario is a master record or golden record. When a Patient resource is linked/merged, the Patient.Link property is used to indicate that multiple resource instances are referring to the same underlying individual. 

Linking two patient identifiers does not need actual merging of two patient resources. After the link, the involved two patient resources shall remain distinct. For example, Hospital A and Hospital B would retain their own patient resource for the same patient, but two patient identifiers are linked together for the cross-reference. Linking two patient identifiers would generate a golden patient resource in the system based on the underlying EMPI.   

There are two types of scenarios of link: 1) manual link. 2) automatic link. The underlying EMPI automatically handles the automatic link based on the configured match policy when a match is found. The automatic link is done through “CRUD” operations. The EMPI does not always solve the cases of link automatically; the link operation is used to resolve these cases. The case we test is a manual link. Do we want to test an auto-link?

The FHIR system shall detect the following conditions and take no action for these conditions and response with the designed status:
* The source patient identifier is not recognized.
* The target patient identifier is not recognized.
* The source patient identifier and the target patient identifier has been linked.

The patient JOHN SMITH registers in the Hospital A with the Id 1000000002, and the patient JOHN SMITH registers in the Hospital B with Id 2000000002 and different address. The two patients are created as two different patients. An operator realizes that JOHN SMITH from Hospital A and JOHN SMITH from Hospital B refer to the same patient, and performs $link operation to link them. In result, the operator queries the patient identifier 1000000002 or the patient identifier 2000000002, the FHIR system shall return both patient resources with the patient identifier 1000000002 and the patient identifier 2000000002.

Internally, each of the patient 1000000002 and the patient 2000000002 associates with a distinct master patient resource(a golden record). Merging two patients will merge two associated master patient resources also based on the underlying EMPI policy. 

## Test Steps
**Step 1:** Create JOHN SMITH patient resource with the Id 1000000002 in Hospital A <br>
**Step 2:** Create JOHN SMITH patient resource with the Id 2000000002 and different address in Hospital B <br>
**Step 3:** Link the patient identifier 1000000002 in Hospital A to the patient identifier 2000000002 in Hospital B <br>
**Step 4:** Query the patient identifier 1000000002 or the patient identifier 2000000002 to return both patient resources <br>

## Test Request and Response Messages
[[FHIR Link Operation Request and Response|FHIR Link Operation Request and Response]]

## FHIR Unlink Patient Resource Test Case
***

## Pre-Condition
Execute FHIR Link Patient Resource Test Case

## Description
The goal is to check if your FHIR system can perform $unlink operation to unlink two patient identifiers that are involved in the most recent $link operation and rolls back the linking transaction.

An operator unlinks the patient identifier 1000000002 from the patient identifier 2000000002. Consequently, the operator queries the patient identifier 1000000002 and returns only the patient resource with the patient identifier 1000000002, and queries the patient identifier 2000000002 and returns only the patient resource with the patient identifier 2000000002.

The FHIR system shall detect the following conditions and take no action for these conditions and response with the designed status:
* The source patient identifier is not recognized.
* The target patient identifier is not recognized.
* The source patient identifier and the target patient identifier has been unlinked.

## Test Steps
**Step 1:** Unlink the patient identifier 1000000002 from the patient identifier 2000000002 <br>
**Step 2:** Query the patient identifier 1000000002 and returns only the patient resource with the patient identifier 1000000002 <br>
**Step 3:** Query the patient identifier 2000000002 and returns only the patient resource with the patient identifier 2000000002 <br>

## Test Request and Response Messages
TBD <br>
