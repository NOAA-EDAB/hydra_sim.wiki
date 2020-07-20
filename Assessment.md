An assessment in Hydra is defined as an evaluation of the current state of the system. This evaluation results in the adoption of a harvest control rule. The frequency of an assessment is optional (once a year, every three years, etc.).

During an assessment a decision is made to reduce fishing effort based on B/B0 levels (where B0 is defined as virgin biomass<sup>1</sup>). The harvest control rule implemented is a linear function of biomass.

In principal any other criterion or set of criteria could be used to assess the state of the system. Hydra uses a function of survey biomass as its criterion.

This process follows the following steps:

* Hydra is run with initial values of exploitation<sup>2</sup> for each of the [fleets](https://github.com/NOAA-EDAB/hydradata) in the model.
* An assessment year is identified
* The mean annual survey biomass is calculated (for each [species](https://github.com/NOAA-EDAB/hydra_sim/wiki/Ecosystem-Indices#species-categorization) and [complex](https://github.com/NOAA-EDAB/hydra_sim/wiki/Ecosystem-Indices#species-categorization)) over the years following the last assessment
* These values are then divided by the virgin biomass. This measure is the proportion of biomass in the system relative to an unfished system.
* A [harvest control rule](https://github.com/NOAA-EDAB/hydra_sim/wiki/Assessment#Harvest-control-rule) is then applied which adjusts the level of Exploitation for the fleets in the model
* The model continues to run until the next assessment year is identified and the process continues

## Harvest control rule

Add figure. Describe

If the proportion of biomass relative to virgin biomass exceeds a threshold (0.4 in the figure) then nothing changes. Exploitation continues at its current state since the population sizes are not being adversely impacted by fishing.

If the proportion of biomass relative to virgin biomass falls below the threshold (0.4) but remains above the minimum threshold (0.2 in the figure) then exploitation is reduced linearly.

If the proportion of biomass relative to virgin biomass falls below the the minimum threshold (0.2) then exploitation is further reduced. In addition any subsequent landings (in the years preceeding the next assessment) are considered discards. Therefore there is zero revenue obtained from the catch.

Hydra is set up to allow the user to specify the values of the minimum and maximum exploitation levels and the minimum and maximum harvest control rule thresholds.

## Converting exploitation levels to fishing effort

Hydra is an effort driven model. However, when interest centers on exploring the effects of management procedures on the system as a whole, it is often convenient to express fishing in terms of exploitation. Exploitation is converted to fishing effort levels in the following way:

Fishing effort for a fleet  = Exploitation level / mean(catchabilities of species targeted by fleet)


## Discarding


Dependent on input settings there are some slight changes to how discards are calculated.


### Footnotes

<sup>1</sup> Virgin biomass is calculated (for each species) by running the model in the absence of fishing for a set period of time  after which populations reach an equilibrium. These equilibrium values are then used as inputs to the model.

<sup>2</sup> Since Hydra is an effort driven model, exploitation levels need to be converted to approximate levels of fishing effort.