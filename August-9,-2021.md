# Progress updates on Geoconnex development

## Attending

- Joost van Ulden (NRCan)
- ~Eric Boisvert (NRCan)~
- David Blodgett (USGS)
- ~Boyan Brodaric (NRCan)~
- Jim Kreft (USGS)
- Kyle Onda (Duke)
- ~Mark Sondheim (NRCan)~
- Simon G. (NRCan)

## Agenda

1. Review action items from the last meeting (see https://github.com/NRCan/geoconnex/wiki/)
2. Round table of progress
3. Demo’s
4. Backlog review
5. Strategy and actions

## Minutes

Jim:

- SensorThings [public](https://labs.waterdata.usgs.gov/sta/v1.1/)
  - real-time updates
  - FROST server
  - Some work to do on data format
  - Kyle to integrate into his [demo](https://labs.waterdata.usgs.gov/sta/v1.1/)
  - Example “give me everything” query, with the two most recent data points per datastream: 

    [https://labs.waterdata.usgs.gov/sta/v1.1/Things?$select=name,description,properties,@iot.id&$expand=Locations($select=name,description,location,@iot.id),Datastreams($select=name,description,properties,@iot.id;$expand=Sensor($select=name,description,@iot.id),ObservedProperty($select=name,description,@iot.id),Observations($select=result,phenomenonTime,@iot.id;$orderby=phenomenonTime%20desc;$top=2))](https://labs.waterdata.usgs.gov/sta/v1.1/Things?$select=name,description,properties,@iot.id&$expand=Locations($select=name,description,location,@iot.id),Datastreams($select=name,description,properties,@iot.id;$expand=Sensor($select=name,description,@iot.id),ObservedProperty($select=name,description,@iot.id),Observations($select=result,phenomenonTime,@iot.id;$orderby=phenomenonTime%20desc;$top=2)))

Kyle:

- SensorThings webinar to 70 people
- Working with Dave on other projects (PID’s, etc.)

Dave:

- future of hydrography models technical exchange (USGS, NRCan, ECCC)
    - U.S.’s vision for elevation data (USGS)
    - future of national hydro network data model (NRCan)
        - HyFeatures, using mainstems data model that Dave is working on
    - ECCC USGS collaboration/coordination on water
        - renewing agreement
        - GCConnex could play a role
- Pushing for observational and model/predictive data in GCConnex

Simon:

- data model shared on ESIP with Kyle
- some issues with the production server so still internal

## Chat links
- https://labs.waterdata.usgs.gov/sta/v1.1/
- https://labs.waterdata.usgs.gov/sta/v1.1/ 

## Actions
- Next meeting is scheduled for September 14th