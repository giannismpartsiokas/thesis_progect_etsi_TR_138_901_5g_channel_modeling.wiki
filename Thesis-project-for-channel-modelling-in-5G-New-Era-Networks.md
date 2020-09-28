remote_theme: owner/name
## Getting started - Scope 

The scope of this project, which is part of my diploma thesis from the School of Electrical and Computer Engineering at National Technical University of Athens (NTUA), is to model the telecommunications channel according to ETSI TR 138 901 Regulation for 5G Networks.

## Software Used
* Matlab version 9.7, R2019b
* Matlab Communication Toolbox
* Matlab Statistics and Machine Learning Toolbox

## The test_simul_5g Function
This is the input function for our simulations.
Although, it has o double role in our setup. Specifically:

1. To provide the input variables for the process function of the simulation,and
2. To run the Monte-Carlo (MC) simulations in order to achieve better results.

If you want to know more about Monte-Carlo simulations and why their use is essential for achieving the best results, please visit the link below:

[Monte - Carlo Method](https://en.wikipedia.org/wiki/Monte_Carlo_method)

### Defining input variables
* `Mt`,`Mr` are the MIMO antenna elements used in the Base Station (BS) and user (UE) equipment. Mt refers to the BS and Mr to the UE.
* `tiers`, are the number of tier layers used in our cellular topology 
* `PRB_max`, is the maximun supportable number of PRB's (Physical Resource Block)
* `subcarriers_per_PRB`, are the subcarriers contained in each PRB.
* `N_subcarriers`, is the number of subcarriers.
* `rrm_type`, is a binary variable used for peaking algorithm for subcarrier allocation. 0 stands for random algorithm and 1 for max SNIR algorithm
* `SNR_req`, is the threshold SNR for every modulation type
* `max_users_per_BS`, is the maximum number of users in each BS
* `PRB_per_MS`, is the number of PRB's in each BS
* `Pt_BS_max`, is the maximum power of transmission
* `MC_repeats`, is the number of MC loops used in the simulation 


