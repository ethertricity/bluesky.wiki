# Principle Aspects
There is a main processing loop that runs indefinitely in: `bluesky.sim.qtgl.simulation.doWork()`.  This mainly:
* Processes commands that have been added to a command queue, via: `bluesky.stack.stack.process()`.
* Updates modelled flights, via: `bluesky.traf.traffic.update()`.

Each command, such as: `CRE` or `ALT`, has an associated function that is called during `bluesky.stack.stack.process()`.  This will have an effect on the overall model. 

`numpy`-based arrays are used heavily throughout the bluesky code.  These arrays allow for bulk operations to be carried out on multiple instances of a model (e.g. corresponding to aircraft or flight parameters) at the same time. 

* A particular flight's information is maintained in `bluesky.traf.traffic.Traffic()` using `numpy`-based arrays, such as: `lat`, `lon`, `alt`, `hdg`, `trk`, etc.
* A `bluesky.traf.pilot.Pilot()` class maintains similar flight parameters, modelled using `numpy` a 

