# Aging in Place: MA Older Adult Person-Environment Fit Analysis (2020-2024)
An analysis of how environmental factors and physical capabilities interact to influence the potential for aging in place among older adults (65+) in Massachusetts, using 2020–2024 ACS 5-year estimates with R and ArcGIS.



### Why This Project
*Aging in Place* has always been one of my favorite topics to explore. This is not just because of the growing pressure of an aging population, but because older adults face real challenges staying independent as physical limitations arise.

During my graduate studies at the University of Southern California, I had the opportunity to learn about Lawton's Person–Environment (P–E) Fit framework (B = f(P, E, P × E)) from Dr. Jon Pynoos. I was particularly interested in how environmental press (E) and personal competence (P) interact to shape older adults' everyday experiences. Dr. Pynoos's work on home modifications, universal design, and subsidized supportive housing inspired me to explore how the built environment, from private residences to urban spaces, can better support older adults in maintaining their independence so they can stay in their homes and communities as long as possible.

For this project, I apply this framework to explore how the relationship between older adults' physical capabilities and their living and social environments may influence their ability to age in place in Massachusetts.


### Technical Highlights
*
*
*

### Key Findings
* **1**
* **2**
* **3**

--- 


## Data

The main data was retrieved from **IPUMS USA** using the 2020–2024 ACS 5-year sample, restricted to Massachusetts.

GIS data:

- PUMA Boundaries: Retrieved from **IPUMS NHGIS** for the 2020–2024 ACS 5-year period and joined with the main dataset for spatial analysis.
  
- County Boundaries: Retrieved from the *USA Census Counties* layer in **Esri Living Atlas** to provide geographic reference and boundary labels for map visualizations.

- HUD Section 202 Properties: Retrieved from **HUD Open Data** to map property locations and information.


**Data Source Citation:**

> Steven Ruggles, Sarah Flood, Matthew Sobek, Daniel Backman, Grace Cooper, Julia A. Rivera Drew, Stephanie Richards, Renae Rodgers, Jonathan Schroeder, and Kari C.W. Williams. IPUMS USA: Version 16.0 [dataset]. Minneapolis, MN: IPUMS, 2025. https://doi.org/10.18128/D010.V16.0

> Jonathan Schroeder, David Van Riper, Steven Manson, Grace Cooper, Zachary Krause, Tracy Kugler, Tsu Zhu, and Steven Ruggles. IPUMS National Historical Geographic Information System: Version 21.0 [dataset]. Minneapolis, MN: IPUMS. 2026. http://doi.org/10.18128/D050.V21.0

> U.S. Census Bureau. 2023 TIGER/Line Shapefiles [geographic data]. Distributed through Esri Living Atlas, USA Census Counties layer. https://www.arcgis.com/home/item.html?id=14c5450526a8430298b2fa74da12c2f4

> U.S. Department of Housing and Urban Development. HUD Section 202 Properties [web map]. HUD Open Data. Created December 20, 2019; updated October 26, 2026. https://hudgis-hud.opendata.arcgis.com/datasets/HUD::hud-section-202-properties/about

