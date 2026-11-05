**Status:** Draft  
**Maintainer:** WMO Expert Team on Atmospheric Composition Data Management (ET-ACDM)  
**Last Update:** 23 Sep 2026

Comments should be posted in https://github.com/wmo-im/et-acdm/issues/12

## 1. Purpose and scope

This profile defines a minimum set of implementation practices for making GAW observational datasets Findable, Accessible, Interoperable and Reusable.

A FAIR Implementation Profile is a collection of implementation choices made by a community of practice for the FAIR Principles. It is therefore appropriate for GAW to specify a small set of community conventions while reusing existing WMO, DataCite and other established standards.

The profile applies to GAW World Data Centres (WDCs) and contributing data centres and networks that publish or curate atmospheric composition datasets.

It does **not** prescribe:

- the granularity at which a data centre defines a citable dataset;
- one particular PID technology where a suitable globally persistent identifier already exists;
- a common internal data format or repository architecture;
- a requirement that every physical copy of the same data receive a separate PID; or
- duplication of observing-system metadata already maintained under WIGOS.

Instead, it defines the minimum information and relationships required to make a GAW dataset persistently identifiable, citable, discoverable through WMO infrastructure and linked to its observing context.

In this profile, **MUST**, **SHOULD** and **MAY** express the proposed GAW community requirements. They do not imply that the same requirement level already exists in the underlying WMO or DataCite specification unless explicitly stated.

## 2. Information architecture

The profile distinguishes four related functions.

### 2.1 Observing-system metadata

WIGOS metadata describe observing facilities and their observing context. The WIGOS Station Identifier (WSI) is used to register an observing station or platform in OSCAR/Surface and associate it with WIGOS metadata.

The **current** WIGOS Metadata Representation is WMDR1.0. WMO's WMDR repository explicitly describes WMDR2 as a development model that has not yet been widely reviewed and remains work in progress. This profile therefore refers generically to **WIGOS metadata** where an operational requirement is intended and to **WMDR2** only when discussing the emerging future representation.

### 2.2 Citable scientific dataset

A WDC or contributing network defines a scientific data resource that can be cited independently and assigns or reuses an appropriate globally persistent identifier such as a DOI or Handle.

The dataset PID identifies the **citable scientific resource**, not the station itself.

### 2.3 WIS2 discovery metadata

WIS2 uses the WMO Core Metadata Profile 2 (WCMP2) for dataset discovery through the Global Discovery Catalogue. WCMP2 Version 2.3.0 is a stable WMO specification dated 15 June 2026.

WCMP2 defines a dataset as its primary metadata granularity and describes such a dataset as a collection of data granules. A WCMP2 dataset may link to one station using `rel="station"` or to multiple stations using `rel="stations"`. Consequently, a WCMP2 dataset need not correspond one-to-one with an individual observing facility or an individual WIGOS observation series.

### 2.4 Data notification and distribution

WIS2 uses the WIS2 Topic Hierarchy (WTH) for publication and subscription to notifications and the WIS2 Notification Message (WNM) for notifications concerning metadata and dataset granules. The WIS2 Guide summarizes the respective granularities as WCMP2 = datasets, WTH = dataset granules, and WNM = dataset metadata and dataset granules.

The conceptual relationship is therefore:

`WIGOS metadata / OSCAR ←→ citable dataset [PID] ←→ WCMP2 / Global Discovery Catalogue ←→ WIS2 notifications and data access`

These mechanisms have distinct functions:

- the **WSI** identifies the observing facility;
- the **scientific PID** identifies the citable dataset;
- the **WCMP2 `id`** identifies the WIS2 discovery record/dataset within the Global Discovery Catalogue;
- the **WIS2 topic** provides the publication/subscription route for notifications.

WCMP2 requires its `id` to follow the notation:

`urn:wmo:md:{centre_id}:{local_identifier}`

where the local identifier is defined by the data publisher.

