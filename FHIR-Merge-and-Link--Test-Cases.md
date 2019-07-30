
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
      "display":"FHIR Patient Source Domain B"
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

**Test Steps**




