## Numpy-based Arrays
`numpy`-based arrays are used heavily throughout the bluesky code.  These arrays allow for bulk operations to be carried out on multiple instances of model parameters (e.g. aircraft or flight parameters). 

As an example:
```
> foo = np.array([0,0,0])
> bar = np.array([10,20,30])
```

Get the indexes of `bar` which satisfy a condition:
```
> baz = np.where(bar > 10)
```

Use the `baz` indices to set `foo` selectively to `bar`.
```
> foo[baz] = bar[baz]
> foo
array([ 0, 20, 30])
```

## Code Summary
There is a main processing loop that runs indefinitely in: `bluesky.sim.qtgl.simulation.doWork()`.  This mainly:
* Processes commands that have been added to a command queue.  Processing is done via: `bluesky.stack.stack.process()`.  This add, deletes, modifies aspects of the flight models.
* Updates flight models according to passing of time, via: `bluesky.traf.traffic.Traffic().update()`.  

In summary:
```
simulation.doWork():

|---> stack.process() -> e.g. CRE: traffic.Traffic.create() -> ... `bluesky.traf.autopilot.Autopilot().create()` 
|                     -> e.g. ALT: traffic.autopilot.Autopilot().setalt()
|  -> traffic.Traffic().update() -> ... 
|                                -> bluesky.traf.autopilot.Autopilot().update()
|                                -> bluesky.traf.asas.asas.ASAS().update()
|                                -> ...  Kinematics, Aircraft Performance, Turbulence, etc model updates ...                              
|__loop__________________________|                             
```
This is now described in further detail.

Each command, such as: `CRE` or `ALT`, has an associated function that is called during `bluesky.stack.stack.process()`.  These will have various effects on the overall model (i.e., the set of all bluesky models). 

The definition of the commands, including functions that should be called, is configured in: `bluesky.stack.stack.init()`.  For example:
```
"CRE": [
            "CRE acid,type,lat,lon,hdg,alt,spd",
            "txt,txt,latlon,hdg,alt,spd",
            bs.traf.create,
            "Create an aircraft"
        ],
```
Here, `bs.traf.create` corresponds to: `bluesky.traf.traffic.Traffic().create()`.

* A particular flight's information, when created with `CRE`, is maintained in `bluesky.traf.traffic.Traffic()` using `numpy`-based arrays, such as: `lat`, `lon`, `alt`, `hdg`, `trk`, etc.  
Thus all flight latitudes are stored in one `numpy` array, longitude in another, and so on.   
* When the altitude of a flight is changed, using the `ALT` command, the function `bluesky.traf.autopilot.Autopilot().setalt()` is called.  This makes changes to an `Autopilot()` model which maintains similar per-flight-parameter `numpy`-based arrays, for e.g.: `alt`, `vs`, `spd`, `tas`, `trk` (for Flight Management System - directions), as well as other parameters.
* The autopilot parameters feed into a set of `bluesky.traf.pilot.Pilot()` parameters.  The `Pilot()` parameters for `alt`, `hdg`, `trk`, `vs`, `spd` are taken either from the autopilot, or the ASAS (Air Separation Assurance System) if this is currently 'active'.  ASAS is used for collision detection and resolution.  The flight parameters maintained in `Pilot()` in turn feed into those maintained in `bluesky.traf.traffic.Traffic()`, which are the _definitive parameters_ maintained for each flight.

### Effects of flight creation
When a flight is created, the `bluesky.traf.traffic.Traffic()` model (i.e. its `numpy`-based arrays) is extended to accommodate the new flight.  As part of the creation of the flight, other models are also extended by means of calling their respective `create()` functions:
* `bluesky.traf.autopilot.Autopilot()`
* `bluesky.traf.activewpdata.ActiveWaypoint()`
* `bluesky.traf.pilot.Pilot()`
* `bluesky.traf.adsbmodel.ADSB()`
* `bluesky.traf.area.Area()`
* `bluesky.traf.asas.asas.ASAS()`
* `bluesky.traf.perf.Perf()`
* `bluesky.traf.trails.Trails()`

Each of these maintain `numpy`-based arrays capturing various flight parameters. 

### Effects of flight model update
The flight parameters in `bluesky.traf.traffic.Traffic()` are updated systematically each time `bluesky.traf.traffic.Traffic().update()` is called (see description of main processing loop, at start).

As part of this update, the following functions are called on the various flight models described.
Note the `Atmosphere` update is array-based meaning that the `Temp` parameter, for example, is updated per-flight for each per-flight `alt`, and so on.

```
    #---------- Atmosphere --------------------------------
    p, rho, Temp = vatmos(alt)

    #---------- ADSB Update -------------------------------
    bluesky.traf.adsbmodel.ADSB.update(simt)

    #---------- Fly the Aircraft --------------------------
    bluesky.traf.autopilot.Autopilot().update(simt)
    bluesky.traf.asas.asas.ASAS().update(simt)
    bluesky.traf.pilot.FMSOrAsas()

    #---------- Limit Speeds ------------------------------
    bluesky.traf.pilot.FlightEnvelope()

    #---------- Kinematics --------------------------------
    bluesky.traf.Traffic().UpdateAirSpeed(simdt, simt)
    bluesky.traf.Traffic().UpdateGroundSpeed(simdt)
    bluesky.traf.Traffic().UpdatePosition(simdt)

    #---------- Performance Update ------------------------
    bluesky.traf.perf.Perf().perf(simt)

    #---------- Simulate Turbulence -----------------------
    bluesky.traf.turbulence.Turbulence().Woosh(simdt)

    #---------- Aftermath ---------------------------------
    bluesky.traf.trails.Trails().update(simt)
    bluesky.traf.area.Area().check(simt)
```
Thus, there are successive updates made to various models, some of which feed one into another.  This results ultimately in updates to the overall set of parameters maintained for flights in `bluesky.traf.traffic.Traffic()`.    
 
