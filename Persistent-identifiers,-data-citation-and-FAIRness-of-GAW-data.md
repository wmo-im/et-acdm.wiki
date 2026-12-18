**Authors:** WMO Expert Team on Atmospheric Composition Data Management (ET-ACDM)  
**Status:** Draft for consideration and approval by ET-ACDM, then for consideration by the Environmental Pollution and Atmospheric Chemistry Scientific Steering Committee (EPAC SSC)  
**Last Update:** 23 Sep 2026

Comments should be posted in https://github.com/wmo-im/et-acdm/issues/12

## Background

The value of Global Atmosphere Watch (GAW) observations extends far beyond their initial acquisition and use. Long-term atmospheric composition records are repeatedly extended, reprocessed, combined across stations and networks, used in assessments and models, and cited in scientific publications. The ability to identify precisely which data were used, to locate them again, and to give appropriate credit to their originators and custodians is therefore an essential part of responsible scientific data management.

The FAIR Guiding Principles describe data and other digital research objects as **Findable, Accessible, Interoperable and Reusable**. They require, among other things, globally unique and persistent identifiers, rich and searchable metadata, standardized access protocols, qualified links between related resources, clear data-use licences, provenance and use of relevant community standards. Importantly, FAIR is deliberately technology-neutral: the principles precede implementation choices and do not prescribe a particular repository architecture or technical solution. FAIR also does not imply that all data must be anonymously accessible; authentication and authorization are explicitly permitted where necessary.

