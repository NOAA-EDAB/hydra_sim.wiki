At every time step in the model the effects of fishing are calculated.

Fishing mortality is calculated as the product of fishing effort, species catchability, and species selectivity. Hydra splits this mortality into two types:

* Landings mortality. This represents the mortality associated with landing a species on the dock.

* Discard mortality represents the situation where fish are caught but not all are kept, some are released. Of those released, a fraction survive and renter the population. The others die and are counted towards discards.

To achieve this, additional information is required for each fleet

* Probabilities of discarding
* Probabilities of survival given that discarding takes place

Each fishing fleet acts independently of one another. Each fleet has different species selectivities, species catchabilities, effort, and species discard and survival probabilities.

Selectivities, catchabilities, discard and survival probabilities are held at fixed values throughout the entire model run. The relative composition of the catch within each fleet is therefore constant through time.

[next -> Population Dynamics](https://github.com/NOAA-EDAB/hydra_sim/wiki/Population-Dynamics)