Raw ACS/IPUMS data files are not included in this repository and can be obtained by registering through IPUMS USA/NHGIS and downloading the corresponding ACS 5-year samples. For detailed information on variable selection and definitions, please refer to [Code Book](https://github.com/user-attachments/files/35005924/code_14.pdf).


### Data Wrangling 

After filtering the data to individuals aged 65 and older, the final sample includes **76,899 observations** for descriptive and spatial analysis. To explore generational differences within the P–E Fit framework, older adults were categorized into three cohorts based on birth year: 

* **Greatest Generation** (1900–1926)

* **Silent Generation** (1927–1945)

* **Baby Boomers** (1946–1964)


As the analysis centers on E (environmental factors) and P (personal physical capabilities), the following variables were categorized and engineered:

* **E (Environmental Factors)**

  - **`community_dwelling`**: combining `OWNERSHP` and `GQ` to distinguish older adults living in community-based housing from those living in institutional and noninstitutional group                                    quarters.
    
  - **`housing_tenure`**: representing `OWNERSHPD`, indicating homeownership and rental status among older adults living in community-based housing, including Owner (No Mortgage), Owner                             (With Mortgage), Renter (No Cash Rent), and Renter (With Cash Rent).  Institution / Group Quarters observations are assigned NA.
    
  - **`living_arrangement`**: combining the derived household size variable (`n_hh`), relationship to the household head (`RELATE`), and group-quarter status (`GQ`) to categorize older                                  adults' living arrangements, including Living Alone, Senior is Head (Living with Others), Lives with Spouse, Lives with Adult Child, Lives with Sibling,                                    Lives with Older Parent, Lives with Non-Relatives / Roommates, Lives with Other Relatives, and Institution / Group Quarters.


* **P (Personal Physical Capabilities)**

  - **`has_adl`**: combining two variables, `DIFFCARE` and `DIFFPHYS`, indicating limitations in self-care and basic physical mobility.

  - **`has_iadl`**: representing the variable `DIFFMOB`, indicating limitations in performing basic activities outside the home independently. 

  - **`has_cognitive`**: representing the variable `DIFFREM`, indicating difficulties with memory and cognitive functioning.

  - **`has_sensory`**: combining two variables, `DIFFEYE` and `DIFFHEAR`, indicating limitations in vision and hearing.

  - **`n_physical_limitations`**: counting the number of limitation categories above (`has_adl`, `has_iadl`, `has_cognitive`, and `has_sensory`) for each observation.


In addition to P and E, I also included F (Personal Financial Security) to identify older adults with low incomes and examine their reliance on public assistance programs and services. 

* **F (Personal Financial Security)**
  
  - **`under_200_fpl`**: representing the variable `POVERTY`, identifying older adults with family incomes below 200% of the federal poverty threshold.
 
  - **`snap_recipient`**: representing the variable `FOODSTMP`, identifying older adults who receive SNAP (food stamp) benefits.
 
  - **`has_medicare`**: representing the variable `HINSCARE`, identifying older adults covered by Medicare.
 
  - **`has_medicaid`**: representing the variable `HINSCAID`, identifying older adults covered by Medicaid (MassHealth).
  
  - **`total_support_income`**: summing four variables, `INCSS`, `INCWELFR`, `INCRETIR`,`INCSUPP`, to calculate the total amount of income older adults receive from Social Security,                                       public assistance / welfare cash, retirement and pension income, and Supplemental Security Income (SSI).
    
  - **`pct_support_income`**: representing the percentage of older adults’ total personal income (`INCTOT`) accounted for by `total_support_income`.
 
  - **`support_level`**: categorizing `pct_support_income` into four groups based on percentage: "No Support (0%)", "Light Support (<30%)", "Moderate Support (30–70%)", and "High Support                           (>70%)".
 
  - **`family_income_support`**: representing whether older adults receive additional financial support from family members, based on whether family income (`FTOTINC`) exceeds their total                                  personal income (`INCTOT`). Institutional and group quarters observations are excluded and assigned `NA`.



## Exploratory Data Analysis (EDA)

The goal of this exploratory analysis is to examine generational differences across physical capabilities (P), living environments (E), and financial security (F), and how their intersection impacts older adults' ability to age in place.


### Demographic Overview


<img width="850" alt="overview1_sex_gen" src="https://github.com/user-attachments/assets/7481b126-9499-4273-8877-1df1d2b63083" />


Overall, the sex difference among the state's older population is relatively modest (55.6% female vs. 44.4% male). This is largely because the population is dominated by Baby Boomers (53.4% female vs. 46.6% male) and the Silent Generation (59.7% female vs. 40.3% male), where proportions stay fairly close. With longer life expectancy, the sex distribution will likely remain stable and balanced.

Interestingly, even though the oldest Baby Boomers turned 65 only about a decade ago, they already make up the majority of the state's older population. As more Boomers reach age 65 in the coming years, their share of the older adult population is expected to grow rapidly.




<img width="1300" alt="overview2_marst_by_gen_and_sex" src="https://github.com/user-attachments/assets/8341a8ad-90bd-40df-9a54-d2be52dbc180" />

Across both sexes, the proportion of married older adults steadily declines while widowhood rises sharply across generations, from Baby Boomers to the Greatest Generation. However, older men are consistently more likely than older women to be married with a spouse present, while women have substantially higher rates of widowhood across all three generational cohorts. This reflects a common pattern in later life, as men are more likely to remarry after losing a spouse, while women are more likely to remain widowed.

Another interesting finding across all three cohorts is the share of divorced and never-married older adults. Women generally have slightly higher percentages of divorce and never-married status than men, although these differences are much smaller than the gaps seen in marriage and widowhood. Meanwhile, Baby Boomers have comparatively higher proportions of divorced and never-married individuals than older generations, reflecting changing attitudes toward marriage, divorce, and family structures.

Overall, these patterns suggest that older women in Massachusetts may face greater challenges when aging in place, as higher rates of widowhood and divorce may increase their need for additional support in later life. Meanwhile, Baby Boomers' changing relationship patterns may also affect their ability to live independently as they age.



### Environmental Factors (E)

This section explores *Environmental Factors* across three dimensions and compares their characteristics among three generational cohorts. First, **Living Independence** compares community-based housing with institutional settings and group quarters. Second, **Housing Stability** considers whether older adults can afford to stay in their homes over time. Third, **Social Support** looks at whether older adults live alone or with family members who can provide daily assistance.


**1. Primary Living Setting (Independency)**

<img width="850" alt="e1_dashboard_living_seting" src="https://github.com/user-attachments/assets/b2cbd5a0-3405-4896-94f9-ba89a28dcdca" />

Across the state, the vast majority of older adults live in community settings, while only a small fraction reside in institutional settings or group quarters. Comparing cohorts, the proportion of seniors living in institutional settings or group quarters increases across generations, from Baby Boomers to the Greatest Generation, although community living remains the dominant arrangement for all three groups.


**2. Housing Tenure (Stability)**

<img width="850" alt="e2_dashboard_housingtenure" src="https://github.com/user-attachments/assets/e0a1faa2-4776-47d7-8718-ea3b04cbc308" />






**3. Living Arrangement (Social Relationship)**

<img width="850" alt="e3_dashboard_livinarrangment" src="https://github.com/user-attachments/assets/15891afa-383e-49ce-a841-b894b7f07f89" />










### Personal Functional Capacity (P)

 **1. Overall of Functional Limitations**

<img width="850" alt="p1_functional_domains_by_generation" src="https://github.com/user-attachments/assets/61fa543a-945f-4354-8fe4-aadce61a315b" />






 **2. Average Number of Functional Limitations**
 

<img width="850" alt="p3_adl_by_sexngeneration" src="https://github.com/user-attachments/assets/e5d573a5-2b85-4364-b580-d474e22c3094" />










 **3. ADL Limitations & Sex**


<img width="850" alt="p2_adl_by_sexngeneration" src="https://github.com/user-attachments/assets/ba3a3660-e5ee-4155-81af-fd0f67dff658" />










### Personal Functional Capacity (P) * Environmental Factors (E)


**1. ADL Limitations * Housing Teunre**


<img width="850" alt="pe1_tenure" src="https://github.com/user-attachments/assets/7cb8bbde-1755-48b0-9022-7cd5a227a2c7" />



**2. ADL Limitations * Living Arrangement**


<img width="850" alt="pe2_arrangement" src="https://github.com/user-attachments/assets/d5d077a3-1b2c-43a5-9888-4c9361e0defe" />



### Personal Financial Security (F)

**1. Public Benefits Coverage**


<img width="850" alt="f1_overview1" src="https://github.com/user-attachments/assets/4ba857df-4639-4f90-bb14-98857e577e3f" />



**2. Low-Income & Family Support**


<img width="850" alt="f2_overview2" src="https://github.com/user-attachments/assets/b8e02a76-6273-407c-b371-4095c087c1ab" />



**3. Personal Functional Capacity (P) * Person's Financial Security (F)**


<img width="850" alt="f3_fp" src="https://github.com/user-attachments/assets/83817e19-c157-4f07-911b-78df0a65f17f" />



**4. Personal Functional Capacity (P) * Environmental Factors (E) * Person's Financial Security (F)**


<img width="850" alt="f4_f*p*e" src="https://github.com/user-attachments/assets/6d33c0c5-0443-4da8-8fa8-558b4aa2551b" />


## ArcGIS Mapping 

### Map #1  

<img width="850" alt="argis_map_1" src="https://github.com/user-attachments/assets/5b595b18-85c0-423f-a596-523678461a62" />


### Map #2

<img width="850" alt="argis_map_2" src="https://github.com/user-attachments/assets/4faaaf73-3a79-4df7-92bf-51ad0d9ee77e" />


### Map #3

<img width="850" alt="argis_map_3" src="https://github.com/user-attachments/assets/d226b371-4ccb-41e8-a72b-416926118bd4" />


### Map #4

<img width="850" alt="argis_map_4" src="https://github.com/user-attachments/assets/20ce8af7-0093-4adc-be54-948dafb0a2d6" />


### Map #5


<img width="850" alt="argis_map_5_updated" src="https://github.com/user-attachments/assets/8aabdc27-7936-46fb-bad3-0c096cd93f8b" />



## Conclusion










