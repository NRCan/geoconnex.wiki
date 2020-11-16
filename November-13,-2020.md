# Progress updates on Geoconnex development

## Attending

- Joost van Ulden (NRCan)
- Eric Boisvert (NRCan)
- David Blodgett (USGS)
- ~Gregory Petrochenkov (USGS)~
- Boyan Brodaric (NRCan)
- Jim Kreft (USGS)
- Kyle Onda (Duke)
- ~Mark Sondheim (NRCan)~

## Agenda

1. Review action items from last meeting (see https://github.com/NRCan/geoconnex/wiki/October-1,-2020)
2. Round table of progress
3. Demo’s
4. Backlog review
5. Strategy and actions

## Minutes

* Dave - goal is to develop a surface water groundwater conceptual model - hyFeatures and gwml2
* Dave - Should we have a HydroDWG series again? Once a month meeting to compare notes?
    * goal to expand contributors
* Eric - we are just starting our work with ECCC and Canada water agency, so maybe they can participate in the HydroDWG?
* Boyan - yes we could bring them in…
    * HydroDWG has been dormant so its good to bring this back
    * Once a month is probably difficult
    * Possibility for new projects
    * Good for reinvigorating the community
* Dave - need to shed some light on the surface/ground water interactions
* Eric - HyFeatures and GWML2 are slightly different, not straight forward 
* Dave - try to find relationships between features (ground water, surface water)
* Dave - Outcome of HydroDWG webinars - 6-8 months, an activity plan to find out what relationships might exist between HyFeatures and GWML2.
    * Boyan - ontology for relations between HyFeatures and GWML2 (surface water <-> ground water relations)
* Dave - maybe we do this an Interoperability Experiment
* Boyan - could initiate an RDF encoding for GWML2
    * Jim - then JSONLD would logically follow
    * Boyan - yes we would do both RDF and JSON
* Dave - rehashing WaterML2 time series - JSON encoding
    * JSON Schema from WaterML2 time series
* Boyan - concrete actions for cross-border work?
  * Dave - extend the GSIP to the whole border
  * Boyan - on the surface water side we need commitment from CCMEO to do this which might be an issue
  * Dave - lets focus on groundwater features then
    * What if we took an old version of the NHN and generate URI’s?
      * Boyan - we would still need to talk with CCMEO
  * Dave - we are going to publish PIDS for mainstream datasets that can be reference in GeoConnex. Mainstem connectors across the border is the goal
  * Boyan - What would be required to build the links between the groundwater and surface water features?
    * Dave - we can use what you have (harvest from GIN)
      * URL for download would be ideal/preferrable
    * Boyan - this would be step 1, then we could go to NHN group and show them what’s missing
      * Dave we can work on well linkages in the mean time cross-border
        * Eric - they are hydrologically connected, that’s how well link them (aquifer linkages etc.)
        * Boyan - link based on rivers too
          * we need to update our Canadian node advertising that these features are available (our landing page)

### Links from chat
* Dave: http://www.locationindex.org/home.html 
* Eric: https://open.canada.ca/data/en/dataset/a4b190fe-e090-4e6d-881e-b87956c07977
* Dave: https://info.geoconnex.us/collections/nat_aq/items

## Actions
* Early Dec for next meeting - (Joost)
