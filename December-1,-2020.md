# Progress updates on Geoconnex development

## Attending

- Joost van Ulden (NRCan)
- Eric Boisvert (NRCan)
- David Blodgett (USGS)
- Boyan Brodaric (NRCan)
- Jim Kreft (USGS)
- Kyle Onda (Duke)
- Mark Sondheim (NRCan)

## Agenda

1. Review action items from the last meeting (see https://github.com/NRCan/geoconnex/wiki/November-13,-2020)
2. Round table of progress
3. Demo’s
4. Backlog review
5. Strategy and actions

## Minutes

Eric B.

- some traction on the linked data front - the internet of water
  - Boyan: meeting set up with data stream group - want to talk GWML (standard), a good sign
    - Jim: data streams have been using for a JSON format, agreed this is a good thing
    - Boyan: we may need to move faster toward a JSON-LD encoding of GWML
      - ontology friendly encoding needed
      - there is more incentive now to pursue this
		
Jim K.

- we’ll start chipping away and the JSON-LD encoding
- sensor things endpoint by March
- OGC Features API working over available data in progress
- Boyan: will sensor things replace SOS services?
  - Jim: no, we don’t have SOS services
   - We’ll use frost service or 52 North solutions
   - Sensor things for all time series data (14K data streams)
  - Boyan: we are still SOS, need to move towards sensor things
  - Kyle: I’ve been working with sensor things API quite a bit
  - Dave: Describes EDR (Environmental data retrieval - it’s a SWG)
    - query API for features
    - Boyan: how does it compare the sensor things?
      - they are complimentary
      - we need to decide what we are going to standardize on for the cross-border work
      - we need to meet and discuss before deciding (ACTION - meeting)
    - Dave: looking for more hydroDWG topics - so perhaps we discuss the mappings between EDR and SoS (as per 52 North solution - which does both)

David B. 

- national reference gauge set work - pulling USGS gauge set and updating registry for surface water gauges - will use this for wells and other types in the future
- EDR is going to be put forward for a vote at the OGC member meeting
- will lead a session at GeoSemantics DWG to share SELFIE
- main-stems is released
  - Boyan: is that paper available?
    - Dave: yes: 
    - https://www.sciencedirect.com/science/article/pii/S1364815220309841?via%3Dihub 
    - https://doi.org/10.1016/j.envsoft.2020.104927
      - Boyan: I can forward to Marks previous group
- national weather service moving forward with next-generation water modelling framework
  - hy features based C++ system for water modelling
  - intention to extend it to full physics modelling
  - have a talk at AGU in a session about the national water model

Kyle O.

- gave a presentation on GeoConnex to smart great lakes initiative - some interest
- working with new Mexico data
- no new work on wells yet

Mark S.

- IT strategy for CCMEO - presenting next week 
- Will be talking about the main-stems paper at a session on the Dec 7th

### Links from chat
* https://github.com/NOAA-OWP/ngen
* https://www.sciencedirect.com/science/article/pii/S1364815220309841?via%3Dihub 
* https://doi.org/10.1016/j.envsoft.2020.104927

## Actions
* January 12th for next meeting - Joost
