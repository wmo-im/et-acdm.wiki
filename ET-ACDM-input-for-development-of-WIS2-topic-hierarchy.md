According to https://github.com/wmo-im/wis2-topic-hierarchy, 

Domain-specific topic subcategory levels (level 9 and beyond): topic structure proposed by domain experts and user communities. Note that the number of levels in this part may vary according to the requirements of various domains.

Currently, level 9 for [atmospheric composition](https://github.com/wmo-im/wis2-topic-hierarchy/blob/main/topic-hierarchy/atmospheric-composition.csv) contains 4 elements. ET-ACDM is not sure that these entries make the most sense. Observations should first be classified by types of variables before they are classified according to source of the observation. The [classification used by GAW](https://meetings.wmo.int/EC-76/_layouts/15/WopiFrame.aspx?sourcedoc=/EC-76/InformationDocuments/EC-76-INF03-3(2)-GAW-SCIENCE-AND-IMPLEMENTATION-PLAN-2024-2027_en.docx&action=default) provides some guidance. So, the following is suggested:

level 9
   - observations
   - analysis-prediction [to be further discussed]
   - advisories-warnings [to be further discussed] 

level 9:observations should have children (level 10)
   - greenhouse gases
   - aerosols
   - reactive gases
   - total atmospheric deposition
   - ozone & UV radiation

Tom K Note: we should update AC [level 9](https://github.com/wmo-im/wis2-topic-hierarchy/blob/main/topic-hierarchy/atmospheric-composition.csv) and below as we wish.

Issues:
* [https://github.com/wmo-im/et-acdm/issues/20](https://github.com/wmo-im/et-acdm/issues/20)

Alex V Note: I would like to propose the following Level 10 children for level 9:observations:
 - atmospheric constituents (breaking down in gases and aerosol particles, either troposphere or stratosphere, including stable isotope ratios, O2/N2, COS etc)
 - vertical exchange of surface fluxes (including atmospheric deposition, but can be also O3, NO2, CO2, CH4 etc fluxes, from land or water surfaces)
 - energy fluxes to/from the surface (including UV, Short/Longwave incoming and outgoing etc, Sensible heat and latent heat, soil heat flux, SIF)


