# Progress updates on Geoconnex development

## Attending

- Joost van Ulden (NRCan)
- Eric Boisvert (NRCan)
- David Blodgett (USGS)
- Boyan Brodaric (NRCan)
- Jim Kreft (USGS)
- ~Kyle Onda (Duke)~
- Mark Sondheim (NRCan)
- Simon G. (NRCan)

## Agenda

1. Review action items from the last meeting (see https://github.com/NRCan/geoconnex/wiki/)
2. Round table of progress
3. Demo’s
4. Backlog review
5. Strategy and actions

## Minutes

Eric
* Updated GSIP
  * now using Java 11
* Eric to Dave: do you have all water data accessible right now via the GIN WFS?
  * Dave: we’ll have what you need soon

Dave
* Major updates are being done in the project that Kyle and Ben are working in
  * sitemap.xml form for PID list
    * Dougs crawler uses this and inserts into a graph database
      * starting point for a knowledge graph
      * this knowledge graph can be hosted on something like a GSIP node
* Now the national project chief
  * new catalogue coming
  * looking into knowledge graph views of the datasets
* Water quality interoperability experiment lead out of BRG, USGS will be involved
  * v0 activity plan actively being developed - will be shared soon
	
Jim
* Continuing to refine sensor things platform
* Working on expanding usage
* Looking at how to semantically link data

Boyan
* WMO Groundwater ML demos - there is a draft document/agenda circulating so please review
    * Dave: there is some work being done on a GPKG model for GWML at USGS
* FYI - transboundary aquifer study underway (Mexico/USA)

Simon
* Working on the serialization of the cache
* Deploying GIN components

Mark
 * Nothing to report

Joost 
* Harvester stalled due to RDFLib SSL issue

## Chat Links
* https://geoconnex.us/sitemap.xml
* https://graph.geoconnex.us

## Actions
- Next meeting is scheduled for December 14, 2021
