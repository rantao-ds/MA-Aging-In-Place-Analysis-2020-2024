# Aging in Place: MA Older Adult Person-Environment Fit Analysis (2020-2024)
An analysis of how environmental factors, personal functional capacity, and financial security interact to shape the potential for aging in place among older adults (65+) in Massachusetts, using 2020–2024 ACS 5-year estimates with R and ArcGIS.


### Why This Project
*Aging in Place* has always been one of my favorite topics to explore. This is not only because of the growing challenges associated with an aging population, but also because older adults face real difficulties maintaining their independence as functional limitations emerge.

During my graduate studies at the University of Southern California, I had the opportunity to learn about Lawton's Person–Environment (P–E) Fit framework (B = f(P, E, P × E)) from Dr. Jon Pynoos. I was particularly interested in how environmental press (E) and personal competence (P) interact to shape older adults' everyday experiences. Dr. Pynoos's work on home modifications, universal design, and subsidized supportive housing inspired me to explore how the built environment, from private residences to urban spaces, can better support older adults in maintaining their independence and remaining in their homes and communities as long as possible.

For this project, I apply Lawton's P–E Fit framework, incorporating Personal Financial Security (F) as an additional analytical dimension, to explore how Personal Functional Capacity (P), Environmental Factors (E), and Personal Financial Security (F) interact to shape the potential for aging in place.


## Data

The primary dataset was retrieved from **IPUMS USA** using the 2020–2024 ACS 5-year sample, restricted to Massachusetts.

GIS Data:

- **PUMA Boundaries**: Retrieved from **IPUMS NHGIS** for the 2020–2024 ACS 5-year period and joined with the primary dataset for spatial analysis.
  
- **County Boundaries**: Retrieved from the *USA Census Counties* layer in **Esri Living Atlas** to provide geographic context and boundary labels for map visualizations.

- **HUD Section 202 Properties**: Retrieved from **HUD Open Data** to map property locations and related information.


**Data Source Citation:**

> Steven Ruggles, Sarah Flood, Matthew Sobek, Daniel Backman, Grace Cooper, Julia A. Rivera Drew, Stephanie Richards, Renae Rodgers, Jonathan Schroeder, and Kari C.W. Williams. IPUMS USA: Version 16.0 [dataset]. Minneapolis, MN: IPUMS, 2025. https://doi.org/10.18128/D010.V16.0

> Jonathan Schroeder, David Van Riper, Steven Manson, Grace Cooper, Zachary Krause, Tracy Kugler, Tsu Zhu, and Steven Ruggles. IPUMS National Historical Geographic Information System: Version 21.0 [dataset]. Minneapolis, MN: IPUMS. 2026. http://doi.org/10.18128/D050.V21.0

> U.S. Census Bureau. 2023 TIGER/Line Shapefiles [geographic data]. Distributed through Esri Living Atlas, USA Census Counties layer. https://www.arcgis.com/home/item.html?id=14c5450526a8430298b2fa74da12c2f4

> U.S. Department of Housing and Urban Development. HUD Section 202 Properties [web map]. HUD Open Data. Created December 20, 2019; updated October 26, 2026. https://hudgis-hud.opendata.arcgis.com/datasets/HUD::hud-section-202-properties/about

