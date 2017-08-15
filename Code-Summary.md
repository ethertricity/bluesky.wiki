## Numpy-based Arrays
`numpy`-based arrays are used heavily throughout the bluesky code.  These arrays allow for bulk operations to be carried out on multiple instances of a model (e.g. corresponding to aircraft or flight parameters) at the same time. 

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

## Summary
There is a main processing loop that runs indefinitely in: `bluesky.sim.qtgl.simulation.doWork()`.  This mainly:
* Processes commands that have been added to a command queue, via: `bluesky.stack.stack.process()`.
* Updates modelled flights, via: `bluesky.traf.traffic.Traffic().update()`.

Each command, such as: `CRE` or `ALT`, has an associated function that is called during `bluesky.stack.stack.process()`.  This will have an effect on the overall model. 

The definition of the commands, including functions that should be called, is configured in: `bluesky.stack.stack.init()`.  For example:
```
"CRE": [
            "CRE acid,type,lat,lon,hdg,alt,spd",
            "txt,txt,latlon,hdg,alt,spd",
            bs.traf.create,
            "Create an aircraft"
        ],
```
Note `bs.traf.create` which corresponds to: `bluesky.traf.traffic.Traffic().create()`.

* A particular flight's information, when created with `CRE`, is maintained in `bluesky.traf.traffic.Traffic()` using `numpy`-based arrays, such as: `lat`, `lon`, `alt`, `hdg`, `trk`, etc.  
Thus each flight's latitude is stored in one numpy array, longitude in another, and so on.  The function associated with the `CRE` command, `bluesky.traf.traffic.Traffic().create()`, is called when processing the `CRE` command in `bluesky.stack.stack.process()`. 
* When the altitude of a flight is changed, using `ALT`, this causes `bluesky.traf.autopilot.Autopilot().setalt()` to be called.  This will make a change to an Autopilot() model which maintains similar per-flight-parameter `numpy`-based arrays, for e.g.: `alt`, `vs`, `spd`, `tas`, `trk` (for Flight Management System - directions), as well as other parameters.
* The autopilot parameters feed into a set of `bluesky.traf.pilot.Pilot()` parameters.  The `Pilot()` parameters for `alt`, `hdg`, `trk`, `vs`, `spd` are taken either from the autopilot, or the ASAS (Air Separation Assurance System) if this is currently 'active'.  ASAS is used for collision detection and resolution.  The flight parameters maintained in `Pilot()` in turn feed into those maintained in `bluesky.traf.traffic.Traffic()`, which are the _definitive parameters_ maintained for each flight.

### Effects of flight creation
When a flight is created, the `bluesky.traf.traffic.Traffic()` model (i.e. its `numpy`-based arrays) is extended to accommodate the new flight.  As part of the creation of the flight, other models are also extended by means of calling their respective `create()` functions, as part of `bluesky.traf.traffic.Traffic().create()`:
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
Note the `Atmosphere` update is array-based meaning that the `Temp` parameter, for example, is updated per-flight for each per-flight altitude, and so on.
As we can see, different models are systematically updated, which ultimately has effects on the overall state of the model maintained in `bluesky.traf.traffic.Traffic()`.  

```
    #---------- Atmosphere --------------------------------
    self.p, self.rho, self.Temp = vatmos(self.alt)

    #---------- ADSB Update -------------------------------
    self.adsb.update(simt)

    #---------- Fly the Aircraft --------------------------
    self.ap.update(simt)
    self.asas.update(simt)
    self.pilot.FMSOrAsas()

    #---------- Limit Speeds ------------------------------
    self.pilot.FlightEnvelope()

    #---------- Kinematics --------------------------------
    self.UpdateAirSpeed(simdt, simt)
    self.UpdateGroundSpeed(simdt)
    self.UpdatePosition(simdt)

    #---------- Performance Update ------------------------
    self.perf.perf(simt)

    #---------- Simulate Turbulence -----------------------
    self.Turbulence.Woosh(simdt)

    #---------- Aftermath ---------------------------------
    self.trails.update(simt)
    self.area.check(simt)
```
    

