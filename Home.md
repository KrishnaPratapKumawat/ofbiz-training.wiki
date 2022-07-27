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
3.Then we add the contact information of the person.
```SQL
insert into contact_mech (contact_mech_id,contact_mech_type_id,info_string) values ('2000','EMAIL_ADDRESS','krishna.kumawat@hotwaxsystems.com');

insert into contact_mech (contact_mech_id,contact_mech_type_id,info_string) values ('2001','TELECOM_NUMBER',null);
insert into telecom_number (contact_mech_id,country_code,contact_number) values ('2001','91',9995887471);

insert into contact_mech (contact_mech_id,contact_mech_type_id,info_string) values ('2002','POSTAL_ADDRESS',null)
insert into postal_address (contact_mech_id,to_name,attn_name,address1,address2,house_number,city,postal_code,country_geo_id,state_province_geo_id) values ('2002','krishna pratap kumawat',’Home’,'Jain triankar colony','chandrapura','21','Mandsaur','458002','IND','IN-MP')
insert into party_contact_mech (party_id,contact_mech_id,from_date) values ('2000','2002','2019-02-16 00:00:00');

insert into contact_mech (contact_mech_id,contact_mech_type_id,info_string) values ('2003','POSTAL_ADDRESS',null)
insert into postal_address (contact_mech_id,to_name,attn_name,address1,address2,house_number,city,postal_code,country_geo_id,state_province_geo_id) values ('2003','IPS Academy','PG College','Rau Road','Chhoti Gwaltoli',1,'Indore','452001','IND','IN-MP')
insert into party_contact_mech (party_id,contact_mech_id,from_date) values ('2000','2003','2019-02-16 00:00:00')

insert into contact_mech (contact_mech_id,contact_mech_type_id,info_string) values ('2004','POSTAL_ADDRESS',null)
insert into postal_address (contact_mech_id,to_name,attn_name,address1,address2,house_number,city,postal_code,country_geo_id,state_province_geo_id) values ('2004','Hotwax Systems','Office','Scheme Number 78','Part II, Vijay Nagar',80,'Indore','452010','IND','IN-MP')
insert into party_contact_mech (party_id,contact_mech_id,from_date) values ('2000','2004','2019-02-16 00:00:00')

```
  
  
 