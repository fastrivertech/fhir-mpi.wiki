## FHIR Link Operation

The link operation links two patients from the same organization by using patient identifiers.  The link operation is performed by an HTTP PUT command as shown: <br>

PUT [base]/Patient/$link?[parameters] {&_format=[mime-type]} <br>
[headers] <br>

[headers] <br>
Accept: application/fhir+json;charset=UTF-8 <br>	
Content-Type: application/fhir+json;charset=UTF-8 <br>

[parameters] <br>
identifier=[system]|[code]& identifier=[system]|[code] <br>
where the value of [code] matches Identifier.value, and the value of [system] matches the system property of the Identifier or Coding

The first identifier is the target patient id; the second identifier is the source patient identifier; the operation links the second identifier to the first identifier.  In result,  both patients are connected but remain distinct. <br>

For example, <br>
PUT [base]/Patient/$link?patient.identifier=http://www.hospital-a/localid|1000000001&patient.identifier=http://www.hospital-b/localid|2000000001

If the parameters are not valid, the server shall respond with a 400  Bad Request HTTP status code; and shall provide an OperationOutcome identifying the issues. If the identifier is not found, the server shall respond with a 404  Not Found HTTP status code; and shall provide an OperationOutcome identifying the. If the operation is successful, the server shall return a 202  Accepted HTTP status code if the identifier has been linked; the server shall return a 200 OK HTTP status code if the link is executed successfully with a Last-Modified header, an ETag header which contains the new versionId of the target resource, and a Location header of the target resource. Optionally, the server responds with a body of a target patient resource containing a link to refer to the source patient resource. The request body is not required. <br>

After the link, <br>

GET [base]/Patient/[source Id] or [target Id] <br>
The server returns 200 OK HTTP status code with a patient resource with a link to refer to the target or source patient resource. The server returns 404 Not Found HTTP status code if the id is not found. <br>

For an example of a response, <br>
```json
HTTP 200 OK
Date: Sat, 09 Feb 2013 16:09:50 GMT
Last-Modified: Sat, 02 Feb 2013 12:02:47 GMT  
ETag:  “W/2”
Location:  [base]/Patient/[id]/_history/[vid]
Content-Type:  application/fhir-json;charset=UTF=8
```

Patient 1 <br>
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
         "family": "JOHN",
         "given": "SMITH"
      }	  
   ],
   "gender":"male",
   "birthDate":"1970-08-08",
   "address":[  
      {  
         "use":"home",
         "line":[  
            "585 LEBANON STREET"
         ],
         "city":"MELROSE",
         "state":"MA",
         "postalCode":"02176"
      }
   ]
}
```

Patient 2 <br>
```json
{  
   "resourceType":"Patient",
   "id":"02",
   "meta":{  
      "versionId":"1",
      "lastUpdated":"2019-05-04T19:43:54.599Z"
   },
   "identifier":[  
      {  
         "use":"official",
         "type":{  
            "coding":[  
               {  
                  "system":"http://www.hospital-b/localid",
                  "code":"MRN"
               }
            ]
         },
         "system":"http://www.hospital-b/localid",
         "value":"2000000001",
         "assigner":{  
            "display":"Hospital B"
         }
      }   
   ],
   "active":true,
   "name":[  
      {  
         "use":"official",
         "family": "JOHN",
         "given": "SMITH"
      }	  
   ],
   "gender":"male",
   "birthDate":"1970-08-08",
   "address":[  
      {  
         "use":"home",
         "line":[  
            "680 CENTER STREET"
         ],
         "city":"BROCKTON",
         "state":"MA",
         "postalCode":"02302"
      }
   ]
}
```

Patient 1 after linked <br>
```json
{  
   "resourceType":"Patient",
   "id":"01",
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
         "family": "JOHN",
         "given": "SMITH"
      }	  
   ],
   "gender":"male",
   "birthDate":"1970-08-08",
   "address":[  
      {  
         "use":"home",
         "line":[  
            "585 LEBANON STREET"
         ],
         "city":"MELROSE",
         "state":"MA",
         "postalCode":"02176"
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
						  "system":"http://www.hospital-b/localid",
						  "code":"MRN"
					   }
					]
				 },
				 "system":"http://www.hospital-b/localid",
				 "value":"2000000001",
				 "assigner":{  
					"display":"Hospital B"
				 }
			}, 			
			"display":"JOHN SMITH"
		},
		"type": "seealso"
	  }
   ]      
}

```

Patient 2 after linked <br>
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
                  "system":"http://www.hospital-b/localid",
                  "code":"MRN"
               }
            ]
         },
         "system":"http://www.hospital-b/localid",
         "value":"2000000001",
         "assigner":{  
            "display":"Hospital B"
         }
      }   
   ],
   "active":true,
   "name":[  
      {  
         "use":"official",
         "family": "JOHN",
         "given": "SMITH"
      }	  
   ],
   "gender":"male",
   "birthDate":"1970-08-08",
   "address":[  
      {  
         "use":"home",
         "line":[  
            "680 CENTER STREET"
         ],
         "city":"BROCKTON",
         "state":"MA",
         "postalCode":"02302"
      }
   ],
   "link": [
	  {
		"other": {
			"reference":"Patient/01",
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
				 "value":"1000000001",
				 "assigner":{  
					"display":"Hospital A"
				 }
			}, 			
			"display":"JOHN SMITH"
		},
		"type": "seealso"
	  }
   ]      
}
```

