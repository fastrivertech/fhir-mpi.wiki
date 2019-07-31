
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
            "code":"HospitalA",
            "display":"Hospital A"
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
            "code":"HospitalB",
            "display":"Hospital B"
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
**3. EMPI Master Domain**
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

The goal is to check if your FHIR system can perform $link operation to merge two existing patient resources from two different assigners (two different source systems/two different domains). 

The patient WASHINGTON MARY registers in the Hospital A with Id 1000000001, and the patient WASHINGTON MARY registers in the Hospital B with Id 2000000001 and different address. An operator realizes that WASHINGTON MARY from Hospital A and WASHINGTON MARY from Hospital B refer to the same patient. Two patient resources are using different addresses.

## Test Steps
**Step 1:** Create WASHINGTON MARY patient resource in the Hospital A <br>
**Step 2:** Create WASHINGTON MARY patient resource in the Hospital B <br>
**Step 3:** Link WASHINGTON MARY from Hospital A to  WASHINGTON MARY from Hospital B <br>
**Step 4:** Query WASHINGTON MARY from Hospital A to return both patient resources <br>

## Test Request and Response Messages
TBD <br>

# FHIR Unlink Patient Resource Test Case
## Prerequisite
Execute FHIR Link Patient Resource test Case

## Description
The test is to check if your FHIR system can perform $unlink operation to unlink two patient identifiers that are involved in the most recent $link operation and rolls back the linking transaction.

In the result of FHIR Link Patient Resource test Case, WASHINGTON MARY resource from Hospital A is linked with WASHINGTON MARY resource from Hospital B. The operator queries  WASHINGTON MARY resource from Hospital A to both patient resources. 

## Test Steps
**Step 1:** Unlink LINCOLN MARY patient resource <br>
**Step 2:** Query WASHINGTON MARY patient resource to return WASHINGTON MARY patient resource <br>

## Test Request and Response Messages
TBD <br>
