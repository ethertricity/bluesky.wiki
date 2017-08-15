# Principle Aspects
There is a main processing loop that runs indefinitely in: `bluesky.sim.qtgl.simulation.doWork()`.  This mainly:
* Processes commands that have been added to a command queue, via: `bluesky.stack.stack.process()`.
* Updates modelled flights, via: `bluesky.traf.traffic.update()`.

Each command, such as: `CRE` or `ALT`, has an associated function that is called during `bluesky.stack.stack.process()`.  This will have an effect on the overall model. 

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

* A particular flight's information, when created with `CRE`, is maintained in `bluesky.traf.traffic.Traffic()` using `numpy`-based arrays, such as: `lat`, `lon`, `alt`, `hdg`, `trk`, etc.  These arrays thus store each flight's latitude in one numpy array, longitude in another, and so on.
* When the altitude of a flight is changed, using `ALT`, this causes `bluesky.traf.autopilot.setalt()` to be called.  This will make a change to an Autopilot() model which maintains similar per-flight `numpy`-based arrays, for parameters such as: `alt`, `vs`, `spd`, `tas`, `trk` (for FMS - Flight Management System -directions).
* The autopilot parameters feed into a set of `bluesky.traf.pilot.Pilot()` parameters, modelled similarly per-flight, using `numpy` arrays.  The Pilot() parameters for `alt`, `hdg`, `trk`, `vs`, `spd` are taken either from the auto-pilot, or the ASAS (Air Separation Assurance System) if there is currently 'active'.  The flight parameters maintained in `Pilot()` in turn feed into those maintained in `bluesky.traf.traffic.Traffic()`, which are the _definitive parameters_ maintained for each flight.

    

