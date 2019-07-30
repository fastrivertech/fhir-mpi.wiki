
# FHIR Merge Patient Resource Test Case

## Prerequisite
Your FHIR system is configured to process these two domains: <br>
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
**2. EMPI Master Domain** <br>
Your FHIR system has the following EMPI master domain depending on the underlying EMPI provider:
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

The test is to check if your FHIR system can perform $merge operation to merge two existing patient resources when two patient resources are found to identify the same patient from a specific patient identification source domain (or the same patient identification source system or the same patient identification assigner). In other words, one 'incorrect source patient identifier" is identified and needs to be merged into one "correct target patient identifier". The target patient demographic information will be updated based on the source patient demographic information and the configurable update policy of the underlying EMPI. A merge is done at the patient identification level. The merged patient identifier shall no longer be referenced and querying the merged patient identifier returns the survived patient identifier after the merge.
 
Refer to IHE PIX Manager Merge test case.

The patient WASHINGTON MARY registers in the Hospital A with Id 1000000001. Later, WASHINGTON MARY marries and takes on the name LINCOLN and changes her address but same DOB and other demographics remain unchanged, the patient LINCOLN MARY registers as a new patient in the Hospital A with Id 1000000002. WASHINGTON MARY and LINCOLN MARY is actually the same patient. An operator realizes that WASHINGTON MARY and LINCOLN MARY refer to the same patient and performs $merge operation to merge these two patient resources.  In result, WASHINGTON MARY patient resource is merged to LINCOLN MARY patient resource, and LINCOLN MARY patient resource remains. The operator queries the patient identifier 1000000001 of  WASHINGTON MARY to return the updated patient resource of LINCOLN MARY with its patient identifier 1000000002.      

How to update LINCOLN MARY resource with merging WASHINGTON MARY resource is determined by the configurable update policy of the underlying EMPI such as the most recently modified policy. 

## Test Steps
**Step 1:** Create WASHINGTON MARY patient resource in Hospital A domain with Id 1000000001 <br>
**Step 2:** Create LINCOLN MARY patient resource in the Hospital A domain with Id 1000000002 <br>
**Step 3:** Merge the patient resource with Id 1000000001 into the patient resource with Id 1000000002  <br>
**Step 4:** Query the merged patient resource with Id 1000000001  to return the surviving patient resource with Id 1000000002 <br>

## Test Request and Response Messages
TBD <br>

# FHIR UnMerge Patient Resource Test Case
## Prerequisite
Execute FHIR Merge Patient Resource test Case

## Description
The test is to check if your FHIR system can perform $unmerge operation to unmerges two patient identifiers that are involved in the most recent $merge operation and rolls back the merging transaction.

In the result of the above merge, WASHINGTON MARY patient resource is merged to LINCOLN MARY patient resource, and LINCOLN MARY patient resource remains. The operator queries the patient identifier 1000000001 of  WASHINGTON MARY to return the updated patient resource of LINCOLN MARY with its patient identifier 1000000002. An operator unmerges the patient identifier 1000000002 to roll back the previous merge transaction. The update made on the patient resource LINCOLN MARY with its patient identifier 1000000002 has rolled back, the merged patient resource WASHINGTON MARY with its patient identifier 1000000001 turns back active. The operator queries the patient identifier 1000000001 to return WASHINGTON MARY patient resource.     

## Test Steps
**Step 1:** Umerge the patient identifier 1000000002 <br>
**Step 2:** Query the patient identifier 1000000001 to return WASHINGTON MARY patient resource <br>

## Test Request and Response Messages
TBD <br>
