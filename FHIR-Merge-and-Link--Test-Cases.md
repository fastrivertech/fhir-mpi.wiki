
**FHIR Merge Patient Resource Test Case**

**Prerequisite**
Your FHIR system is configured to process these two domains:
1. FHIR Patient Source Domain A
```json
{  
   "use":"official",
   "type":{  
      "coding":[  
         {  
            "system":"http://www.fhir.patient-source-a.com/localid",
            "code":"PatientSourceA",
            "display":"FHIR Patient Source Domain A"
         }
      ],
      "text":"Patient Source Domain A"
   },
   "system":"urn:oid:2.16.840.1.113883.3.72.5.9.1",
   "value":"XXXXXXXXXX",
   "assigner":{  
      "display":"FHIR Patient Source Domain A"
   }
}
```
2. FHIR Patient Source Domain B
```json
{  
   "use":"official",
   "type":{  
      "coding":[  
         {  
            "system":"http://www.fhir.patient-source-b.com/localid",
            "code":"PatientSourceB",
            "display":"FHIR Patient Source Domain B"
         }
      ],
      "text":"Patient Source Domain B"
   },
   "system":"urn:oid:1.3.6.1.4.1.21367.2010.1.1",
   "value":"XXXXXXXXXX",
   "assigner":{  
      "display": "FHIR Patient Source Domain B"
   }
}
```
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
   "system":"urn:oid:2.16.840.1.113883.4.3.10",
   "value":"XXXXXXXXXX",
   "assigner":{  
      "display":"EMPI Patient Master Domain"
   }
}
```

**Description**

The test is to check if your FHIR system can perform $merge operation to merge two existing patient resources from the same assigner (the same source system/the same domain). Refer to IHE PIX Manager Merge test case.

The patient WASHINGTON MARY registers in the Patient Source A with Id 1000000001 Later, WASHINGTON MARY marries and takes on the name LINCOLN and changes her address but same DOB and other demographics, the patient LINCOLN MARY registers as a different patient in the Patient Source A with Id 1000000002. WASHINGTON MARY and LINCOLN MARY is actually the same patient. An operator realizes that WASHINGTON MARY and LINCOLN MARY in the Patient Source A domain refer to the same patient and sends $merge request to them.  In result, WASHINGTON MARY resource is merged to LINCOLN MARY resource, LINCOLN MARY resource is remaining. The operator queries WASHINGTON MARY to return LINCOLN MARY.     

How to update LINCOLN MARY resource with merging WASHINGTON MARY resource is determined by the configurable update policy of the underlying EMPI provider. 

**Test Steps** <br>
**Step 1:** Create WASHINGTON MARY patient resource in the Patient Source A domain <br>
**Step 2:** Create LINCOLN MARY patient resource in the Patient Source A domain <br>
**Step 3:** Merge WASHINGTON MARY patient resource to LINCOLN MARY patient resource <br>
**Step 4:** Query WASHINGTON MARY patient resource to return LINCOLN MARY patient resource <br>

**Test Request and Respone Messages** <br>

