Recruitment is implement at the begining of the year and is calculated based on spawning stock biomass (SSB), the recruitment model, and uncertainty. The number of individuals calculated as recruits enter the model in the smallest size class.

## Recruitment models

* Ricker
* Beverton Holt
* Shepherd
* Gamma
* Segmented Linear (eg. Hockey stick)
* Deriso-Schnute
* Average recruitment with deviations

Parameter values for all recruitment options are input as data.

The level of uncertainty applied is based on stock-recruitment analyses performed outside of the model.

## Spawning stock biomass

Spawning stock biomass is calculated based on the number of individuals in each size class<sup>1</sup> that are considered mature.

* Number of individuals in each size class
* Probability of being mature in each size class
    + midpoint of size class interval
    + maturity parameters (input data)
* Average weight of individual in size class

    
## Extreme event provision

There are provisions in the code to allow for extreme spawning events. The idea is that at some point in time the recruitment event would follow an alternative distribution allowing for events much larger in magnitude than the recruitment models described above. This has yet to be implemented

<sup>1</sup> There is an exception for Spiny Dogfish. SSB is calculated from the number of individuals in the largest size class only

[next -> Predation](https://github.com/NOAA-EDAB/hydra_sim/wiki/Predation)