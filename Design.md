# Country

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

# Environmental targets

## MCD, MLD-R
<img width="450" height="299" alt="image" src="https://github.com/user-attachments/assets/335fc645-f354-4fe8-a9c5-a25482107792" />
<img width="450" height="306" alt="image" src="https://github.com/user-attachments/assets/9a3549df-c8ad-4806-b716-a486e0a6025a" />

## Data dictionary

Data dictionary based on [World Bank](https://data.worldbank.org/) data

| **Entity** | **Key** | **Conceptual name** | **Logical name** | **Description** | **Significant examples** | **Data type** | **Specifications** | **Constraints** |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| target | PK | Year | target_year | Year associated to the targets | 2020 | Integer | Superior to current year | Not null. Unique(1). |
| target | | CO2 emission | co2_emission | Yearly CO2 emission in tonnes | 287.09Mt; 447.92Mt; 11,964.13Mt | Decimal | Min : 0,01 | |
| target | | Renewable energy share | renewable_energy_share | Percentage of total renewable energy share in a country in a year | 16.80; 14.90; 50.00 | Decimal | Min : 0,01 | |
| target | | Forest area | forest_area | Percentage of land spanning more than 0,5 hectares. Does not include land used for agriculture | 31.51; 23.24; 59.42 | Decimal | Min : 0,01 | |
| target | | PM2.5 exposure | pm2_5_exposure | Yearly concentration of particulate matter in a year in microgram per cube meter | 11; 48 | Decimal | Min : 0,01 | |
| country | FK | Country | country_iso_code | Country for which the targets are set| France, China, Brazil | Text | | Not null |

(1) Year is unique per country

Targets are optional but at least one must be provided

# Monitoring notes 

<img width="425" height="360" alt="MCD" src="https://github.com/user-attachments/assets/b02fa4ae-b486-4dc2-8fd6-493058b07451" />


<img width="425" height="360" alt="MLD" src="https://github.com/user-attachments/assets/7d978fba-2192-4e8e-b14f-27689f6b545d" />


