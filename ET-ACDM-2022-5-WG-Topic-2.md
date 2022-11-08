# Topic 2
- Fully engage in evolving and promoting WIGOS metadata to enable adequate use of data
- Review WMDR2.0 UML model draft
- Fully engage in WIS for data exchange
- Position GAW ACDM facilities in WIS and INFCOM/SERCOM

# Team B Notes
- Fully engage in evolving and promoting WIGOS metadata to enable adequate use of data
     * WOUDC uses for push/pull from OSCAR, pull used for assilimiation (planning for push, ops for pull)
     * GALION planning for push/pull from OSCAR, pull for search & discovery tool 
     * WDC-RSAT planning for push to OSCAR
     * EBAS planning for push to OSCAR
     * Better for OSCAR to pull from WDC and contributing network data centers
           * avoid problems working with WIGOS schema, and upload API 
           * complexity of the representation prevents widespread use and adoption (especially observation element)

- Review WMDR2.0 UML model draft
     * observation element is too extensive, needs minimum requirements for successful upload to OSCAR
           * must be clearly presented and documented to users, with clear examples 
           * OSCAR can address issues by minimizing API upload requirements, doesn't affect WMDR2 model

- Fully engage in WIS for data exchange
     * comments for WIS2 (NRT data)
     * data centers require brokers (MQTT server). When publish new data, send to broker (link to data). Global WIS2 services subscribe to broker. 
           * action item: how-to guide for dummies
     * require WIS2 discovery metadata, same location as data and workflow to broker as the data
           * documentation in progress
           * identify a dataset (data file), metadata is for dataset, not each file
     * registration with WIS2, TBD
     * topic hierarchy, need for atmos comp. Working group membership should include SAG contribution but also us (ETACDM) at minimum.
     * global cache for data: retention time is TBD
           * clarify
           * should be NRT only (short time) for contributing network
           * core only, or also some recommended? 
           * maintain and share use metrics to data providers

- Position GAW ACDM facilities in WIS and INFCOM/SERCOM
     * we are supportive of this
     * promotion of WIS to end users is needed