A WIS2 topic is **not** a dataset PID or a scientific classification identifier. WMO guidance explicitly states that the topic hierarchy is not a knowledge-organization system; if data could fit more than one topic, the most appropriate topic is selected, and each WIS2 dataset maps to one and only one topic.

## 3. Minimum implementation profile

| Area | Proposed GAW requirement | Requirement |
| --- | --- | --- |
| Persistent identification | Each independently citable dataset has a globally unique and persistent identifier such as a DOI or Handle. | **MUST** |
| PID resolution | The PID resolves to persistent human-readable metadata and, where supported by the PID infrastructure, machine-readable metadata. | **MUST** |
| Citation | A recommended citation for the identified resource is provided. | **MUST** |
| Dataset scope | The metadata make explicit what scientific resource the PID identifies. | **MUST** |
| Dataset metadata | Metadata describe scope, provenance, temporal/spatial coverage, observed quantities, processing state and version where relevant. | **MUST** |
| WIGOS linkage | Station-based datasets identify the relevant observing facility/facilities by WSI and link to corresponding WIGOS metadata where practicable. | **MUST where applicable** |
| WIS2 discovery | Where a dataset is published through WIS2, a conformant WCMP2 record is published to the Global Discovery Catalogue. | **MUST where WIS2 is used** |
| PID in WCMP2 | The scientific PID is provided in WCMP2 `properties.externalIds`. | **MUST under this profile where a PID exists** |
| Citation in WCMP2 | An online citation is exposed using `rel="cite-as"` where supported. | **SHOULD** |
| WIS2 Topic Hierarchy | WIS2 data notifications use an authorized topic appropriate to the dataset. | **MUST where WIS2 is used** |
| Data access | Metadata provide machine-actionable access information through HTTPS, an API, WIS2 or another documented mechanism. | **MUST** |
| Versioning | Continuation and scientifically significant revision are distinguished according to a documented policy. | **MUST** |
| Licence / terms of use | Applicable rights, licence or use conditions are explicit and machine-readable where possible. | **MUST** |
| Persistence | PID metadata remain available if the dataset is superseded, withdrawn or access conditions change. | **MUST** |
| Controlled vocabularies | WMO and other agreed community vocabularies are used where applicable. | **MUST** |

The requirement for `properties.externalIds` is intentionally stronger than WCMP2 itself. WCMP2 2.3.0 makes `externalIds` optional and **recommends** that a WCMP record provide persistent identifier references there; it **permits** an online PID citation through `rel="cite-as"`. The stronger requirement above is therefore a proposed GAW profile choice, not a statement about WCMP2 conformance.

## 4. Relationship to WIS2

WIS2 provides WMO-wide mechanisms for discovery, notification, subscription and exchange. WMO describes WIS2 as the data-sharing framework for WMO domains and disciplines and as supporting the WMO Unified Data Policy.

For GAW datasets made available through WIS2:

- **WCMP2** describes the dataset and enables discovery through the Global Discovery Catalogue;
- the **WIS2 Topic Hierarchy** provides the topic used for publication and subscription to notifications;
- **WIS2 Notification Messages** advertise metadata or individual dataset granules;
- the WIS2 Node or another responsible data service makes the actual data available.

The scientific PID and WCMP2 `id` serve complementary purposes and do not need to be identical. WCMP2 explicitly defines `properties.externalIds` for persistent identifiers such as DOI, Handle and ARK.

### WIS2 topic assignment

The current stable WIS2 Topic Hierarchy is Version 1.3.0, dated 15 June 2026. Its first seven levels include channel, version, system, centre ID, notification type, data policy and Earth-system discipline; `atmospheric-composition` is one of the defined Earth-system disciplines. Sub-discipline topics from level 8 onwards are proposed by domain experts and user communities and coordinated by WMO.

The current WMO Codes Registry contains the stable branch:

`atmospheric-composition/observations`

with:

