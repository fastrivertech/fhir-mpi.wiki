## Patient Merge Operation

The merge operation merges two patients from the same organization by using the patient identifiers.  The merge operation is performed by an HTTP PUT command as shown: <br>

PUT  [base]/Patient/$merge?[parameters] {&_format=[mime-type]} <br>
[headers] <br>

[parameters] <br>
identifier=[system]|[code]& identifier=[system]|[code] <br>
where the value of [code] matches Identifier.value, and the value of [system] matches the system property of the Identifier or Coding <br>

The first identifier is the target/surviving patient identifier; the second identifier is the source/merged patient identifier; the operation merges the second identifier to the first identifier.  In result, the first identifier is survived, and the second identifier is subsumed.  The request body is not required. <br>

For example, <br>
[base]/Patient/$merge?patient.identifier=http://www.hospital-a/localid|2000000001&patient.identifier=http://www.hospital-a/localid|1000000001 <br>

[headers] <br>
Accept: application/fhir+json;charset=UTF-8 <br>	
Content-Type: application/fhir+json;charset=UTF-8 <br>

If the parameters are not valid, the server shall respond with a 400  Bad Request HTTP status code; and shall provide an OperationOutcome identifying the issues. If the identifier is not found, the server shall respond with a 404  Not Found HTTP status code; and shall provide an OperationOutcome identifying the issues. If the operation is successful, the server shall return a 202  Accepted HTTP status code if the identifier has been merged; the server shall return a 200 OK HTTP status code if the merge is executed successfully with a Last-Modified header, an ETag header which contains the new versionId of the surviving resource, and a Location header of the surviving resource. Optionally, the server responds with a body of a surviving patient resource containing a link to refer to the subsumed patient resource. <br>

After the merge, <br>
GET [base]/Patient/[surviving Id] <br>
The server returns 200 OK HTTP status code with a patient resource with a link to refer to the subsumed patient resource. The server returns 404 Not Found HTTP status code if the id is not found. <br>

GET [base]/Patient/[merged Id] <br>
The server returns 200 Found HTTP status code with a patient resource stating active=false + link to [surviving Id] (refer to 3 options of DevDays). The server returns 404 Not Found HTTP status code if the id is not found. <br>

For an example of a response, <br>
```json
HTTP 200 OK <br>
Date: Sat, 09 Feb 2013 16:09:50 GMT <br>
Last-Modified: Sat, 02 Feb 2013 12:02:47 GMT <br> 
ETag:  “W/2” <br>
Location:  [base]/Patient/[id]/_history/[vid] <br>
Content-Type:  application/fhir-json;charset=UTF=8 <br>
```

Patient 1<br>
```json
{  
   "resourceType":"Patient",
   "id":"01",
   "identifier":[  
      {  
         "use":"official",
         "type":{  
            "coding":[  
               {  
                  "system":"http://www.hospital-a/localid",
                  "code":"MRN"
               }
            ]
         },
         "system":"http://www.hospital-a/localid",
         "value":"1000000001",
         "assigner":{  
            "display":"Hospital A"
         }
      }   
   ],
   "active":true,
   "name":[  
      {  
         "use":"official",
         "family": "WASHINTON",
         "given": "MARY"
      }	  
   ],
   "gender":"female",
   "birthDate":"1954-07-04",
   "address":[  
      {  
         "use":"home",
         "line":[  
            "456 Main St"
         ],
         "city":"West Newbury",
         "state":"Massachusetts",
         "postalCode":"01985"
      }
   ]
}
```
Patient 2<br>
```json
{  
   "resourceType":"Patient",
   "id":"02",
   "identifier":[  
      {  
         "use":"official",
         "type":{  
            "coding":[  
               {  
                  "system":"http://www.hospital-a/localid",
                  "code":"MRN"
               }
            ]
         },
         "system":"http://www.hospital-a/localid",
         "value":"1000000002",
         "assigner":{  
            "display":"Hospital A"
         }
      }   
   ],
   "active":true,
   "name":[  
      {  
         "use":"official",
         "family": "LINCOLIN",
         "given": "MARY"
      }	  
   ],
   "gender":"female",
   "birthDate":"1954-07-04",
   "address":[  
      {  
         "use":"home",
         "line":[  
            "986 Schulist Pathway"
         ],
         "city":"Lawrence",
         "state":"Massachusetts",
         "postalCode":"01840"
      }
   ]
}
```

