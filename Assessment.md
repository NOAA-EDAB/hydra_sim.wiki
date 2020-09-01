An assessment in Hydra is defined as an evaluation of the current state of the system. This evaluation results in the adoption of a harvest control rule. The frequency of an assessment is optional (once a year, every three years, etc.).

During an assessment a decision is made to reduce fishing effort based on B/B0 levels (where B0 is defined as virgin biomass<sup>1</sup>). The harvest control rule implemented is a linear function of biomass.

In principal any other criterion or set of criteria could be used to assess the state of the system. Hydra uses a function of survey biomass as its criterion.

This process follows the following steps:

* Hydra is run with initial values of exploitation<sup>2</sup> for each of the [fleets](https://github.com/NOAA-EDAB/hydradata) in the model.
* An assessment year is identified
* The mean annual survey biomass is calculated (for each [species](https://github.com/NOAA-EDAB/hydra_sim/wiki/Ecosystem-Indices#species-categorization) and [complex](https://github.com/NOAA-EDAB/hydra_sim/wiki/Ecosystem-Indices#species-categorization)) over the years following the last assessment
* These values are then divided by the virgin biomass. This measure is the proportion of biomass in the system relative to an unfished system.
* A [harvest control rule](https://github.com/NOAA-EDAB/hydra_sim/wiki/Assessment#Harvest-control-rule) is then applied which adjusts the level of exploitation for the fleets in the model
* The model continues to run until the next assessment year is identified and the process continues

## Harvest control rule

The figure below descibes a harvest control rule in which fishing effort is ramped down based on population size.

![Harvest control rule](images/Hydra-HCR.png)

If the proportion of biomass relative to virgin biomass exceeds a threshold (horizontal blue line) then nothing changes. Exploitation continues at its current state since the population is not being adversely impacted by fishing.

If the proportion of biomass relative to virgin biomass falls below the threshold (the Trigger Point) but remains above the minimum threshold then exploitation is reduced linearly.

If the proportion of biomass relative to virgin biomass falls below the minimum threshold then exploitation remains fixed at this lower bound.

In addition, if the proportion of biomass relative to virgin biomass falls below a baseline threshold (currently set at 0.2) subsequent landings (in the years preceeding the next assessment) are considered discards. Therefore there is zero revenue obtained from the catch. See [Discarding](https://github.com/NOAA-EDAB/hydra_sim/wiki/Ecosystem-Indices#Discarding) for more details

Hydra is set up to allow the user to specify the values of the minimum and maximum exploitation levels and the minimum, maximum, and baseline harvest control rule thresholds.

The model allows for an alternative harvest control rule in which the exploitation rate remains constant regardless of population size.

## Converting exploitation levels to fishing effort

Hydra is an effort driven model. However, when interest centers on exploring the effects of management procedures on the system as a whole, it is often convenient to express fishing in terms of exploitation. Exploitation is converted to fishing effort levels in the following way:

Fishing effort for a fleet  = Exploitation level / mean(catchabilities of species targeted by fleet)

Changes in exploitation levels can be made in one of two ways:

* System wide changes to exploitation level: All fleets in the model are impacted by the harvest control rule. The updated fishing effort for each fleet is based on the same level of exploitation and calculated as above.

* Localized changes in exploitation level: Species complexes are associated with fleets. A fleet is associated with a species complex if it is considered the largest exploiter of the complex. Species are still caught by multiple fleets. When a species/complex becomes depleted, management actions (changes in fishing effort) only impact the fleet that primarily targets the species or the species complex that are experiencing depletion. All other fleets continue to harvest at the current rate.

Of course, there is not a one-to-one relationship between stock complex and fishing fleet. Assumptions were made. If there were a one-to-one relationship then management would be simplified greatly

## Discarding

The discarding of landings is implemented in one of two ways depending on the type of management strategy.

* Under a strategy of managing by species complex. Once the proportion of biomass to virgin biomass of a particular species complex falls below the baseline threshold of 20% all species in the complex are discarded
* Under a strategy of managing by species complex but implementing "species protection". Once the proportion of biomass to virgin biomass of a particular species falls below the baseline threshold of 20% only the particular species in the complex are discarded. All others are landed until an addition species falls below the baseline threshold or the entire complex falls below the baseline threshold


### Footnotes

<sup>1</sup> Virgin biomass is calculated (for each species) by running the model in the absence of fishing for a set period of time  after which populations reach an equilibrium. These equilibrium values are then used as inputs to the model.

<sup>2</sup> Since Hydra is an effort driven model, exploitation levels need to be converted to approximate levels of fishing effort.