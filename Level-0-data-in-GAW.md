Authors: WMO Expert Team on Atmospheric Composition Data Management (ET-ACDM)
Status: Draft for consideration and approval by ET-ACDM, then for consideration by the Environmental Pollution and Atmospheric Chemistry Scientific Steering Committee (EPAC SSC)
Last Update: 25 Sep 2026

# Background

Observational data collected by WMO and the Global Atmosphere Watch (GAW) typically pass through several processing stages before they become the data products used by scientists and other users. At the earliest stage, the data are closest to the original measurements produced by the observing instrument or system. These data are commonly referred to as Level 0 data.

Level 0 data are important because they provide the foundation for subsequent processing and can preserve information that may no longer be available in higher-level products. Retaining an appropriate Level 0 representation supports the traceability of observations, quality control, investigation of anomalies, and future reprocessing when improved calibration methods, algorithms or scientific understanding become available. This is particularly relevant for GAW observations, which may contribute to long-term atmospheric and climate records.

However, the meaning of "Level 0" is not necessarily the same for every observing system. Different GAW domains and Scientific Advisory Groups (SAGs) use different instruments, data formats and processing chains. As a result, there is a need to establish a common understanding of what constitutes Level 0 data while allowing for the specific characteristics of each observing system.

ET-ACDM Issue #23 was raised to address this question. In particular, it calls for agreement with the relevant GAW SAGs on what should be considered Level 0 data and whether, where and how such data should be archived. The discussion is also linked to WMDS Issue #477, which addresses the terminology and definitions of the different data-processing levels in the WMO Metadata Standard.

The objective is therefore not simply to define another data-processing level. It is to ensure that the WMO data management framework provides a consistent and practical basis for preserving the information needed to understand, validate and potentially reprocess observations throughout their lifetime.

# Rationale

•	Interoperability and semantic consistency: A common understanding of Level 0 is needed so that datasets, catalogues and metadata can be interpreted consistently across WMO domains.

•	Traceability and reproducibility: Retaining an appropriate Level 0 representation can preserve the connection between measurements and higher-level products and enable reprocessing when algorithms, calibrations or quality-control methods change.

•	Domain-specific applicability: GAW domains and SAGs use different instruments and processing chains. A single generic definition may be insufficient; the operational interpretation should therefore be agreed with each relevant domain.

•	Archiving decisions: Level 0 data can be large and may contain instrument-specific information. Explicit decisions are needed on whether it should be archived, what form should be retained, for how long, and by whom.

•	Alignment with WMO terminology: WMDS Issue #477 demonstrates the need to remove obsolete terminology and align the level definitions with current WMO guidance and the applicable CIMO references.

# Current status

A two-step approach was proposed through the WMDS governance process (SC-MINT Editorial Board):

First, define Levels of Data separately for:
surface-based observations
satellite-based observations
Later, harmonize them into a common framework applicable across observing systems.

Proposed Level 0 definitions

Surface-based data: "The rawest and unprocessed output from an instrument or instrument transducer in native units (e.g. voltage)."
Satellite-based data: "Instrument and auxiliary data reconstructed from satellite raw data after removing communications artefacts."

Several existing data centres already use practical Level 0 concepts:

WDCA and WDCRG consider Level 0 essentially as the original instrument output, with possible compression for very high-volume data streams.

WOUDC has its own data-level definitions already documented.

ICOS archives raw instrument data, packages them in daily compressed archives, assigns persistent identifiers, and links them to metadata systems.

# Recommendations

* Establish a common core definition: Adopt a concise WMO-level definition of Level 0 centred on the least-processed, traceable representation of observational/instrument data needed to support subsequent processing, while explicitly allowing domain-specific implementation.

* Create a GAW SAG-by-SAG inventory: Ask each relevant SAG to document: instrument/data type; native raw form; Level 0 candidate; processing already applied; essential auxiliary and provenance metadata; volume; access constraints; and downstream dependencies.

* Separate the semantic definition from the archival policy: First agree what Level 0 means. Then determine whether the Level 0 object must be archived, whether the original raw stream is also required, and the appropriate retention period and responsible repository.

* Define minimum metadata and provenance requirements: Specify the minimum information needed to make Level 0 data interpretable and reprocessable, including instrument identity/configuration, timestamps, relevant auxiliary information, processing history and provenance.

* Document exceptions explicitly: Where a GAW domain cannot practically retain instrument-native raw data, define the accepted Level 0 representation and document what information is lost, transformed or retained.

* Coordinate with WMDS terminology: Use the outcome of the ET-ACDM/SAG review to inform the final treatment of Level 0 in WMDS Table 7-06 and avoid parallel or conflicting definitions.

* Close the loop with an implementation note: Once agreement is reached, record the decisions in the relevant WMO guidance and close or update ET-ACDM #23 with links to the agreed definitions, domain decisions and archival guidance.

# Proposed decision framework for GAW domains

For each data stream, the following sequence could be used to reach a consistent decision:

1.	Identify the original measurement/instrument output and determine what information is required to reproduce the next processing stage.

2.	Define the earliest stable and interpretable data object that can be called Level 0 for that observing system.

3.	Record all transformations between instrument output and Level 0, including removal of communications artefacts, decoding, reconstruction or formatting.

4.	Identify mandatory auxiliary information and provenance required to interpret and reprocess Level 0.

5.	Assess whether instrument-native raw data provide additional information that must be preserved separately.

6.	Agree the archive location, custodian, retention period and access conditions.

7.	Publish the resulting domain-specific decision alongside the common WMO Level 0 definition.



