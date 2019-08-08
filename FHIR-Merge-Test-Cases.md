## FHIR Merge Patient Resource Test Case
***

## Pre-Condition
Your FHIR system is configured to handle the following two patient identification domains: <br>
**1. Hospital A** <br>

Click to see <details>

```json
{  
   "use":"official",
   "type":{  
      "coding":[  
         {  
            "system":"http://www.hospital-a/localid",
            "code":"MRN",
            "display":"Hospital A MRN"
         }
      ],
      "text":"Hospital A"
   },
   "system":"http://www.hospital-a/localid",
   "value":"XXXXXXXXXX",
   "assigner":{  
      "display":"Hospital A"
   }
}
```

</details>

**2. EMPI Master Domain** <br>

Click to see <details>

The EMPI master domain is to assign a global unique patient identifier by the underlying EMPI for a golden patient resource:
```json
{  
   "use":"official",
   "type":{  
      "coding":[  
         {  
            "system":"http://www.master-domain.com/empi",
            "code":"EMPI",
            "display":"EMPI Master Domain"
         }
      ],
      "text":"EMPI Master Domain"
   },
   "system":"http://www.master-domain.com/empi",
   "value":"XXXXXXXXXX",
   "assigner":{  
      "display":"EMPI Master Domain"
   }
}
```

</details>

## Description

The goal is to check if your FHIR system can perform $merge operation to merge two existing patient resources when two patient resources are found to refer to the same patient from a specific patient identification source domain (or the same patient identification source system or the same patient identification assigner). 

In other words, A patient resource was incorrectly created under two different patient identifiers, one 'incorrect source patient identifier" is identified and needs to be merged into one "correct target patient identifier". The target patient demographics will be modified based on the source patient demographics and the configurable update policy of the underlying EMPI. A merge is done at the patient identification level. The merged patient identifier shall no longer be referenced and querying the merged patient identifier returns the survived patient resource with the survived patient identifier after the merge. The de-referenced patient resource is not required to be deleted physically. 

How to update the surviving patient resource with the subsumed patient resource is determined by the configurable update policy of the underlying EMPI such as the most recently modified policy. A patient resource could be identified with multiple identifiers. How to handle multiple identifiers during merge is also determined by the configurable update policy of the underlying EMPI such as the most recently modified policy.      

The FHIR system shall detect the following conditions and take no action for these conditions and response with the designed status: 
* The subsumed patient identifier is not recognized. 
* The surviving patient identifier is not recognized.
* The subsumed patient identifier and the surviving patient identifier are the same.
* The subsumed patient identifier has already been subsumed. 
* The surviving patient identifier has already been subsumed. 

Merging two patient resources could affect the processing of other systems, and the discussion of that impact on the integrated systems is not covered in the current scope.  
 
The patient WASHINGTON MARY registers in the Hospital A with the Id 1000000001. Later, WASHINGTON MARY marries and takes on the name LINCOLN and changes her address but retains the same DOB and other demographics, the patient LINCOLN MARY registers as a new patient in the Hospital A with the Id 1000000002. WASHINGTON MARY and LINCOLN MARY is in fact the same patient. 

An operator realizes that WASHINGTON MARY and LINCOLN MARY refer to the same patient, and performs $merge operation to merge these two patient resources.  In result, the patient identifier 100000001 is subsumed, the patient identifier 100000002 is survived, WASHINGTON MARY patient information is merged to LINCOLN MARY patient resource. The operator queries the patient identifier 1000000001 of  WASHINGTON MARY; the FHIR system shall return the updated patient resource of LINCOLN MARY with its patient identifier 1000000002.      

## Test Steps
**Step 1:** Create WASHINGTON MARY patient resource in Hospital A domain with Id 1000000001 <br>
**Step 2:** Query WASHINGTON MARY patient resource with Id 1000000001  to return the WASHINGTON MARY patient resource with Id 1000000001 <br>
**Step 3:** Create LINCOLN MARY patient resource with a different address in the Hospital A domain with Id 1000000002 <br>
**Step 4:** Query LINCOLN MARY patient resource with Id 1000000002  to return the LINCOLN MARY patient resource with Id 1000000002 <br>
**Step 5:** Merge the WASHINGTON MARY patient resource with Id 1000000001 into the LINCOLN MARY patient resource with Id 1000000002  <br>
**Step 6:** Query the merged patient resource with Id 1000000001 to return the merged patient resource with Id 1000000001 stating active=false and a link to 1000000002 (need to discuss options to return) <br>
**Step 7:** Query the surviving patient resource with Id 1000000002 to return the surviving patient resource with Id 1000000002 <br>
**Step 8:** Query a patient resource with not-existing Id 1000000003 to return 404 Not Found HTTP status code <br>

## Test Request and Response Messages
Click to see <details>
TBD <br>
</details>

## FHIR UnMerge Patient Resource Test Case
***

## Pre-Condition
Execute FHIR Merge Patient Resource Test Case

## Description
The goal is to check if your FHIR system can perform $unmerge operation to unmerge two patient identifiers that are involved in the most recent $merge operation and rolls back the merging transaction.

The FHIR system shall detect the following conditions and take no action for these conditions and response with the designed status: 
* The patient identifier is not recognized.
* The patient identifier is not the surviving identifier. 
* The patient identifier has already been unmerged.
 
After $merge operation, an operator unmerges the patient identifier 1000000002 to roll back the previous merging transaction. The update made on the patient resource LINCOLN MARY with its patient identifier 1000000002 has rolled back, the subsumed patient resource WASHINGTON MARY with its patient identifier 1000000001 turns back active. 

## Test Steps
**Step 1:** Umerge the patient identifier 1000000002 <br>
**Step 2:** Query the patient identifier 1000000001 to return WASHINGTON MARY patient resource <br>
**Step 3:** Query the patient identifier 1000000002 to return LINCOLN MARY patient resource <br>

## Test Request and Response Messages
TBD <br>
