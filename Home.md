```JSON

[{
   
  	"partyID" : "999"
 	"partyType" : "PERSON"
  	"partystatus" :"party_Enabled"
  	"role":"Employee"
},
  { 
	"Title": "Mr"  
	"FirstName"  :"Krishna"
	"MiddleName" :"Pratap"
	"LastName"   :"Kumawat"
	"Gender"     :"Male"
	"Birthdate"  :"05-06-2000"
},  
  {
  
	"Email_Address": "krishna.kumawat@hotwaxSystems.com"
	"Purposes" :"Primary E-mail Address"
},
  
  {
	"POSTAL_ADDRESS":"Mandsaur"
	"To Name": "Krishna"
	"Address Line": "Mandsaur"
	"City":"Mandsaur"
	"State":"MP"
	"Postal Code":"458001"
	"Country":"India"
},
  {
	"PHONE_MOBILE":"07422 405688"
	"Purposes" :"main phone number"
},
 {
	"PHONE_HOME":"07422 405689"
	"Contact Purpose":"Main phone number"
},
  {
  	"GERNRAL_LOCATION": "Veena Nagar Bombay Hospital INDORE"
},  
  {
  	"User Login Id":"admin"
  	"Password":"123456"
  
},
  ]
  ```
  ## SQL-QUERIES 
1. First we insert record into the master entity query to get the **partyId**
```SQL 
insert into party (party_id,party_type_id,status_id,role_type_id) values ('999','PERSON','PARTY_ENABLED','Empolyee'); 
```  
2. Secondly we create the person using the **partyId**
```SQL
(party_id,first_name,middle_name,last_name,personal_title,gender,birth_date,height,weight) values ('999','krishna','pratap','kumawat','Mr.','Male','2000-06-05');
```
  
  
 