- `aerosol-particles-and-clouds`
- `atmospheric-processes-and-kinetics`
- `emissions`
- `gases`
- `radiation-latent-heat`
- `surface-flux-densities`

The `gases` branch currently contains:

- `greenhouse-gases`
- `ozone`
- `reactive-gases`

A valid example for an ozone-observation data topic is therefore:

`origin/a/wis2/{centre-id}/data/{data-policy}/atmospheric-composition/observations/gases/ozone`

This is not merely hypothetical: WOUDC currently advertises its Total Ozone – Daily Observations notifications on:

`origin/a/wis2/org-woudc/data/core/atmospheric-composition/observations/gases/ozone`

WIS2 data SHOULD be published to an appropriate leaf topic. The WTH specification permits publication under a discipline's `experimental` branch where an appropriate approved subtopic does not yet exist; domain communities may extend the experimental branch while a stable topic is being developed.

The Topic Hierarchy is a routing mechanism, not a substitute for richer scientific classification in discovery or observing-system metadata. WMO guidance explicitly requires one topic per WIS2 dataset even where the data have relevance to more than one discipline or concept.

### WMO data policy and licence are separate concepts

Level 6 of the WIS2 Topic Hierarchy contains the WMO Unified Data Policy classification `core` or `recommended`. For atmospheric composition, Resolution 1 (Cg-Ext(2021)) identifies observations in the six GAW focal areas — ozone, greenhouse gases, reactive gases, aerosols, UV radiation and total atmospheric deposition — as core observational data. It also places data otherwise listed as core under `recommended` where their originators are bound to policies requiring data licences.

This classification MUST NOT be treated as equivalent to the dataset's copyright licence or reuse terms. The ET-ACDM recommendation concerning CC BY 4.0 was approved by EPAC SSC in 2022, but the ET-ACDM record itself notes unresolved questions about compatibility with the WMO Unified Data Policy. The implementation profile should therefore require explicit licence/use information while leaving final classification and legal interpretation to the applicable WMO and institutional policy.

## 5. Minimum dataset metadata

The PID landing page and machine-readable dataset metadata MUST provide, directly or through qualified links:

| Element | Requirement |
| --- | --- |
| Dataset PID | **MUST** |
| Dataset title | **MUST** |
| Definition/scope of the identified resource | **MUST** |
| Creator / data originator | **MUST** |
| Publisher / responsible data centre | **MUST** |
| Temporal coverage | **MUST** |
| Spatial coverage | **MUST where applicable** |
| Observed property/properties | **MUST** |
| WSI(s) | **MUST where applicable** |
| Link(s) to WIGOS observing metadata | **SHOULD; MUST where technically supported by the GAW implementation** |
| Processing level or product description | **MUST** |
| Version | **MUST where versioned** |
| Licence / terms of use | **MUST** |
| Data access link/service | **MUST** |
| Recommended citation | **MUST** |
| Related dataset/version PIDs | **MUST where applicable** |
| Provenance | **MUST** |
| WCMP2 record identifier | **MUST where published through WIS2** |
| WIS2 topic | **MUST where notifications are published through WIS2** |

Detailed information already maintained authoritatively in WIGOS metadata — for example observing-facility identity and detailed observing-system context — SHOULD normally be referenced rather than independently maintained in multiple dataset records.

WCMP2 provides `station` and `stations` link relations specifically for relating a dataset to one or more stations. These should be considered when defining the machine-actionable linkage between WCMP2 dataset records and WIGOS/OSCAR resources.

## 6. Dataset granularity and versioning

The profile does not prescribe a single definition of a GAW citable dataset.

A PID MAY identify, for example:

- a network-wide scientific dataset;
- a station/instrument data stream;
- a station/observed-property data series;
- a defined processing product; or
- a fixed release or snapshot.

The responsible data centre MUST document what its PID identifies, and the scientific scope associated with that PID MUST remain sufficiently stable for citations to remain meaningful.

