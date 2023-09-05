## Date and Time

31 August 2023 12:00-13:30 UTC (14:00-15:30 Geneva time)

***

## Venue
Telecon

***

## Draft Agenda
1.	Approval of agenda and minutes of [ET ACDM 2023 4 · wmo-im/et-acdm Wiki (github.com)](https://github.com/wmo-im/et-acdm/wiki/ET-ACDM-2023-4) meetings (5')
1.	GAW updates from Secretariat (SM, 5')
1.	Finish discussion of [topic hierarchy for WIS2](https://github.com/wmo-im/et-acdm/wiki/ET-ACDM-input-for-development-of-WIS2-topic-hierarchy) (80')
1.	Work Plan for 2023 in support of current GAW IP (40')

    - [Achievements and Specific action items](https://github.com/wmo-im/et-acdm/wiki/ET-ACDM-Work-Plan-2023): Assign responsible rapporteurs

    -	Tour de table with the specific individual plans for the year.

    Discussion postponed to next meeting.

1.	Follow-up on F.A.I.R.ness of GAW-related data infrastructure (MF, 20')
    - Self-assessment of ET-ACDM members and observers
    - https://copdess.org/enabling-fair-data-project/
    - https://github.com/wmo-im/et-acdm/wiki/F.A.I.R.ness (jkl, 10')

    Discussion postponed to next meeting.

1.	Next meetings and other business (10')
    - 2023-10-12 14-15:30 UTC (tentatively agreed), preferred slot: 2023-10-02 14-15:30 UTC

***

## Notes

Attendance: Jörg Klausen (JK), Kaisa Lakkala (KL), Gao Chen (GC), Wenche Aas (WA) (representing NILU), Tom Kralidis (TK), Teruo Kawasaki (TEK), Alex Vermeulen (AV), Jeanette Wild (JW) and Sergi Moreno (SM) (Secretariat)

1. Agenda (modified: MF not attending so JK suggested to postpone point 5 and start with point 3 because TK needed to leave early), and minutes from [ET ACDM 2023 4 · wmo-im/et-acdm Wiki (github.com)](https://github.com/wmo-im/et-acdm/wiki/ET-ACDM-2023-4) approved.

1. Updates from Secretariat:
-KL faced problems to edit in GitHub. @Kaisa: could you please test if you can edit in GitHub?
-SM will attend NDACC meeting in September, enquiry about GAW-NDACC relationship. 
 JK: relationship not ideal since 2016 (GAWSIS), however there is a strong ambition to be reestablished.
 Issues: Architecture, formats required for each data centre, vertical resolution is not always the same. Different formats 'translation' require a lot 
 of time.
 Solution: JW: A metadata base (GAWSIS?) pointing to different sources of data. JK: perhaps add something on topic 4. Specifying the ambitions for the 
 next period. Actionable items. We need to work on this. Interoperability. Metadata repository where data can be found and managed.

1. Topic hierarchy for WIS 2.0

JK: TK needs a consolidated feedback from this team. Task team in NWP proposing on their own topic hierarchy, also for hydrology. WIS 2.0 in pilot phase until end of the year.
Need to lock down an iteration, we need to make the first move. 
JK: who is deciding?
TK: ET-Metadata and TT- on WIS metadata managed by TK. ET would make a proposal, the TT would review it and look at the other properties from other communities, consistency.
JK: have you seen other proposal?
TK: NWP: https://github.com/wmo-im/tt-nwpmd
For the most part they are different.
WA: in Total Atmospheric Deposition we don’t really observe! So observation/aerosols/reactive + analysis prediction.
Group edited the page in live: 

2 options:
-ghg
-aerosol
-react
-precip
-o3 and uv

Or:

-atm constituents or, alternatively:
-gases
-aerosol particles and clouds
-vertical exchange of surface flux densities
-energy flux densities to/from surface
-atm processes and kinetics
GC: OH Reactivity 1/s would have a problem in both sides. And how about photolytic coefficients?
O3 + hv =>O(1D) + O2
KL: o3 would go to atm constituents and UV in energy fluxes?
AV: agree
KL: o3 in the stratosphere? Doubts about being a reactive
GC: likes the 2nd approach
AV: top version is more natural, who are the users?
TK: users are consumers of WIS 2.0 all the NWP centers.
JK: other users than NWP
TK: eartgh system grid foundation, ocean community. Mass market. Data will be available in wis 2.0 catalogue. Maass market: google, Microsoft, etc
TK: level 8 atm composition and level 9 gases, aerosols and cluds
2 alternative: 
-gases
-ghg
-o3
-reactive gases
-isotopes
-aerosol, particles and clouds,
--vertical exchange of surface flux densities
-radiation and latent heat
-atm processes and kinetics

SM: concerns about changing the GAW classification
AV: that could be achieved with level 10
JK: not comfortable with vertical exchange of surface flux densities


Group vote:
1-WA, 
2-GC, AV, KL

WA: a lot of hierarchy with obs that are not available.
JK: agree.
WA: not measuring precipitation on oceans.
JK diff in between --vertical exchange of surface flux densities and surface flux densities?
AV: remove vertical exchange.
New proposal:
-obs:
-gases
-ghg
Reac g (ex
WA: questioned the number of levels...
JK: it would be good for subscriptions.
JK: would you be comfy uploading data
Action: refine this for the ET-ACDM-6
JK: in between meetings draft to be reviewed and comments to be filed and end the discussion before the next meeting.
JW: agreed.
JK: wiki page created, please send inputs to the FAIR page.





