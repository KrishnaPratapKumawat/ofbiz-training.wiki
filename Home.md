```JSON
{
	"firstName":"krishna",
	"middleName":"pratap",
	"lastName":"kumawat",
	"mobileNo":"9995887471",
	"gender":"Male",
	"email":"krishna.kumawat@hotwaxsystems.com",
	"address":[  
 {
			"firstName":"krishna",
			"middleName":"pratap",
			"lastName":"kumawat",
			"houseNo":"21",
			"streetAddress":null,
			"area":"Jain Mhaveer triantkar colony",
			"city":"Mandsaur",
			"state":"Madhya Pradesh",
			"country":"India",
			"postalCode":"458002",
			"addressType":"Home"
		},
		{
			"name":"Ips Academy"
			"houseNo":"null",
			"streetAddress":"Rau Road",
			"area":"RajendraNagar",
			"city":"Indore",
			"state":"Madhya Pradesh",
			"country":"India",
			"postalCode":"452001",
			"addressType":"PGCollege"
		},
		{
			"name":"Hotwax Systems"
			"houseNo":"80",
			"streetAddress":"Scheme Number 78",
			"area":"Part II, Vijay Nagar",
			"city":"Indore",
			"state":"Madhya Pradesh",
			"country":"India",
			"postalCode":"452010",
			"addressType":"Office"
		}
}
  ]
}
  ```
  ## SQL-QUERIES 
1. First we insert the record into the master entity query to get the **partyId**
```SQL 
insert into party (party_id,party_type_id,status_id) values ('2000','PERSON','PARTY_ENABLED');
```  
2. Secondly we create the person using the **partyId**
```SQL
(party_id,first_name,middle_name,last_name,personal_title,gender,birth_date) values ('2000','krishna','pratap','kumawat','Mr.','Male','2000-06-05');
```
  
  
 