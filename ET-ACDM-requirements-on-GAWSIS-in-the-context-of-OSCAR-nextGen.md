NB: Please identify yourself or your institution as the source of a requirement in parentheses for each entry.

# General
- Support registration of new stations (issue of WIGOS IDs) and update existing information (GC) of GAW Contributing and other networks of trans-boundary extent. (source: WDCA/WDCRG)

# API
- Change architecture for updating records in OSCAR from "push by data centre" to "harvest by OSCAR". OSCAR surface metadata records have been notoriously difficult to update and maintain for the WDC nodes due to the functions provided by the API. If the data WDC node provides exact identification of all datasets, it should be easier for OSCAR surface to scan for changes in WDC data holdings relative to its own records, and update these. (source: WDCA)
- Support event driven workflow to enable "push" based publishing to OSCAR by data centres, in alignment with WIS2 architecture (Pub/Sub) (MSC/Tom Kralidis)
  - Provide a Pub/Sub server in alignment with WIS2 architectute to enable subscriptions by users (MQTT) (MSC/Tom Kralidis)
- Support endpoints for accessing a FacilitySet (MSC/Tom Kralidis)
- Support OpenAPI as the API description language (MSC/Tom Kralidis)
- Support OGC API standards for the API interface (OGC API - Features/OGC API - Records (MSC/Tom Kralidis)


# Encoding
- Provide a stable GeoJSON representation of WMDR1 (MSC/Tom Kralidis):
  - metadata updates
  - API search
  - API get station report

# GUI