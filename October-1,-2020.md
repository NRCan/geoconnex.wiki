# Progress updates on Geoconnex development

## Attending

- Joost van Ulden (NRCan)
- ~Eric Boisvert (NRCan)~
- David Blodgett (USGS)
- ~Gregory Petrochenkov (USGS)~
- Boyan Brodaric (NRCan)
- Jim Kreft (USGS)
- Kyle Onda (Duke)
- Mark Sondheim (NRCan)

## Agenda

1. Review action items from last meeting (see https://github.com/NRCan/geoconnex/wiki/September-1,-2020)
2. Round table of progress
3. Demo’s
4. Backlog review
5. Strategy and actions


## Minutes

Dave:

- SELFIE engineering report submitted and accepted
- kicked off next phase of GeoConnex work under the data fabric project - fiscal 2021

Jim:
- building next gen data services is starting now
- starting work on groundwater data access
- need to touch base on data structures - where should we look for how to structure the data (e.g. JSON)? Boyan - suggest work with Eric for now, he will roll out new platform soon. We need to maintain interoperability.
- short term we’ll focus on data in WaterML friendly input (time series and discrete), do we focus on XML or go to JSON-LD? Boyan - need to ask Eric. We need to work on the JSON-LD representation of GWML. A layered approach makes sense, we can focus on interoperable services now since we need them, then we work on formats (XML first then JSON-LD). Need to focus on the standards development, via DWG perhaps. Need to set up another meeting with Eric to strategize.
- new system will likely be based on EDR not pygeoapi, we’ll probably start with XML then move to JSON

Boyan:
- we are in a holding pattern, just trying to influence larger activities
- trying to role out new water portal - backend changes are necessary
- we are sitting on a data committee for the new water agency in Canada

Kyle:
- moved infrastructure to Duke
- started to work on OGC standards implementations more broadly
- secured funding to hire additional talent to work on JSON-LD and Geoconnex

Mark:
- surface water work is slowing and potentially moving to a different model from NHN
- role is more high level strategy now, and therefore meeting with this group is important to understand where JSON-LD is and how it could support other initiatives
- for connecting stream networks across border work we would have to go through the group in Sherbrooke now

## Actions
* Early Nov for next meeting - (Joost)
