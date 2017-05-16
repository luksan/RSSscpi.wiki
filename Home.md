# Welcome to the RSSscpi wiki!

The library is a work in progress. Putting some notes here as a reminder to myself of future work.

## Features

### OPC / async operation
Service requests are received asynchronously via a callback from the VISA library and are queued in Instrument.event_queue. 

### Instrument error handling
VISA errors are received asynchronously via a callback from the VISA library and queued in Instrument.error_queue as Instrument.Error instances. The instance contains a stack trace from the invocation of the SCPI command which generated the error, if the bad command was returned from the instrument.


## TODO / Ideas
* Command line interface to connect to instrument for debug -> object in Python console
* Put SCPI nodes under each concept class 
* Model classes on the VNA buttons?
* Enums for MAX, MIN, sweep type, etc.
* Handle SCPI units and size prefixes
* Create a special AllChannels class with the methods of the normal Channel class, but which invokes the methods on all channels.
* Invalidate objects when the active set changes? Indetify instrument setup?
* TDR setup helper functions
* Calibration helpers
* Diagram layout helper
* Use a fixed point representation for frequencies
* Handle different transfer formats, ASCII, FLOAT32, FLOAT64. FORMat:DATA

## Class structure
* Instrument  
  The root of the generated SCPI command tree. Handles SCPI logging and command formatting.
* VNA - superclass of ZVA, ZNB
  * VNAProperties - number of ports, frequency range, options, IDN? response
  * Channel
    * Trace
    * Limits
    * Marker
    * Sweep
    * Calibration
  * Diagram
  * Settings - SCPI transfer mode, power limits, display update, preset state
  * WindowLayout
  * Sets (instrument setups) - save and load state
  * VNAFileSystem - :MMEM, model on the "os" module
  * Userport - 25 pin DSUB on the back
  * SwitchMatrix