The ET-ACDM wiki page [[F.A.I.R.ness]] has documented relevant approaches, including PIDs for data, instruments, organizations and individuals and the use of tools such as F-UJI and FAIR Implementation Profiles. [Issue #12](https://github.com/wmo-im/et-acdm/issues/12) in the ET-ACDM repository, opened in June 2020 and currently marked *In progress*, asks all WDCs and contributing networks to provide information on their DOI/PID structures, who mints the identifiers and, where they are not implemented, the relevant considerations and plans.

Persistent identification is closely related to, but distinct from, open access and licensing. ET-ACDM previously proposed **CC BY 4.0** for GAW data hosted by GAW WDCs; that proposal is recorded as approved by EPAC SSC on 5 July 2022. The relationship between licensing and the WMO Unified Data Policy nevertheless needs to be handled carefully. The Unified Data Policy classifies atmospheric-composition observations in the six GAW focal areas as core data, while also classifying otherwise-core data as recommended where the originator is bound to policies requiring licences. The 2022 ET-ACDM licensing page itself records that questions about compatibility between licensing and the WMO Unified Data Policy remained to be clarified.

## Motivation

Persistent identifiers address several practical needs of GAW.

First, they make atmospheric composition datasets **citable scientific objects**. A publication should be able to refer to a stable identifier rather than to a transient download URL. For DataCite DOIs, the DOI is required to resolve to a publicly available landing page; the underlying data themselves need not necessarily be public, but the metadata must remain available.

Second, PIDs contribute to **scientific reproducibility**. Atmospheric composition datasets may be continuously extended as new observations arrive and subsequently reprocessed when calibration information, retrieval algorithms or quality-control procedures change. DataCite explicitly recognizes continuously updated datasets as a special citation case and supports citation of a particular slice or snapshot, or citation of a continuously updated dataset together with an access date and time.

Third, PIDs improve **credit and attribution**. A persistent landing page can identify creators, contributors, the responsible data centre, the applicable licence and the recommended citation. This supports durable attribution even if the physical location or access mechanism of the data changes.

Finally, PIDs facilitate **machine-to-machine integration**. Dataset identifiers can be related to identifiers for other relevant entities: WIGOS Station Identifiers for observing facilities, organizational PIDs such as ROR, researcher identifiers such as ORCID and, where implemented, instrument PIDs. WIGOS Station Identifiers are used to register observing stations and platforms in OSCAR/Surface and to associate them with their WIGOS metadata.

The objective should therefore not be to mint DOIs simply to satisfy a FAIR checklist. The objective is to establish stable, machine-actionable and scientifically meaningful identities for GAW data resources.

## Current practice in the community

GAW WDCs and related observing networks already use persistent identifiers to different degrees and at different levels of granularity. The publicly documented practices do not support a single universal model.

| Data centre / network | Publicly verifiable practice |
| --- | --- |
| **WOUDC** | WOUDC assigns DOIs both to broad categories such as Ozone and UV Radiation and to specific dataset classes such as Total Ozone – Daily Observations, Total Ozone – Hourly Observations, Ozonesonde and Lidar. Individual dataset pages show continuing temporal coverage under the same DOI; for example, Total Ozone – Daily Observations uses DOI `10.14287/10000004` and currently extends into 2026. |
| **WDCA / WDCRG through EBAS** | EBAS manages measurement datasets at relatively fine granularity and supports DOI-citable products. Public examples include station-specific products with station, instrument, component, revision and version metadata. EBAS states that measurement datasets are regularly updated, mainly by adding new years, while secondary datasets normally remain fixed; current landing pages can also explicitly identify a newer version. |
| **ICOS** | ICOS uses persistent identifiers and DOIs for data objects. Its current data licence explains that a PID or DOI resolves to a landing page from which metadata, citation and data access are provided. |
| **NDACC** | NDACC requires PIs to follow Instrument Working Group guidance concerning DOI creation and licences. Its protocol requires applicable DOIs and all data versions to be documented, makes multiple HDF versions publicly available, and states that version definitions are established at Instrument Working Group level. |
| **EUBREWNET** | Station-level EUBREWNET dataset DOIs are publicly registered; for example, the Sodankylä ozone product has DOI `10.48801/eubrewnet.sodankyla`. Public material located for this review did not establish a general EUBREWNET DOI-versioning rule. |
| **AGAGE** | AGAGE assigns one DOI to each roughly six-month network-wide release (e.g., 10.60718/j7yv-mk05), with granularity determined by the science team based on the nature of the dataset and user interactions. Each DOI landing page summarizes the release, identifies changes from the previous version, links to detailed processing information, and provides a citation statement. |
| **SHADOZ** | SHADOZ assigns one DOI to each version of data processing and for each SHADOZ station. Each DOI landing page identifies the personnel, basic metadata, and provides a citation statement. |
| **WDCGG** | WDCGG assigns two types of DOIs: for individual datasets and for yearly fixed datasets. For individual datasets, a unique DOI is assigned for each combination of gas species, station and contributor, upon the contributors' request, unless the dataset already has the original DOI. The dataset retains the same DOI as new observation data are added over time. In contrast, a yearly fixed dataset for each gas species, compiling all registered data, is assigned a unique DOI each year. |

ET-ACDM correspondence additionally reports operational conventions at these centres, including distinctions between continuously extending datasets and reprocessed datasets. Those reports are valuable input to the proposed profile, but where they are not supported by public policy or technical documentation they should be treated as **reported community practice to be confirmed by the respective data centre**, rather than as an externally verified rule.

These differences do not in themselves imply different levels of FAIRness. FAIR F1 requires globally unique and persistent identifiers but does not prescribe the granularity of the identified object. A network-wide dataset and an individual station/instrument product can therefore both be legitimate citable resources, provided their identity and scope are unambiguous and stable.

The more important requirement is that the **meaning and scope of the identified object are explicit** and that relationships between related objects are machine-readable.

## Proposed approach

ET-ACDM proposes a common GAW **PID and data citation framework**, rather than a single prescribed PID implementation.

Every GAW WDC or contributing network should identify the data resources that it considers independently citable. Each such resource should have a globally unique persistent identifier and a persistent landing page containing sufficient metadata to understand its scope, provenance, temporal and spatial coverage, responsible organizations, applicable licence, processing status and version where relevant.

A useful distinction should be made between **continuation** and **revision**. DataCite recommends retaining the same DOI for minor content changes while updating its metadata and recommends a new DOI for major versions. DataCite leaves the distinction between major and minor changes to the responsible data steward. For GAW, routine addition of observations to an explicitly continuing time series would normally constitute continuation rather than creation of a scientifically different resource. Scientifically significant reprocessing should be explicitly versioned and, where appropriate, receive a new PID.

For DOI-based datasets, relationships between versions can use the DataCite `RelatedIdentifier` relation types. `IsNewVersionOf` / `IsPreviousVersionOf` describe successive editions, while `HasVersion` / `IsVersionOf` can relate a canonical resource to specific versions.

The same scientific resource may sometimes be available through more than one data centre. Duplicate PID creation should be avoided where a canonical DOI already exists: DataCite policy states that an identical version of content should not be assigned another DOI if the same content has already been published elsewhere with a DOI. Where independently managed persistent identifiers for genuinely identical resources already exist, DataCite provides `IsIdenticalTo` specifically for separate instances of the same resource. Resources that differ through reprocessing, selection or derivation should instead use the appropriate version, part/whole or derivation relationship.

### Relationship to WIGOS metadata and WIS2

Dataset citation metadata should complement, rather than reproduce, WIGOS observing-system metadata.

Operational WIGOS station metadata are currently represented using the existing WIGOS Metadata Representation, commonly referred to as **WMDR1.0**, and maintained through systems including OSCAR/Surface. The WMO repository explicitly describes WMDR2 as a development model that is still work in progress and has not yet been widely reviewed. The proposed profile is therefore forward-looking with respect to WMDR2: it should remain compatible with the emerging WMDR2 model without implying that WMDR2 is already the operational representation.

WIS2 provides a separate **dataset-discovery and data-exchange layer**. WCMP2 is the WIS2 discovery metadata standard, and WCMP2 records are published to the WIS2 Global Discovery Catalogue. The stable WCMP2 2.3.0 specification defines a dataset as the primary metadata granularity and describes it as a collection of data granules.

WCMP2 already provides the mechanisms needed to expose a scientific PID: `properties.externalIds` is intended for persistent identifiers such as DOI, Handle or ARK, and `rel="cite-as"` may be used for an online citation. WCMP2 itself currently says that persistent identifiers **SHOULD** be provided in `externalIds` and that a `cite-as` link **MAY** be provided; a GAW implementation profile may deliberately strengthen these to community-level requirements.

WCMP2 also defines `station` and `stations` link relations for linking a dataset to one or several stations. This provides a concrete mechanism for connecting WIS2 dataset discovery metadata with the corresponding observing facilities and WIGOS metadata.

The intended architecture is therefore:

`WIGOS observing-system metadata / OSCAR ←→ citable dataset PID ←→ WCMP2 / WIS2 discovery ←→ data`

rather than duplication of detailed station, instrument and observing-procedure metadata in every PID record.

## Remaining gaps

The community has made substantial progress, but several elements still need agreement before GAW can claim a coherent implementation across its data infrastructure.

A common interpretation is needed of what constitutes a citable dataset and what constitutes a scientifically significant new version. Each WDC should document its PID granularity and versioning rules so that users can understand precisely what an identifier represents.

A minimum metadata profile for a GAW citable dataset is also needed. This should specify what is required for discovery, citation, provenance, attribution, licensing and linking to WIGOS metadata, without recreating the detailed observing-system metadata maintained in OSCAR/WIGOS.

The relationship between multiple holdings of the same scientific data also needs an agreed convention: reuse of a canonical PID should be preferred for identical resources, while separate identifiers should explicitly declare their relationship.

The division of responsibility between WIGOS metadata and WCMP2 should likewise be made explicit. WIGOS metadata describe the observing facility and observing context; WCMP2 describes a dataset offered for discovery through WIS2 and may link to one or several observing stations. A WCMP2 dataset therefore need not correspond one-to-one with an individual WIGOS observation series.

The interaction between the EPAC SSC-approved CC BY 4.0 recommendation and the current WMO Unified Data Policy should be clarified as part of implementation. WIS2 distinguishes `core` and `recommended` data according to the Unified Data Policy, while the licence expresses reuse conditions; these concepts should not be conflated.

Finally, FAIR implementation itself is incremental. The original FAIR paper explicitly allows the principles to be implemented progressively, and a FAIR Implementation Profile is intended to record the concrete implementation choices adopted by a community of practice. ET-ACDM can therefore use representative datasets from each WDC to establish a baseline, supported by tools such as F-UJI, without treating an automated FAIR score as a binary certification of compliance. F-UJI is an automated assessment tool based on FAIR object metrics, not a formal certification scheme for GAW data centres.

## Recommendation to EPAC SSC

ET-ACDM recommends that **EPAC SSC endorse the establishment of a common GAW framework for persistent identification and citation of atmospheric composition datasets**, based on the FAIR Guiding Principles and compatible with the different architectures of the GAW World Data Centres and contributing networks.

The framework would establish the following common expectations:

1. GAW WDCs and contributing networks identify their independently citable datasets using globally unique and persistent identifiers such as DOIs or appropriate Handle-based PIDs, with persistent human- and machine-readable landing pages.
2. Each centre documents what its PID identifies and how dataset continuation, correction, versioning and reprocessing are handled.
3. Routine extension of an explicitly continuing observational record does not by itself require a new PID, while scientifically significant reprocessing should produce an explicitly identifiable version and, where appropriate, a new PID linked to previous versions.
4. Existing canonical PIDs are reused for identical resources where practicable; multiple PIDs for related resources are connected using appropriate machine-readable relations.
5. Dataset metadata provide sufficient information for discovery, citation, provenance and attribution and include relevant WIGOS Station Identifiers and links to WIGOS metadata where applicable.
6. Citation guidance is provided by every WDC in both human- and machine-readable form, giving appropriate credit to data originators, observing networks and data centres.
7. Licensing information is explicit and machine-readable, building on the EPAC SSC decision concerning CC BY 4.0 while respecting the applicable WMO Unified Data Policy and any legal or institutional constraints.
8. Metadata and PID landing pages remain persistent where datasets are superseded or access conditions change.
9. For datasets published through WIS2, the scientific PID is exposed through WCMP2 and the corresponding WCMP2 record is discoverable through the WIS2 Global Discovery Catalogue.
10. WIGOS observing-system metadata, currently maintained through systems including OSCAR/Surface and potentially represented through WMDR2 as that representation matures, are linked to citable datasets rather than unnecessarily duplicated in dataset-level metadata.

EPAC SSC is further invited to **task ET-ACDM with developing a concise GAW PID and FAIR Implementation Profile**, in consultation with the WDCs and contributing networks. This profile should define the common minimum requirements and recommended metadata relationships while allowing individual data centres to retain PID granularity and technical implementations appropriate to their holdings.

Such an approach would turn the existing diversity in the GAW community from a perceived inconsistency into an interoperable federation: different data centres may define citable resources at different granularity, but users and machines should be able to determine what an identifier represents, how it relates to observing-system metadata and other versions or copies, how the data can be accessed and reused, and how the organizations and people responsible for producing and preserving the observations should be credited.

## References and related material

- Wilkinson, M. D. et al. (2016): [*The FAIR Guiding Principles for scientific data management and stewardship*](https://doi.org/10.1038/sdata.2016.18). Scientific Data 3, 160018.
- DataCite Metadata Working Group (2026): [*DataCite Metadata Schema Documentation for the Publication and Citation of Research Data and Other Research Outputs*, Version 4.7](https://doi.org/10.14454/qdd3-ps68).
- DataCite: [*Versioning*](https://support.datacite.org/docs/versioning).
- WMO: [*WMO Core Metadata Profile (WCMP) Version 2*, Version 2.3.0, 15 June 2026, STABLE](https://wmo-im.github.io/wcmp2/standard/wcmp2-STABLE.html).
- WMO: [*WIS2 Topic Hierarchy*, Version 1.3.0, 15 June 2026, STABLE](https://wmo-im.github.io/wis2-topic-hierarchy/standard/wis2-topic-hierarchy-STABLE.html).
- WMO: [*Guide to the WMO Information System, Volume II – WIS 2.0*](https://wmo-im.github.io/wis2-guide/guide/wis2-guide-APPROVED.html).
- WMO: *WMO Unified Policy for the International Exchange of Earth System Data*, Resolution 1 (Cg-Ext(2021)).
- ET-ACDM: [[F.A.I.R.ness]].
- ET-ACDM: [[CC BY 4.0 as licence for GAW data hosted by GAW WDCs]].
- ET-ACDM Issue #12: [*AI2020-1: Create DOIs/PIDs status and plans document*](https://github.com/wmo-im/et-acdm/issues/12).
