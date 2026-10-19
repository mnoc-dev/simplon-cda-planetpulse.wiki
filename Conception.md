
<img width="416" height="451" alt="image" src="https://github.com/user-attachments/assets/d4b56e03-96fa-44ad-be3f-dc6c98def40b" />

<img width="432" height="450" alt="image" src="https://github.com/user-attachments/assets/136550cb-d47c-4e32-81b2-58b609faf0c4" />

<html>
<body>

**Entity** | **Property** | **Logical property** | **Description** | **Constraints**
-- | -- | -- | -- | --
COUNTRY | country name | country_name | the country name | Mandatory
  | iso code | iso_code | 2 char’s code to define a country | PK
  | population | population | number of people in a country | Mandatory
  | url flag | url_flag | country’s flag in SVG format | Optional
  | area | area_km | size of a country in km | Mandatory
REGION |   |   |   |  
  | region | region | The geographic region the country belongs to | PK
SUBREGION |   |   |   |  
  | subregion | subregion | The geographic sub-region the country belongs to  (united nations geoscheme) | PK
  |   |   |   |  
  |   |   |   |  
  |   |   |   |  
**Property** | **Example** | **Longest char number** | **Char number rounded** | **Postgres Type**
  |   |   |   |  
 
country_name | Saint Helena Ascension and Tristan da Cunha | 43 | 50 | Varchar(50)
region | South America | 13 | 20 | Varchar(20)
subregion | Australia and New Zealand | 25 | 30 | Varchar(30)
iso code | ZW Zimbabwe | 2 | 2 | Char(2)
population | India =  1476625576 | 11 | 11 | Int
url flag | https://flags.restcountries.com/v5/svg/as.svg | 45 |   | Varchar(50)
area | Russia = 17098242 Vatican = 0,44 | 82 numbers after comma |   | Numeric(10,2)


</body>

</html>
Entity	Property	Logical property	Description	Constraints
COUNTRY	country name	country_name	the country name	Mandatory
	iso code	iso_code	2 char’s code to define a country	PK
	population	population	number of people in a country	Mandatory
	url flag	url_flag	country’s flag in SVG format	Optional
	area	area_km	size of a country in km	Mandatory
REGION				
	region	region	The geographic region the country belongs to 	PK
SUBREGION				
	subregion	subregion	 The geographic sub-region the country belongs to   (united nations geoscheme)	PK
				
				
				
Property	Example	Longest char number	Char number rounded	Postgres Type
				
				
country name	[Saint Helena Ascension and Tristan da Cunha](https://worldpopulationreview.com/countries/saint-helena-ascension-and-tristan-da-cunha) 	43	50	Varchar(50)
region	South America	13	20	Varchar(20)
subregion	Australia and New Zealand	25	30	Varchar(30)
iso code	ZW Zimbabwe	2	2	Char(2)
population	India =  1476625576 	11	11	Int
url flag	https://flags.restcountries.com/v5/svg/as.svg	45		Varchar(50)
area	Russia = 17098242  Vatican = 0,44	8 2 numbers after comma		Numeric(10,2)