The raw ACS/IPUMS microdata and NHGIS geographic files are not included in this repository and can be obtained by registering through IPUMS USA and NHGIS, respectively, and downloading the corresponding datasets. For detailed information on variable selection and definitions, please refer to the [CodeBook](https://github.com/user-attachments/files/35005924/code_14.pdf).


### Data Wrangling 

After filtering the data to individuals aged 65 and older, the final analytical sample includes **76,899 observations** for descriptive and spatial analyses. To examine generational differences within the P–E Fit framework, older adults were categorized into three generational cohorts based on birth year:

* **Greatest Generation** (1900–1926)

* **Silent Generation** (1927–1945)

* **Baby Boomers** (1946–1964)


Based on the P–E Fit framework, the following variables were created and categorized to examine Environmental Factors (E) and Personal Functional Capacity (P):

* **E (Environmental Factors)**

  - **`community_dwelling`**: Combines `OWNERSHP` and `GQ` variables to distinguish older adults living in community-based housing from those living in institutional and noninstitutional group quarters.
    
  - **`housing_tenure`**: Based on the `OWNERSHPD` variable, identifying homeownership and rental status among older adults living in community-based housing. Categories include Owner (No Mortgage), Owner (With Mortgage), Renter (No Cash Rent), and Renter (With Cash Rent). Institutional and group-quarter observations are assigned `NA`.
    
  - **`living_arrangement`**: Combines the household size variable I created (`n_hh`), the relationship to the household head (`RELATE`), and group-quarter status (`GQ`) to categorize older adults' living arrangements. Categories include Living Alone, Senior is Head (Living with Others), Lives with Spouse, Lives with Adult Child, Lives with Sibling, Lives with Older Parent, Lives with Non-Relatives / Roommates, Lives with Other Relatives, and Institution / Group Quarters.

* **P (Personal Functional Capacity)**

  - **`has_adl`**: A combined measure using variables `DIFFCARE` and `DIFFPHYS` to assess **Activities of Daily Living (ADL) limitations**, specifically difficulties with self-care and basic physical mobility. This serves as the primary measure of functional limitations in this aging-in-place analysis.

  - **`has_iadl`**: Based on the `DIFFMOB` variable, measuring **Instrumental Activities of Daily Living (IADL) limitations**, specifically difficulties with activities outside the home that require independent functioning.

  - **`has_cognitive`**: Based on the `DIFFREM` variable, measuring **Cognitive limitations**, including difficulties with memory and cognitive functioning.

  - **`has_sensory`**: A combined measure using variables `DIFFEYE` and `DIFFHEAR` to assess **Sensory limitations** related to vision and hearing.

  - **`n_limitations`**: Counts the number of limitation categories across the four measures (`has_adl`, `has_iadl`, `has_cognitive`, and `has_sensory`) for each observation.


In addition to P and E, I also incorporated F (Personal Financial Security) as an additional analytical dimension to identify older adults with limited financial resources and examine their reliance on public assistance programs and family income support.

* **F (Personal Financial Security)**
  
  - **`under_200_fpl`**: Based on the `POVERTY` variable, identifying older adults living in households with incomes below 200% of the federal poverty threshold.
 
  - **`snap_recipient`**: Based on the `FOODSTMP` variable, identifying older adults who receive Supplemental Nutrition Assistance Program (SNAP) benefits.
 
  - **`has_medicare`**: Based on the `HINSCARE` variable, identifying older adults with Medicare coverage.
 
  - **`has_medicaid`**: Based on the `HINSCAID` variable, identifying older adults with Medicaid (MassHealth) coverage.
  
  - **`total_support_income`**: Sums four variables (`INCSS`, `INCWELFR`, `INCRETIR`, and `INCSUPP`) to calculate total income received from Social Security, public assistance and welfare cash, retirement and pension income, and Supplemental Security Income (SSI).

  - **`pct_support_income`**: Measures the percentage of older adults' total personal income (`INCTOT`) accounted for by `total_support_income`.
 
  - **`support_level`**: Categorizes `pct_support_income` into four groups based on the percentage of personal income from support sources: "No Support (0%)", "Light Support (<30%)", "Moderate Support (30–70%)", and "High Support (>70%)".
 
  - **`family_income_support`**: Identifies potential additional family financial support by comparing family income (`FTOTINC`) with total personal income (`INCTOT`). When family income exceeds personal income, the variable indicates that additional family income is available within the household. Institutional and group quarters observations are excluded and assigned `NA`.



## Exploratory Data Analysis (EDA)

The goal of this exploratory analysis is to examine generational differences across **Environmental Factors (E)**, **Personal Functional Capacity (P)**, and **Personal Financial Security (F)**, as well as how these dimensions intersect to shape older adults' potential to age in place.

### Demographic Overview


<img width="850" alt="overview1_sex_gen" src="https://github.com/user-attachments/assets/7481b126-9499-4273-8877-1df1d2b63083" />

Based on the 2020–2024 ACS 5-year estimates, the total weighted population of Massachusetts was 7,044,056, of which 1,257,175 were adults aged 65 and older. Older adults accounted for approximately 17.85% of the state's total population.

Overall, the sex distribution among older adults shows a modest female majority (55.6% female vs. 44.4% male). This pattern is largely reflected in the two largest generational cohorts: Baby Boomers (53.4% female vs. 46.6% male) and the Silent Generation (59.7% female vs. 40.3% male). 

Interestingly, although the oldest Baby Boomers reached age 65 in 2011, they already account for the majority of Massachusetts' older adult population. As more Baby Boomers reach age 65 over the coming years, their share of the older adult population is expected to continue growing.


<img width="1300" alt="overview2_marst_by_gen_and_sex" src="https://github.com/user-attachments/assets/57df2812-a96f-46f1-935e-070cd8cce004" />


Across both sexes, the proportion of married older adults steadily declines while widowhood rises sharply across generations, from Baby Boomers to the Greatest Generation. However, older men are consistently more likely than older women to be married with a spouse present, while women have substantially higher rates of widowhood across all three generational cohorts. These differences are consistent with broader patterns of gender differences in life expectancy and later-life marital status.

Another interesting finding across all three cohorts is the share of divorced and never-married older adults. Women generally have slightly higher percentages of divorced and never-married status than men, although these differences are much smaller than the gaps observed in marriage and widowhood. Meanwhile, Baby Boomers have comparatively higher proportions of divorced and never-married individuals than older generations, reflecting generational differences in marital and family patterns.

Overall, these patterns highlight substantial gender differences in marital status across generations, particularly the higher prevalence of widowhood among older women. These differences provide important demographic context for understanding the changing characteristics of Massachusetts' older adult population.



### Environmental Factors (E)

This section explores *Environmental Factors* across three dimensions and compares their characteristics among three generational cohorts. First, **Living Independence** examines community-based housing versus institutional settings and group quarters. Second, **Housing Stability** examines homeownership and rental status as indicators of residential stability. Third, **Household Support** looks at whether older adults live alone or with family members who can provide daily assistance. For a broader overview of the demographic and housing characteristics of each cohort, see [Table 1](https://github.com/rantao-ds/MA-Aging-In-Place-Analysis-2020-2024/blob/main/table-1-ma-older-adult-profile.pdf).


**1. Primary Living Setting (Independency)**

<img width="850" alt="e1_dashboard_living_seting" src="https://github.com/user-attachments/assets/b2cbd5a0-3405-4896-94f9-ba89a28dcdca" />

Across Massachusetts, the vast majority of older adults live in community-based settings, while only a small fraction reside in institutional settings or group quarters. Comparing generational cohorts, the proportion living in institutional settings or group quarters increases from Baby Boomers to the Greatest Generation, although community-based living remains the dominant arrangement across all three cohorts.

**2. Housing Tenure (Stability)**

<img width="850" alt="e2_dashboard_housingtenure" src="https://github.com/user-attachments/assets/e0a1faa2-4776-47d7-8718-ea3b04cbc308" />

Excluding institutional settings and group quarters, the vast majority of Massachusetts older adults are homeowners, while renters make up only about 21.5% of the population. However, homeownership does not always mean living debt-free. A substantial share of older adults still carry a mortgage (32.7%), leaving a relatively narrow gap with those who own their homes free and clear (42.4%).

For Baby Boomers, the gap is even narrower, with nearly as many still paying a mortgage (37.7%) as those who own their homes free and clear (40.3%). In contrast, the share of homeowners carrying a mortgage is lower among older cohorts, at 22.9% for the Silent Generation and 12.3% for the Greatest Generation.

Nearly all renters pay cash rent, and the renter share is highest among the Greatest Generation, at approximately 30%. Comparing the youngest and oldest cohorts, institutional and group-quarter residence accounts for 1.8% of Baby Boomers, compared with 17.7% of the Greatest Generation.


**3. Living Arrangements (Household Support)**


<img width="850" alt="e3_dashboard_livinarrangment" src="https://github.com/user-attachments/assets/3b85cc0e-9a1f-4cb1-a99f-4df00bbd431a" />


Across the state, over a quarter of all older adults live alone (27.4%). Comparing cohorts, this share is substantially higher among the Greatest Generation (46.3%) than among Baby Boomers (23.6%), meaning nearly half of the oldest cohort lives alone. When combining those living alone with those residing in institutional settings or group quarters, the proportion reaches 64.0% among the Greatest Generation, compared with 25.4% among Baby Boomers.

Another interesting finding is that living with adult children is more common among the Greatest Generation (13.3%) than among Baby Boomers (4.4%), while most other living arrangements account for smaller shares among the oldest cohort. This highlights the different household arrangements across generations and the potential role of adult children in providing household support.


### Personal Functional Capacity (P)

This section examines four major types of functional limitations among older adults: **ADL Limitations (Self-Care / Walking)**, **IADL Limitations (Independent Living)**, **Sensory Limitations (Vision / Hearing)**, and **Cognitive Limitations (Memory / Concentration)**. 


 **1. Overall of Functional Limitations**


<img width="850" alt="p1_functional_domains_by_generation" src="https://github.com/user-attachments/assets/fc67a51b-e3a4-4fad-adab-931cc1eebf82" />


Across all three generational cohorts, ADL limitations are the most prevalent functional challenge among older adults in Massachusetts. The share of older adults reporting ADL limitations differs substantially across cohorts: 13.8% among Baby Boomers, 34.1% among the Silent Generation, and 69.3% among the Greatest Generation.

Among the Greatest Generation, the proportions of older adults reporting ADL (69.3%) and IADL limitations (62.6%) both exceed those reporting no difficulties in these areas. In contrast, the vast majority of Baby Boomers and Silent Generation older adults do not report ADL or IADL limitations. Because aging in place depends heavily on maintaining independence in daily self-care and mobility, the remainder of this analysis focuses primarily on ADL limitations and the total number of functional limitations.


> **ADL (Activities of Daily Living)**: Basic self-care tasks essential for daily functioning (e.g., bathing, dressing, and eating).

> **IADL (Instrumental Activities of Daily Living)**: More complex activities associated with independent living (e.g., managing medications, handling finances, preparing meals, and running errands).



 **2. Average Number of Functional Limitations**
 

<img width="850" alt="p3_adl_by_sexngeneration" src="https://github.com/user-attachments/assets/fa0e92f9-bd65-4d4f-8962-76317bfdc389" />

Across Massachusetts, 68.2% of older adults report no functional limitations. Meanwhile, 14.6% report one limitation, and a slightly larger share (17.2%) report two or more limitations.

Comparing the average number of functional limitations by sex, **Baby Boomers** show little difference between women and men (0.37 vs. 0.39, respectively). However, a more noticeable sex gap emerges among the older cohorts. Women report a higher average number of limitations than men in both the **Silent Generation** (1.09 vs. 0.91) and the **Greatest Generation** (2.24 vs. 1.88), with women in the oldest cohort averaging more than two functional limitations.


 **3. ADL Limitations & Sex**


<img width="850" alt="p2_adl_by_sexngeneration" src="https://github.com/user-attachments/assets/5010b6e7-5249-45f5-a1c8-74a305c5d464" />

Among Massachusetts older adults reporting ADL difficulties, women account for nearly two-thirds of the population (62.3%, compared with 37.7% for men). The difference in ADL prevalence between women and men is 13.8 percentage points among Baby Boomers, 32.0 percentage points among the Silent Generation, and 47.4 percentage points among the Greatest Generation.


### Personal Functional Capacity (P) * Environmental Factors (E)

This section examines how the fit between *Personal Functional Capacity (P)* and *Environmental Factors (E)* relates to older adults' ability to remain in their homes and live independently. The analysis focuses on two aspects of environmental press: **Housing Tenure (Residential Stability)** and **Living Arrangements (Household Support)**.


**1. Functional Limitations * Housing Teunre**


<img width="850" alt="pe1_tenure" src="https://github.com/user-attachments/assets/6d88e510-6e2f-4052-afaf-d7738fd59aec" />


Excluding institutional settings and group quarters, renters consistently report higher rates of ADL limitations and a higher average number of functional limitations than homeowners across all three cohorts.

Among **Baby Boomers**, over a quarter of cash renters (27.1%) report ADL limitations, compared with 8.3% of homeowners without a mortgage and 10.0% of those with a mortgage. The difference is more pronounced among the **Silent Generation**, where nearly half of cash renters (44.4%) report ADL limitations. Cash renters are also the only community-dwelling housing group in this cohort to average more than one functional limitation (1.26). A similar pattern is observed among the **Greatest Generation**, where cash renters have the highest ADL prevalence (70.2%) and average number of functional limitations (2.21).


**2. Functional Limitations  * Living Arrangements**


<img width="850" alt="pe2_arrangement" src="https://github.com/user-attachments/assets/95f1e5d5-9edf-453c-baf3-4ad362916108" />


Excluding institutional settings and group quarters, older adults living with an adult child or other relatives consistently show the highest rates of ADL limitations and the highest average number of functional limitations among Baby Boomers and the Silent Generation. This pattern is particularly pronounced among the **Silent Generation**, where 46.7% of those living with an adult child and 49.6% of those living with other relatives report ADL limitations, compared with less than 35% among older adults in other community living arrangements. These are also the only two community-dwelling groups in this cohort to average more than one functional limitation (1.48 and 1.37).

Among the **Greatest Generation**, older adults living with other relatives (81.4%) and siblings (80.7%) have the highest rates of ADL limitations among community-dwelling groups. Those living with siblings also average 2.91 functional limitations, nearly matching the average among institutional and group-quarter residents (2.99).


### Personal Financial Security (F)

This section provides an additional analysis of Personal Financial Security (F), focusing on **low-income** older adults and the support they receive from public programs and family members. While the Federal Poverty Level (FPL) represents the 100% poverty threshold, this analysis uses **200% FPL** to capture a broader population of older adults who may face financial constraints, particularly given Massachusetts' relatively high cost of living. It also examines how low-income status intersects with *Personal Functional Capacity (P)* and *Environmental Factors (E)* to shape aging-in-place conditions.


**1. Public Benefit Coverage & Enrollment**


<img width="850" alt="f1_overview1" src="https://github.com/user-attachments/assets/3479aa41-7f82-4a0c-ac0c-6692bd3f492c" />

Across Massachusetts, the vast majority of older adults in all three cohorts rely on Medicare alone (66.1%–70.7%). The share with no enrollment in Medicare, Medicaid, or SNAP is 7.9% among Baby Boomers, 1.9% among the Silent Generation, and 2.2% among the Greatest Generation.

Dual coverage through Medicare and Medicaid is more common among older cohorts, accounting for 9.8% of Baby Boomers, 14.9% of the Silent Generation, and 24.1% of the Greatest Generation. Interestingly, despite having the highest Medicaid coverage, the Greatest Generation has comparatively lower SNAP participation. The shares with all three forms of coverage (Medicare, Medicaid, and SNAP; Triple-Coverage, 4.7%) and both Medicare and SNAP (2.8%) are lower than those among younger cohorts.


**2. Low-Income & Family Support**


<img width="850" alt="f2_overview2" src="https://github.com/user-attachments/assets/6cb409e3-02db-468f-8a38-0121a1323f1c" />


While fewer than one in five Baby Boomers (19.3%) live in households below 200% of the Federal Poverty Level (FPL), this share is higher among the Silent Generation (28.2%) and reaches nearly one in three among the Greatest Generation (32.8%).

Among older adults living in households below 200% FPL, those whose support income accounts for more than 70% of their personal income and who receive no additional family financial support make up the largest group across all three cohorts. This group represents 48.5% of low-income Baby Boomers, 60.1% of the Silent Generation, and 70.7% of the Greatest Generation.

Meanwhile, among all low-income older adults, regardless of their level of support-income reliance, 37.1% of Baby Boomers and 31.2% of the Silent Generation receive additional family financial support, compared with just 13.9% of the Greatest Generation.


**3. Personal Functional Capacity (P) * Personal Financial Security (F)**


<img width="850" alt="f3_fp" src="https://github.com/user-attachments/assets/83817e19-c157-4f07-911b-78df0a65f17f" />

Among community-dwelling older adults living in households below 200% FPL and relying heavily on support income (more than 70% of personal income), functional limitations are more pronounced than statewide averages among Baby Boomers and the Silent Generation, particularly Baby Boomers.

Among Baby Boomers, 13.8% of the statewide cohort report ADL limitations, compared with 29.4% in the low-income group. The average number of functional limitations is also considerably higher in this group, at 0.75, compared with statewide gender-specific averages of 0.37–0.39.

The difference is smaller in the Silent Generation. While 34.1% of the statewide cohort report ADL limitations, the share reaches 38.7% in the low-income group. The average number of functional limitations is 1.11, slightly above the statewide gender-specific averages of 0.91–1.09.

The pattern shifts in the Greatest Generation. The share reporting ADL limitations is lower in the low-income group (64.4%) than in the statewide cohort (69.3%). The average number of functional limitations, at 1.95, also falls within the statewide gender-specific range of 1.88–2.24. This difference may partly reflect the restriction to community-dwelling older adults, which excludes those in institutional settings, where functional limitations are more common.


**4. Personal Functional Capacity (P) * Environmental Factors (E) * Personal Financial Security (F)**


<img width="850" alt="f4_f*p*e" src="https://github.com/user-attachments/assets/46e3e7fc-f74d-412e-a657-081f50c15d8a" />


Among community-dwelling older adults living in households below 200% FPL, relying heavily on public support income (more than 70% of personal income), and reporting ADL limitations, renters and those living alone make up the largest shares across all three cohorts. However, the patterns differ between housing tenure and living arrangements.

In terms of housing tenure, just over a quarter of Baby Boomers in this group are homeowners, regardless of mortgage status. This share is higher in the Silent and Greatest Generations, reaching 39.3% and 43.6%, respectively. Despite higher homeownership among older cohorts, renters remain the dominant group across all three generations, particularly among Baby Boomers.

Living arrangements show a different pattern. Among Baby Boomers and the Silent Generation, approximately 63% to 66% live alone, while a notable share continue to live with family members or others. The share living alone is considerably higher in the Greatest Generation, reaching 81.5%, while only a small fraction live with family members or others.


## ArcGIS Mapping 

The spatial analysis illustrates the geographic distribution of older adults across Massachusetts, identifies areas with more vulnerable older populations, and examines their housing tenure. It also explores the spatial relationship between older renters living alone with ADL limitations and the occupancy rates of HUD Section 202 Supportive Housing properties.

### Map #1  

<img width="850" alt="argis_map_1" src="https://github.com/user-attachments/assets/5b595b18-85c0-423f-a596-523678461a62" />

The first map illustrates the overall distribution of the population aged 65 and older across Massachusetts. While the number of older adults varies across geographic areas, the map shows that the 65+ population is widely distributed throughout the state, rather than concentrated solely in Suffolk County, which has the state's highest overall population density. Instead, larger concentrations appear in several counties across different parts of the state, including Berkshire, Essex, and Barnstable Counties.


### Map #2

<img width="850" alt="argis_map_2" src="https://github.com/user-attachments/assets/4faaaf73-3a79-4df7-92bf-51ad0d9ee77e" />

The second map compares the spatial distribution of older adults living alone by housing tenure, highlighting whether homeownership or renting is the predominant category across different areas of Massachusetts. The map shows that older adults living alone in owned homes are widely distributed throughout the state and represent the predominant group in most areas. This pattern is particularly pronounced in Franklin, Middlesex, Plymouth, Barnstable, Dukes, and Nantucket Counties, where the share of older adults living alone in owned homes exceeds 70% in several areas. In contrast, older adults living alone in rented homes are the predominant group in Suffolk County and parts of Essex County. The widespread predominance of homeownership across most counties likely reflects the fact that most older adults in Massachusetts are homeowners.


### Map #3


<img width="850" alt="argis_map_3" alt="argis_map_3_updated" src="https://github.com/user-attachments/assets/f7c787b2-e690-460d-93da-399897892fda" />


The third map also compares the spatial distribution of older adults living alone by housing tenure, but focuses specifically on those reporting ADL limitations. Interestingly, the spatial pattern shifts toward renters. Although most older adults in Massachusetts are homeowners, renters aged 65 and older living alone with ADL limitations are the predominant group across many areas of the state, with particularly strong predominance in parts of Hampden, Essex, and Suffolk Counties. Even in areas with lighter yellow shades, renters remain the predominant group, although the strength of their predominance varies geographically. In contrast, areas where homeowners are the predominant group show less widespread and generally weaker predominance than in the previous map. These areas are mainly found in parts of Essex County and the coastal areas of Barnstable, Dukes, and Nantucket Counties. This spatial pattern is consistent with the P × E × F analysis, which found that renters make up the largest share of community-dwelling older adults living in households below 200% FPL, relying heavily on public support income, and reporting ADL limitations across all three generational cohorts.



### Map #4

<img width="850" alt="argis_map_4" src="https://github.com/user-attachments/assets/20ce8af7-0093-4adc-be54-948dafb0a2d6" />


The fourth map presents the spatial distribution of HUD Section 202 Supportive Housing properties, focusing on the relationship between the supply of total units and total assisted units. This analysis builds on the previous map's finding that renters are the predominant group among older adults living alone with ADL limitations. HUD Section 202 is the only federal housing program exclusively designed to provide affordable supportive housing for older adults.

The bivariate color scheme illustrates the relationship between total Section 202 units and total assisted units through nine shades, representing different combinations of supply levels. Dark brown indicates areas with a high supply of both total units and assisted units, while cream represents areas with a low supply of both. Blue shades indicate areas with relatively high total-unit supply but lower assisted-unit supply. In contrast, orange shades represent areas with relatively low total-unit supply but higher assisted-unit supply. The intermediate shades reflect varying combinations of these two dimensions.

The map shows that areas with a high supply of both total units and assisted units (dark brown) are limited to parts of Berkshire, Hampden, Suffolk, and Bristol Counties. In contrast, cream-shaded areas, representing a low supply of both types of units, cover large portions of the state.

The map also reveals contrasting patterns across the state. Orange-shaded areas, found in parts of Middlesex, Essex, and Norfolk Counties, have relatively low total-unit supply but comparatively high assisted-unit supply. In contrast, blue-shaded areas, appearing in parts of Worcester, Middlesex, and Suffolk Counties, as well as the coastal areas of Barnstable, Dukes, and Nantucket Counties, have relatively high total-unit supply but lower assisted-unit supply. These patterns highlight that a larger supply of Section 202 housing does not necessarily correspond to a larger supply of assisted units.


### Map #5


<img width="850" alt="argis_map_5_updated2" src="https://github.com/user-attachments/assets/7456628b-1dc1-4980-ade0-ada11052240e" />

The last map illustrates the geographic distribution of older renters living alone with ADL limitations across Massachusetts. The shaded areas show their share of the older adult population in each area, while the colored dots represent individual HUD Section 202 properties and indicate each property's occupancy rate. Cream-colored dots represent properties with occupancy rates around the statewide average of 85%. Red shades indicate rates above the statewide average, with the darkest red representing approximately 99%, suggesting that these properties are nearly fully occupied. In contrast, green shades indicate rates below the statewide average, with the darkest green representing properties with occupancy rates below 53%.

As shown in the map, this group accounts for less than 2.5% to 5% of the older adult population across most areas in Massachusetts. In parts of Hampden, Worcester, Middlesex, Essex, and Suffolk Counties, the share ranges from over 5% to over 7.5%.

Meanwhile, most Section 202 properties across the state are represented by red-shaded dots, with the majority appearing in the darkest red. This indicates that most properties have occupancy rates close to 99% and are nearly fully occupied. A few light-red and cream-colored dots are also scattered across the state, representing properties with occupancy rates slightly above or around the statewide average.

The spatial pattern also shows that green-shaded dots, indicating below-average occupancy rates, are concentrated mainly in Middlesex and Suffolk Counties, within the Greater Boston metropolitan area. Relatively few green-shaded dots appear in areas with lower shares of older renters living alone with ADL limitations. In areas where this group represents a higher share of the older adult population, only one or two Section 202 properties have below-average occupancy rates.

Overall, the map shows that most Section 202 properties across Massachusetts are nearly fully occupied, while properties with below-average occupancy rates are more concentrated in the Greater Boston metropolitan area.


## Summary 

Across the analysis of three generational cohorts of older adults in Massachusetts, one key finding is that renters tend to experience greater functional vulnerability, as shown in the previous P × E and P × E × F analyses. Comparisons across housing tenure also reveal substantial differences in the prevalence of ADL limitations and the average number of functional limitations between homeowners and renters. These differences are particularly pronounced among Baby Boomers and the Silent Generation, especially within the low-income group that relies heavily on public support income. Nevertheless, older adults experience age-related functional decline regardless of homeownership status, which can reduce their Personal Physical Capabilities (P). However, homeowners may have greater flexibility to modify their living environments (E) to accommodate these changes. By contrast, renters may have less control over their living environments and fewer opportunities to make modifications to meet their changing needs. As a result, they may remain in environments that do not adequately support their needs or eventually need to relocate to more suitable housing.

Household support is another important environmental resource (E), as living with family members may provide assistance with daily activities for older adults experiencing declines in physical capabilities (P), potentially helping them remain in their communities and delay or reduce the need for institutionalization. However, the analysis does not show a substantial difference in ADL prevalence or the average number of functional limitations between older adults living alone and those living with family members among the Baby Boomer and Silent Generation cohorts. Yet, among low-income older adults with ADL limitations, living alone is the predominant arrangement across all three generations. This raises concerns about the potential loss of household support among the oldest old, as well as the challenges faced by older adults living alone with functional limitations in maintaining their independence and aging in place.

From a financial perspective, homeowners may have more options when planning how and where to age in place. For example, a reverse mortgage may allow homeowners to access their home equity to generate additional cash flow, providing greater financial flexibility to support their aging-in-place needs. In contrast, low-income renters who rely heavily on public assistance may have much more limited housing options and depend largely on federally subsidized housing programs. As the analysis of HUD Section 202 properties in Massachusetts shows, most properties have occupancy rates above the statewide average and are nearly fully occupied. Additionally, the number of assisted units may be limited compared with the overall supply of units in Section 202 properties, potentially restricting housing options for low-income older adults with ADL limitations. Project-based Section 8 housing also provides subsidized rental options that can offer low-income older adults greater housing stability and an opportunity to remain in their communities. However, the availability of these housing options may become more limited as existing project-based Section 8 contracts reach expiration and are not renewed.

As older adults experience declines in Personal Physical Capabilities (P), improving their living environments (E) becomes increasingly important to maintaining a good person–environment fit and supporting their ability to age in place. Meanwhile, as the large Baby Boomer generation continues to age, population aging is likely to become an increasingly significant issue not only in Massachusetts but across the nation. In Massachusetts, the majority of Baby Boomers are homeowners, regardless of mortgage status. Providing home modifications and incorporating universal design features will therefore be important to helping them remain safely and independently in their homes. Although only one in five Baby Boomers are renters, they may face additional challenges due to the high occupancy rates of existing subsidized housing properties, the limited availability of assisted units, and potential reductions in affordable housing options. These challenges are particularly important given the substantial size of this generation.
