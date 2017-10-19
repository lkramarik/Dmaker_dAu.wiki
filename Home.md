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

Analyzed Set 01: 00 (4400 files), 03, NFS

Analyzed Set 02: 01, 02

Total analyzed files, for Set 01 + Set 02:  44 000

## LOG

**10.10.2017**
Spracovanie P17id:
34 000 rozdelenych po 5 000, od 0 po runs_filename_local_P17id_full_xrootd_6.
NTuples mam zo setov: 0,1,2,3,4,5,6 => trigger Set 01

**20.7.2017**

Skusil som pustit na _runs_path_05_ bez cutov, ktore suvisia s polohou PV - tj. viac otvorit cuty na vzdialenosti (pion a kaon DCA, D decay length). 
Bez signalu, nieco zvlastne okolo 1.82 GeV.

**21.7.2017**

Zmena v StPicoDpmAnaMaker - zakomentovanie:
`//        if( !mHFCuts->isHybridTOFHadron(kaon, mHFCuts->getTofBetaBase(kaon), StHFCuts::kKaon) ) continue;`
Pustene opat na _runs_path_05_, s rovnakymi cutmi ako 20.7.2017. Nic....
Zakomentovanie sposobilu zmenu najdenych kandidatov v ntp o 2.5%, po cutoch na signal ziadna zmena.

Pridanie `D_mass_US` a `D_mass_LS` do NTuples z StPicoDpmAnaMaker.cxx.
Uprava float `cosThetaMin = 0.99` - nema zmysel mat tam volnejsi cut, je to len ZZE.

**9.8.2017**

Povolene vsetky cuty, aby bolo co najviac parov - `ntp_03082017.root`.

Potom porovnanie D0 makera z povodneho kodu a Dpm makera. `StKaonPion` vs. `StHFPair`:
- je to to iste, az na to, ze v StHFPair je moznost volby `bool const useStraightLine`
- v StKaonPion sa pouziva automaticky `kTRUE`, to iste som nastavil v `StPicoDpmAnaMaker`
- vdaka tomu zvysenie statistiky parov o priblizne 25% :+1: 



