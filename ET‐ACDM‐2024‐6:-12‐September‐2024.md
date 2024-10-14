## Date and Time

12 September 2024 11:00-12:30 UTC (13:00-14:30 CEST)



## Venue

telecon

## Participants

Markus Fiebig, Jörg Klausen, Debra Kollonige, Judd Welton, Tom Kralidis, Jeannette Wild, Alex Vermeulen, Kaisa Lakkala, Sergi Moreno


## Notes

### 1. Approved minutes from previous meeting

[Minutes ET-ACDM-2024-5](https://github.com/wmo-im/et-acdm/wiki/ET%E2%80%90ACDM%E2%80%902024%E2%80%905:-13%E2%80%90August%E2%80%902024)

### 2. GAW updates from Secretariat 

* GAW’s Chair and Head visited China for the anniversary of Mt. Waliguan station. Plans for better collaboration with Fudan University and CMA.

* Possibility of an ET-ACDM in-person meeting in 2025. Main topic: WDCs data submission information updated in GAWSIS/OSCAR. Linked to a possible project CAMS-GAW.

* [Study Group on Future Data Infrastructure (SG-FIT) Workshop | World Meteorological Organization (wmo.int)](https://community.wmo.int/en/meetings/sg-fit-workshop-2024#:~:text=The%20World%20Meteorological%20Organization%20(WMO)%20is%20organizing%20an)


### 3. Updates about open issues:

Project page created: 

[View 1 · WMO ET-WDC Action Items (github.com)](https://github.com/orgs/wmo-im/projects/59)

WOUDC has started to feed relevant information into the WIS 2.0 topic issue.

**Action: All the WDCs: identify and add topics from your domains, that would be sufficient to start the discussion towards publication**

Any questions, please contact Tom.



### 3. Follow up on GEOMS interoperability 

[Presentation from Ann Mari Fjaeraa](https://wmoomm-my.sharepoint.com/:b:/g/personal/smoreno_wmo_int/EQOx9NAd6GtHjvr9_tXaU_0Bs6rIe7zsKhrQJpbJoXZJ5Q?e=b8i8nf).

TAV – Table Attribute Value file: https://wmoomm-my.sharepoint.com/:x:/g/personal/smoreno_wmo_int/Ec1_QPZ8hLZNriOvVAzzLzIB-nbhcbB-NcRVaTfNzTvBUw?e=ZY0qQ1

cf. for more TAV files (essentially the code lists of GEOMS): [documentation](https://git.nilu.no/geoms/documentation)

cf. for example: [GEOMS-TE-SONDE-002.csv](https://git.nilu.no/geoms/templates/-/blob/master/GEOMS-TE-SONDE-002.csv?ref_type=heads)

https://wmoomm-my.sharepoint.com/:u:/g/personal/smoreno_wmo_int/EYp6ay1GlltHmgoZsqO7P08B_eEM7XhX4dLpp8fOX0N6dA?e=mEXyra


Demonstration:

https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fevdc.esa.int%2Fcampaigns%2Fo3sondes%2F&data=05%7C02%7Csmoreno%40wmo.int%7C8cd1bfb98a2646826a9108dcad4cc236%7Ceaa6be54468740c49827c044bd8e8d3c%7C0%7C0%7C638575792399101492%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=qlWCJ7QI6GJlAdECFYNBrLA%2FHkRtywL6pk%2B%2FG7%2FapYg%3D&reserved=0

Password: O3sonde!

Open question:

**GEOMS is running for a while and could be a model for ozone data, is ET-ACDM going to endorse GEOMS?**

From WOUDC:

GEOMS is the format while Data Center Interoperability (DCIO) deals with interactions and technical exchanges. So far, the SAG O3 and UV has not endorsed GEOMS, so that should be the first step: 1-SAG support, 2-WDC support for input, 3-WDC support for output.
It would need a bit of work on managing outputs of existing data in extended CSV format.

From NASA Larc:

At campaigns with multiple instruments GEOMS format limits one file per instrument. It would be possible to combine some of these files, but not all. This means the user would need to combine files and that could be an issue.
Vocabulary issues exist but still can be mapped.

From WDCA/WDCRG/ACTRIS:

No issues with multiple instruments in one file because that would not abide provenance requirements.
GEOMS works well for the purpose it was created, however GEOMS presents some limitations:
Urban observations requiring additional metadata elements.
Obsolete vocabulary.
GEOMS governed by ESA and GEOMS community.

From GALION:

Governance due to small group of people.
New stations need to be validated in GEOMS.
Vocabulary for instrumentation insufficient and numbering instruments could be an issue.
Confusion about mandatory and optional variables. Issue with misunderstanding between variables and attributes.
Control process not clear, this could be a problem when expanding GEOMS to a wider user community.

From NDACC:

Concerns about governance, however adding new stations taking less than 24 hours.
Mandatory variables due to uniformity and to force PIs to add error bars.
NDACC instrument working groups collaborate closely and agree upon the required and optional variables.

From SHADOZ: 

GEOMS supported unification of variables, and addition of uncertainty. Data is usually offered in both GEOMS and SHADOZ format.

Conclusions:

At the moment there is no quorum in ET-ACDM to endorse GEOMS as an exchange format.
GEOMS governance not established, there is a group of people (up to 10) meeting regularly and dealing with current issues, but no formal membership/organigram.

**Action: Jeannette to contact Ann Mari and enquire for GEOMS ‘Control processes’ and ‘Management Team’.**



[Presentation from Ann Mari Fjaeraa](https://wmoomm-my.sharepoint.com/:b:/g/personal/smoreno_wmo_int/EQOx9NAd6GtHjvr9_tXaU_0Bs6rIe7zsKhrQJpbJoXZJ5Q?e=b8i8nf).

TAV – Table Attribute Value file: https://wmoomm-my.sharepoint.com/:x:/g/personal/smoreno_wmo_int/Ec1_QPZ8hLZNriOvVAzzLzIB-nbhcbB-NcRVaTfNzTvBUw?e=ZY0qQ1

cf. for more TAV files (essentially the code lists of GEOMS): [documentation](https://git.nilu.no/geoms/documentation)

cf. for example: [GEOMS-TE-SONDE-002.csv](https://git.nilu.no/geoms/templates/-/blob/master/GEOMS-TE-SONDE-002.csv?ref_type=heads)

https://wmoomm-my.sharepoint.com/:u:/g/personal/smoreno_wmo_int/EYp6ay1GlltHmgoZsqO7P08B_eEM7XhX4dLpp8fOX0N6dA?e=mEXyra


Demonstration:

https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fevdc.esa.int%2Fcampaigns%2Fo3sondes%2F&data=05%7C02%7Csmoreno%40wmo.int%7C8cd1bfb98a2646826a9108dcad4cc236%7Ceaa6be54468740c49827c044bd8e8d3c%7C0%7C0%7C638575792399101492%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=qlWCJ7QI6GJlAdECFYNBrLA%2FHkRtywL6pk%2B%2FG7%2FapYg%3D&reserved=0

Password: O3sonde!


### 4. AOB, topics for the next meeting (10')
