This is the project page for setting up a Fast Radio Burst detection system at Custer Observatory.

### About FRBs

For a primer on FRBs, see Jeffrey Lichtman's [radio burst primer](https://github.com/CusterRadioObservatory/FRBs/blob/master/Burst%20Primer.pdf).

One FRB in particualr, FRB121102, has been observed to repeat. [This](https://arxiv.org/pdf/1701.01098.pdf) paper by Chatterjee et. al. localizes the source at Right Ascension 5h 31m 58.70s, declination +33°08'52.5" and describes the discovery of a likely optical counterpart. This is located near M36, in the constellation Auriga.

For additional reading, see [here](https://github.com/CusterRadioObservatory/FRBs/wiki/FRB-Papers).

### Project Objective

Ongoing observation of the FRB121102 source location at 1.7GHz in the vein of detecting additional bursts. Raw signal data should be saved and catalogued for ongoing analysis.


### System design

The initial goal is to repurpose the 2.5m dish at Custer observatory for the FRB program. 

A tentative schematic of this system is below. As of 3/6/17 I consider it out of date, as pathfinder work to date has indicated the need for a more powerful PC than a single board computer will provide. Would like to look into connecting some kind of long-range USB to but the SDR receiver right at the dish but keeping the PC on the rack in the radio room. It would be particularly nice to implement this in a way that we don't need any more lines run than what's already in the ground. A laser transceiver, for example, would permit an arbitrary number of USB connections and the coax would be used for low voltage power only. 

 ![FRB Detection System Diagram](https://github.com/CusterRadioObservatory/FRBs/blob/master/FRB_Dish_System_Diagram.png)