# Country

<img width="416" height="451" alt="image" src="https://github.com/user-attachments/assets/d4b56e03-96fa-44ad-be3f-dc6c98def40b" />

<img width="432" height="450" alt="image" src="https://github.com/user-attachments/assets/136550cb-d47c-4e32-81b2-58b609faf0c4" />

| Entity | Conceptual name | Logical name | Description | Example | Specifications | Postgres type | Constraints |
|---|---|---|---|---|---|---|---|
| Country | country name | country_name | The country name | Saint Helena Ascension and Tristan da Cunha | 43 characters | `VARCHAR(50)` | MAND |
|  | iso code | iso_code | 2-character code to define a country | ZW Zimbabwe | 2 characters | `CHAR(2)` | PK |
|  | population | population | Number of people in a country | India = 1476625576 | 11 characters | `INT` | MAND |
|  | url flag | url_flag | Country's flag in SVG format | https://flags.restcountries.com/v5/svg/as.svg | 45 characters | `VARCHAR(50)` | MAND |
|  | area | area_km | Size of a country in km² | Russia = 17098242; Vatican = 0.44 | 8 digits before the decimal point, 2 after | `NUMERIC(10,2)` | MAND |
| Region | region | region | The geographic region the country belongs to | South America | 13 characters | `VARCHAR(20)` | PK/FK |
| Subregion | subregion | subregion | The geographic subregion the country belongs to (United Nations geoscheme) | Australia and New Zealand | 25 characters | `VARCHAR(30)` | PK/FK |

# Environmental targets

## MCD, MLD-R
<img width="450" height="299" alt="image" src="https://github.com/user-attachments/assets/335fc645-f354-4fe8-a9c5-a25482107792" />
<img width="450" height="306" alt="image" src="https://github.com/user-attachments/assets/9a3549df-c8ad-4806-b716-a486e0a6025a" />

## Data dictionary

Data dictionary based on [World Bank](https://data.worldbank.org/) data

| **Entity** | **Conceptual name**    | **Logical name**       | **Description**                                                                                | **Example**                                                                                            | **Specifications**       | **Postgres type** | **Constraints**     |
| :--------- | :--------------------- | :--------------------- | :--------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------- | :----------------------- | :---------------- | :------------------ |
| target     | Year                   | target_year            | Year associated to the targets                                                                 | 2020                                                                                                   | Superior to current year | `Integer`           | PK. MAND. UN(1) |
|            | CO2 emission           | co2_emissions           | Yearly CO2 emissions in tonnes                                                                  | 287.09 Megatonnes (France, 2020); 447.92 Megatonnes (Brazil, 2020) ; 11,964.13 Megatonnes (China,2020) | Min : 0,01               | `NUMERIC(12,2)`     | MAND(2)             |
|            | Renewable energy share | renewable_energy_share | Percentage of total renewable energy share in a country in a year                              | 16.8 (France, 2020) ; 0.10 (Turkmenistan, 2020) ;                                                       | Min : 0,01               | `NUMERIC(5,2)`      | MAND(2)             |
|            | Forest area            | forest_area            | Percentage of land spanning more than 0,5 hectares. Does not include land used for agriculture | 27.92 (France, 2023) ; 18.78 (China, 2023) ; 65.93 (Brazil, 2023)                                      | Min : 0,01               | `NUMERIC(5,2)`      | MAND(2)             |
|            | PM2.5 exposure         | pm_25_exposure         | Yearly concentration of  particulate matter in a year in microgram per cube meter              | 47.7 (France, 2024); 11.7 (China, 2024); 11.4 (Brazil, 2024)                                           | Min : 0,01               | `NUMERIC(5,2)`      | MAND(2)             |
|            |                        |                        |                                                                                                |                                                                                                        |                          |                   |                     |
| **Entity** | **Conceptual name**    | **Logical name**       | **Description**                                                                                | **Example**                                                                                            | **Specifications**       | **Postgres type** | **Constraints**     |
| country    | Country                | country_iso_code       | Country for which the targets are set                                                          | France, China, Brazil                                                                                  |                          | `VARCHAR(2)`        | FK. MAND            |

(1) Year is unique per country

(2) Targets are optional but at least one must be provided

# Monitoring notes 

<img width="425" height="360" alt="MCD" src="https://github.com/user-attachments/assets/b02fa4ae-b486-4dc2-8fd6-493058b07451" />


<img width="425" height="360" alt="MLD" src="https://github.com/user-attachments/assets/7d978fba-2192-4e8e-b14f-27689f6b545d" />

## Data dictionary - NOTES

Entity | Conceptual name | Logical name | Description | Example | Specifications | Postgres type | Constraints
-- | -- | -- | -- | -- | -- | -- | --
NOTES | creation date | creation_date | Creation date of the note that identifies each note | 2026-10-22 09:30:00+02 | Date and time with time zone | `TIMESTAMPTZ` | PK. MAND. NOT NULL
  | title | title | Title of the note | France energy report | Text (min: 1, max: 255) | `VARCHAR(255)` | MAND. NOT NULL
  | date | date_report | Date of the data report | 2026-10-20 | Date | `DATE` | MAND. NOT NULL
  | content | content | Comment or remark | Renewable energy production increased in 2025. | Text (min: 1, max: 10000) | `VARCHAR(10000)` | MAND. NOT NULL
  |
| **Entity** | Conceptual name | Logical name | Description | Example | Specifications | Postgres type | Constraints
COUNTRY | ISO code | iso_code | ISO code for each country | FR | Two-character country code | `CHAR(2)` | FK. MAND

# Indicators

<img width="734" height="243" alt="2026-10-23 12_11_05-Looping -  mcd_brief_planet_pulse" src="https://github.com/user-attachments/assets/07f9acaa-b69d-47b4-ac26-0a6fc71b9433" />

<img width="416" height="270" alt="2026-10-23 12_14_04-Looping -  mcd_brief_planet_pulse" src="https://github.com/user-attachments/assets/3b1b939b-902c-4dc1-a8d8-2374985e2bf3" />

### Indicators

| Conceptual name | Logical name | Description | Example | Specifications | Postgres type | Constraints |
|---|---|---|---|---|---|---|
| Year | indicator_year | Year used to identify the country's indicators | 2026 | Current year or several years past | Integer | PK. UN |
| Forest area | forest_area | Forest area (% of land area) is the share of total land area under natural or planted stands of trees of at least 5 meters in situ, whether productive or not. Excludes tree stands in agricultural production systems (fruit plantations, agroforestry) and trees in urban parks and gardens. | 0.6111 | Min : 0,01 | numeric(5,2) | MAND |
| CO2 emission | co2_emission | CO₂ occurs naturally in the atmosphere. It plays a key role in the Earth's carbon cycle and is constantly transferred between different environments. A very large proportion of CO₂ is dissolved and stored in the oceans, which act as carbon sinks. | 272 tonnes | Min : 0,01 | numeric(12,2) | MAND |
| PM2.5 exposure | pm25_exposure | Population-weighted exposure to ambient PM2.5 pollution is the average level of exposure of a nation's population to suspended particles measuring less than 2.5 microns in aerodynamic diameter. | 17,5 µg/m³ | Min : 0,01 | numeric(3,1) | MAND |
| Renewable energy share | renewable_energy_share | Share of renewable energy (solar, biogas, plant-based sources, etc.) | 0.465 | Min : 0,01 | numeric(5,2) | MAND |

**Data dictionary legend**

PK = Primary Key

FK = Foreign Key

UN = Unique

MAND = Mandatory

