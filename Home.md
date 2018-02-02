## Datasets:
### dAu200_production_2016  P17ib
Number of events: 369 688 099

Number of files: st_physics: 53 884, st_physics_adc: 6 728

Out of HPSS: st_physics + st_physics_adc: 10 945, that is 41 000 000 of events

Number of events in analysed files: 170 000 000

Events after cuts on event (trigger, vz, vzvpd):  110 000 000

### dAu200_production_2016  P17id
Number of events: in production, till now: 238 057 858

Number of files: st_physics: -, st_physics_adc: -, total: 32 756 - all of them analysed

Out of HPSS: st_physics + st_physics_adc: 32 526 files (all of them on "local" nodes)

Number of events in analysed files: 174 000 000

Events after cuts on event (trigger, vz, vzvpd):  112 000 000

## starRoot version

Working on: SL17b, SL17d

starRoot version is set in:

`StRoot/macros/runPicoDpmAnaMaker.C`

`starSubmit/submitPicoHFMaker.csh`




## Cuts to be set and currently set:
Cuts are set as wide as possible.
 vz = 6.0

 vzVpdVz = 3.0

nHitsFit = 15

nSigmaPion = 3

nSigmaKaon = 2.5

`hfCuts->setCutTOFDeltaOneOverBeta(0.05, StHFCuts::kKaon); // v podstate 5 sigma; nastavene = f * (sigmaTOF), sigma TOF je 0.013`

`hfCuts->setCutPtotRangeHybridTOF(0.2,50.0,StHFCuts::kKaon);`

`hfCuts->setCutTOFDeltaOneOverBeta(0.06, StHFCuts::kPion); // v podstate 6 sigma`

`hfCuts->setCutPtotRangeHybridTOF(0.2,50.0,StHFCuts::kPion);`

cosTheta = 0.5 - minimum

dcaDaughters = 0.00 - maximum

decayLength = 9999999 - minimum

minMass = 0.6

maxMass = 2.6

## Triggers:

### Set 01:

ZDC-VPD-5 //`2`

VPD-5 //`3`

highMult-VPD-5 //`6`

highMult2-VPD-5 //`7`

BHT1-VPD-10 //`15`

BHT2-VPD-30 //`16`

BHT3 //`17`

ZDC-VPD-5 //`530002`

VPD-5 //`530003`

highMult-VPD-5 //`530101`

highMult2-VPD-5 //`530102`

BHT1-VPD-10 //`530201`

BHT2-VPD-30 //`530202` 

BHT3 //`530213`


## My data-paths (runlists)



## LOG


**2.2.2018**
Zakomentovane a stane sa nepouzivanym StHFEvent. Ten uklada pole SV a pod., pre mna nepotrebne a nepouzivam to v poslednej verzii.



