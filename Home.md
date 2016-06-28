Welcome to the RSSscpi wiki!

The library is a work in progress. Putting some notes here as a reminder to myself of future work.

* Put SCPI nodes under each concept class 
* Automatic webhelp retrieval
* Enums for MAX, MIN, sweep type, etc.
* Error status handling
  * Optional checking after each command
  * Optional raise error on error flag
* Command logging via instrument.write()
  * Caller introspection via stack check
* Method for querying MAX and MIN of parameters
* Handle SCPI units and size prefixes

Class structure
* Instrument  
  The root of the generated SCPI command tree. Handles SCPI logging and command formatting.
  * VNA - superclass of ZVA, ZNB
* VNAProperties
* Channel
* Marker
* Diagram
* WindowLayout