Predation mortality, often termed M2, is in the same form as implemented in Multispecies Virtual Population Analysis (MSVPA, Magnuson 1995)

There are several components required to estimate M2:

* The foodweb. The foodweb can be represented as a binary matrix defining predator prey relationships. With predators on one axis and prey on another, the cells of the matirx are filled with either 1's (representing predator eats prey) or 0's (they don't). See the [hydradata](https://github.com/NOAA-EDAB/hydradata/) package for a graphical representation of the foodweb.
* Size preference function: For each predator-prey interaction the predator has a preference for prey sizes based on its own size
* Intake rate: Annual food intake rate. A function of
    + Gastric evacuation rate as a function of temperature
    + Mean stomach weight of predator

[next -> Fishing](https://github.com/NOAA-EDAB/hydra_sim/wiki/Fishing)