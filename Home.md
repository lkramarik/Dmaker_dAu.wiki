## Datasets:
### dAu200_production_2016  (P17ib)
Number of events: 369 688 099

Number of files: st_physics: 53 884, st_physics_adc: 6 728

Out of HPSS: st_physics + st_physics_adc: 10 945, that is 41 000 000 of events


## Cuts to be set and currently set:
 vz = 6.0

 vzVpdVz = 3.0

nHitsFit = 15

nSigmaPion = 3

nSigmaKaon = 2.5

cosTheta = 0.4 - minimum

dcaDaughters = 0.02 - maximum

decayLength = 0.003 - minimum

minMass = 0.6

maxMass = 2.6

## Triggers:

### Set 01:

VPD-5 //3

BHT1-VPD-10 //15

BHT2-VPD-30 //16

VPD-5 //530003

BHT1-VPD-10 //530201

BHT2-VPD-30 //530202 

BHT3 //530213

### Set 02:

Set 01 +

highMult-VPD-5 //6

highMult2-VPD-5 //7

highMult-VPD-5 //530101

highMult2-VPD-5 //530102

## My data-paths (runlists)

Analyzed Set 01: 00 (4400 files), 03, NFS

Analyzed Set 02: 01, 02

Total analyzed files, for Set 01 + Set 02:  44 000