Patient 2 after merged<br>
```json
{  
   "resourceType":"Patient",
   "id":"02",
   "meta":{  
      "versionId":"2",
      "lastUpdated":"2019-05-04T19:43:54.599Z"
   },
   "identifier":[  
      {  
         "use":"official",
         "type":{  
            "coding":[  
               {  
                  "system":"http://www.hospital-a/localid",
                  "code":"MRN"
               }
            ]
         },
         "system":"http://www.hospital-a/localid",
         "value":"1000000002",
         "assigner":{  
            "display":"Hospital A"
         }
      }   
   ],
   "active":true,
   "name":[  
      {  
         "use":"official",
         "family":"LINCOLN",
         "given":"MARY"
      },
      {  
         "use":"old",
         "family":"WASHINGTON",
         "given":"MARY"
      }	  
   ],
   "gender":"female",
   "birthDate":"1954-07-04",
   "address":[  
      {  
         "use":"home",
         "line":[  
            "986 Schulist Pathway"
         ],
         "city":"Lawrence",
         "state":"Massachusetts",
         "postalCode":"01840"
      },
      {  
         "use":"old",
         "line":[  
            "456 Main St"
         ],
         "city":"West Newbury",
         "state":"Massachusetts",
         "postalCode":"01985"
      }
   ],
   "link": [
	  {
		"other": {
			"reference":"Patient/01",
			"identifer": {  
				 "use":"old",
				 "type":{  
					"coding":[  
					   {  
						  "system":"http://www.hospital-a/localid",
						  "code":"MRN"
					   }
					]
				 },
				 "system":"http://www.hospital-a/localid",
				 "value":"1000000001",
				 "assigner":{  
					"display":"Hospital A"
				 }
			}, 			
			"display":"Mary WASHINGTON"
		},
		"type": "replaces"
	  }
   ]   
}
```
Patient 1 after merged
```json
{  
   "resourceType":"Patient",
   "id":"01",
   "meta":{  
      "versionId":"1",
      "lastUpdated":"2019-05-04T19:43:54.599Z"
   },
   "identifier":[  
      {  
         "use":"old",
         "type":{  
            "coding":[  
               {  
                  "system":"http://www.hospital-a/localid",
                  "code":"MRN"
               }
            ]
         },
         "system":"http://www.hospital-a/localid",
         "value":"1000000001",
         "assigner":{  
            "display":"Hospital A"
         }
      }   
   ],
   "active":false,
   "name":[  
      {  
         "use":"old",
         "family":"WASHINGTON",
         "given":"MARY"
      }	  
   ],
   "gender":"female",
   "birthDate":"1954-07-04",
   "address":[  
      {  
         "use":"old",
         "line":[  
            "456 Main St"
         ],
         "city":"West Newbury",
         "state":"Massachusetts",
         "postalCode":"01985"
      }
   ],
   "link": [
	  {
		"other": {
			"reference":"Patient/02",
			"identifer": {  
				 "use":"official",
				 "type":{  
					"coding":[  
					   {  
						  "system":"http://www.hospital-a/localid",
						  "code":"MRN"
					   }
					]
				 },
				 "system":"http://www.hospital-a/localid",
				 "value":"1000000002",
				 "assigner":{  
					"display":"Hospital A"
				 }
			}, 			
			"display":"Mary LINCOLN"
		},
		"type": "refer"
	  }
   ]   
}
```

