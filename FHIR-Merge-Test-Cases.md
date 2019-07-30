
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

The test is to check if your FHIR system can perform $merge operation to merge two existing patient resources from the same assigner (the same source system/the same domain). Refer to IHE PIX Manager Merge test case.

The patient WASHINGTON MARY registers in the Hospital A with Id 1000000001 Later, WASHINGTON MARY marries and takes on the name LINCOLN and changes her address but same DOB and other demographics, the patient LINCOLN MARY registers as a different patient in the Hospital A with Id 1000000002. WASHINGTON MARY and LINCOLN MARY is actually the same patient. An operator realizes that WASHINGTON MARY and LINCOLN MARY in the Patient Source A domain refer to the same patient and sends $merge request to them.  In result, WASHINGTON MARY resource is merged to LINCOLN MARY resource, LINCOLN MARY resource is remaining. The operator queries WASHINGTON MARY to return LINCOLN MARY.     

How to update LINCOLN MARY resource with merging WASHINGTON MARY resource is determined by the configurable update policy of the underlying EMPI provider. 

## Test Steps
**Step 1:** Create WASHINGTON MARY patient resource in the Hospital A <br>
**Step 2:** Create LINCOLN MARY patient resource in the Hospital A <br>
**Step 3:** Merge WASHINGTON MARY patient resource to LINCOLN MARY patient resource <br>
**Step 4:** Query WASHINGTON MARY patient resource to return LINCOLN MARY patient resource <br>

## Test Request and Response Messages
TBD <br>

# FHIR UnMerge Patient Resource Test Case
## Prerequisite
Execute FHIR Merge Patient Resource test Case

## Description
The test is to check if your FHIR system can perform $unmerge operation to unmerges two patient identifiers that are involved in the most recent merge operation and rolls back the merging transaction.

In the result of FHIR Merge Patient Resource test Case, WASHINGTON MARY resource is merged to LINCOLN MARY resource, LINCOLN MARY resource is remaining. The operator queries WASHINGTON MARY to return LINCOLN MARY.  An operator unmerges LINCOLN MARY, WASHINGTON MARY and LINCOLN MAR roll back to the original state. The operator queries WASHINGTON MARY to return WASHINGTON MARY.    

## Test Steps
**Step 1:** Umerge LINCOLN MARY patient resource <br>
**Step 2:** Query WASHINGTON MARY patient resource to return WASHINGTON MARY patient resource <br>

## Test Request and Response Messages
TBD <br>
