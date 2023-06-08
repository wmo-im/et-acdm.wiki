NB: Please identify yourself or your institution as the source of a requirement in parentheses for each entry.

# General
- Support registration of new stations (issue of WIGOS IDs) and updating existing records (GC) of GAW Contributing and other networks of trans-boundary extent. (source: WDCA/WDCRG). Support registration work-flow for stations applying for GAW affiliation similar to the one that already exists (source: GAWSIS - can the Secretariat act as a source of this requirement?!).
- GAW program-specific 3-letter station identifiers are deeply engrained in the community. The current GAWSIS acts as a broker for these identifiers. The new application should continue to manage these, i.e., provide a list to select from for new GAW stations (program/network: GAW global, GAW regional, GAW local). (source: SSC-EPAC)
- GAW stations (program/network: GAW global, GAW regional, GAW local) and stations operated by associated programs with similar objectives (program/network: GAW contributing, GAW other) should be visualized on an interactive map with symbols that allow distinction of stations according to operating status and network affiliation. Such a map should use an elliptic projection (such as Mollweide) for global scale and support polar projection for polar regions, and it should support flexible viewing (show/hide stations of certain programs, operating status). Users should be able to export maps for use in presentations and publications. (source: SSC-EPAC)

# API
- Change architecture for updating records in OSCAR from "push by data centre" to "harvest by OSCAR". OSCAR surface metadata records have been notoriously difficult to update and maintain for the WDC nodes due to the functions provided by the API. If the data WDC node provides exact identification of all datasets, it should be easier for OSCAR surface to scan for changes in WDC data holdings relative to its own records, and update these. (source: WDCA)
- Support event driven workflow to enable "push" based publishing to OSCAR by data centres, in alignment with WIS2 architecture (Pub/Sub) (MSC/Tom Kralidis)
  - Provide a Pub/Sub server in alignment with WIS2 architectute to enable subscriptions by users (MQTT) (MSC/Tom Kralidis)
- Support endpoints for accessing a FacilitySet (MSC/Tom Kralidis)
- Support OpenAPI as the API description language (MSC/Tom Kralidis)
- Support OGC API standards for the API interface (OGC API - Features/OGC API - Records (MSC/Tom Kralidis)
- The application should support data discovery AND access of surface-based (and ideally, co-located space-based)  observations. Data access should be supported by producing lists of data URLs in the GUI as well as via API. (source: SSC-EPAC)


# Encoding
- Provide a stable GeoJSON representation of WMDR1 (MSC/Tom Kralidis):
  - metadata updates
  - API search
  - API get station report

# GUI