For dynamic datasets, continued addition of observations does **not necessarily require a new DOI**. DataCite explicitly supports citation of continuously updated datasets and recommends that minor updates retain the same DOI with updated metadata. Major content changes should receive a new DOI. The responsible data steward determines what constitutes a major versus minor change.

For GAW, the default profile convention is therefore:

**continuation** — additional observations added within the previously defined scope of an ongoing dataset: retain the PID;

**minor correction** — changes that do not materially alter the scientific interpretation: normally retain the PID and update metadata/version information;

**major scientific revision or reprocessing** — create an explicitly identifiable new version and, where appropriate, a new PID.

For DOI-based resources using DataCite metadata, version relationships SHOULD use DataCite `RelatedIdentifier` relation types:

- `IsNewVersionOf` / `IsPreviousVersionOf` for successive editions;
- `HasVersion` / `IsVersionOf` where a canonical PID represents multiple version-specific resources.

These relation types and meanings are defined in DataCite Metadata Schema 4.7 and its versioning guidance.

WIS2 topic assignment SHOULD normally remain stable between versions where the scientific nature of the dataset remains within the same WTH category.

## 7. Identical data held by more than one data centre

The existence of multiple physical or institutional holdings does not by itself justify multiple scientific PIDs.

Where an identical dataset already has a DOI, participating data centres SHOULD reuse that DOI rather than mint another DOI solely because the data are mirrored at another location. This follows DataCite's registration policy, which states that a DOI should not be assigned to an identical version of content already published elsewhere with a DOI.

Where separate PIDs already exist for genuinely identical instances, those identifiers SHOULD be connected where the metadata scheme supports this. DataCite defines `IsIdenticalTo` as the relation to use when there is a need to register separate instances of the same resource.

`IsIdenticalTo` MUST NOT be used where one data centre has reprocessed, subsetted, aggregated or otherwise scientifically changed the resource. Such cases should use an appropriate version, part/whole or derivation relationship.

This approach permits multiple access locations while retaining an unambiguous scientific citation identity.

## 8. Link to WIGOS metadata

The citable dataset record and the corresponding WIGOS metadata serve complementary purposes.

WIGOS metadata provide the observing context: observing facility, station identity and the metadata necessary to understand the observing system. OSCAR/Surface is currently the operational system in which Members register stations using WSIs and maintain their WIGOS metadata.

WMDR1.0 remains the current WIGOS Metadata Representation, while WMDR2 is under development. The profile SHOULD therefore define its linkage semantically — to the relevant WIGOS resource identified by WSI — without making operational conformance dependent on an unfinished WMDR2 representation.

WCMP2 operates at dataset granularity. It explicitly supports links to one or multiple stations and gives examples of datasets containing observations from many stations. Therefore:

`one WIGOS station ↔ many citable datasets`

and

`one WCMP2 dataset ↔ one or many WIGOS stations`

are both legitimate arrangements.

The desired relationship is:

`WIGOS observing system ←→ citable scientific dataset ←→ WIS2 discovery/distribution`

This allows a user or machine to navigate from data to the observing context that produced them and, conversely, from an observing facility towards available data resources.

## 9. Machine actionability

Dataset metadata MUST be machine-readable.

For a dataset represented in WIS2, WCMP2 SHOULD be the WMO discovery representation. WCMP2 requires its own `urn:wmo:md:...` identifier and provides `properties.externalIds` for external persistent identifiers. Under this GAW profile, the scientific dataset PID MUST be included in `externalIds`.

A recommended citation SHOULD additionally be exposed through a WCMP2 `cite-as` link. WCMP2 explicitly supports this relationship and includes a GAW/WOUDC DOI citation as its example.

For data distributed through WIS2, WCMP2 can expose the appropriate MQTT subscription channel in a link object. The WCMP2 specification also supports client-side filters such as `wigos_station_identifier` when one topic carries granules from several stations.

Controlled concepts SHOULD be represented using persistent identifiers or URIs where suitable WMO or other agreed community vocabularies exist.

## 10. Citation

Each WDC MUST provide a recommended citation for an identified dataset.

At minimum, it SHOULD make clear:

**Creator/data originator — publication or reference year — dataset title — version where relevant — publisher/data centre — PID.**

For continuously updated resources, an access date or other mechanism identifying the state of the dynamic dataset SHOULD be included where needed for reproducibility. DataCite specifically identifies access date/time as one valid strategy for citation of continuously updated datasets.

The citation SHOULD recognize the scientific data originator appropriately while also identifying the repository responsible for publication and long-term stewardship.

## 11. Conformance and initial implementation

A data service conforms to the **GAW PID and FAIR Implementation Profile** when all applicable **MUST** requirements defined by this profile are satisfied.

Conformance to this profile is distinct from conformance to WCMP2, WIS2 or another underlying standard.

As an initial exercise, each GAW WDC or contributing network should provide ET-ACDM with one representative citable dataset and document:

1. its PID and the precise resource that PID identifies;
2. whether the resource is continuing, fixed or versioned and its versioning/reprocessing policy;
3. any canonical or related PIDs and the relationships between them;
4. the corresponding WSI(s) and links to WIGOS metadata;
5. its WCMP2 record, where available;
6. its WIS2 topic and access mechanism, where applicable;
7. its licence or data-use terms and recommended citation; and
8. any gap preventing conformance with the profile.

ET-ACDM can use these examples to identify genuine interoperability gaps, verify whether the current `atmospheric-composition` branch of the WIS2 Topic Hierarchy adequately covers GAW holdings, and refine the profile without requiring data centres to replace implementations that already satisfy the common requirements. The WTH governance model explicitly assigns proposals for sub-discipline topics at level 8 and below to domain experts and user communities, with coordination and integration by WMO.

Automated tools such as F-UJI MAY be used as supporting assessments. F-UJI programmatically assesses datasets against FAIR-related metrics, but such an automated score is not equivalent to conformance with this GAW community profile.

## References

- Wilkinson, M. D. et al. (2016): [*The FAIR Guiding Principles for scientific data management and stewardship*](https://doi.org/10.1038/sdata.2016.18). Scientific Data 3, 160018.
- GO FAIR: [*FAIR Implementation Profile*](https://www.go-fair.org/how-to-go-fair/fair-implementation-profile/).
- DataCite Metadata Working Group (2026): [*DataCite Metadata Schema Documentation for the Publication and Citation of Research Data and Other Research Outputs*, Version 4.7](https://doi.org/10.14454/qdd3-ps68).
- DataCite: [*Versioning*](https://support.datacite.org/docs/versioning).
- DataCite: [*DOI Registration Policy*](https://support.datacite.org/docs/doi-registration-policy).
- WMO: [*WMO Core Metadata Profile (WCMP) Version 2*, Version 2.3.0, 15 June 2026, STABLE](https://wmo-im.github.io/wcmp2/standard/wcmp2-STABLE.html).
- WMO: [*WIS2 Topic Hierarchy*, Version 1.3.0, 15 June 2026, STABLE](https://wmo-im.github.io/wis2-topic-hierarchy/standard/wis2-topic-hierarchy-STABLE.html).
- WMO: [*Guide to the WMO Information System, Volume II – WIS 2.0*](https://wmo-im.github.io/wis2-guide/guide/wis2-guide-APPROVED.html).
- WMO: *WMO Unified Policy for the International Exchange of Earth System Data*, Resolution 1 (Cg-Ext(2021)).
- WMO: [*WIGOS metadata representation model and schemas*](https://github.com/wmo-im/wmdr). The repository identifies WMDR1.0 as the current representation and WMDR2 as work in progress.
- ET-ACDM: [[F.A.I.R.ness]].
- ET-ACDM: [[CC BY 4.0 as licence for GAW data hosted by GAW WDCs]].
