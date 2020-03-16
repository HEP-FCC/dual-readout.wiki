# Welcome to Wiki

1. About data formats



```
DRsim - tree from GEANT4 simulation (takes most of the computing time), indeed contains lowest-level detector response and variables.
└─DRsimEventData
   ├─event_number - idx of event generated per file
   ├─towers - branch for towers
   │  ├─towerTheta<int,float> - Theta idx (first) and Theta (second) of each tower
   │  ├─towerPhi<int,float> - Phi idx (first) and Phi (second) of each tower
   │  ├─numx & numy - # of rows & columns of fibers implemented in the tower
   │  ├─innerR - inner radius in mm (distance from the origin to front-end) of the tower
   │  ├─towerH - tower height in mm
   │  ├─dTheta - size of the angle (at the origin) that each tower takes in Theta direction
   │  └─SiPMs - sub-branch of SiPMs that the tower has.
   │    ├─count - # of photoelectron counted by the SiPM
   │    ├─SiPMnum - idx of SiPM inside a tower
   │    ├─x & y - the row & column where the SiPM is located. That is, x = SiPMnum/towers.numy, y = SiPMnum % towers.numy
   │    ├─pos<float,float,float> - global position (x, y, z) of the SiPM in mm
   │    ├─timeStruct<<float,float>,int> - time structure of photoelectrons recorded at the SiPM
   │    │  ├─first<float,float> - lower & higher edge of a timing bin in ns
   │    │  └─second<int> - # of photoelectrons recorded at the SiPM during the timing bin
   │    └─wavlenSpectrum<<float,float>,int> - wavelength spectrum of photoelectrons recorded at the SiPM
   │       ├─first<float,float> - lower & higher edge of a wavelength bin in nm
   │       └─second<int> - # of photoelectrons recorded at the SiPM within the wavelength bin
   ├─Edeps - MC truth energy deposit information provided by GEANT4 recorded at a tower
   │  ├─Edep - total energy deposit in the tower
   │  ├─EdepEle - energy deposited by electrons
   │  ├─EdepGamma - same by gammas
   │  ├─EdepCharged - same by charged particles except electrons
   │  └─iTheta & iPhi - index of the tower in Theta & Phi direction
   ├─leaks - GEN level particle information of leaked particles
   └─GenPtcs - GEN level particle information of generated (primary) particles
```


```
 Reco - tree after reconstruction (calibration is applied)
 └─RecoEventData
   ├─E_C - Total cerenkov channel energy in an event
   ├─E_S - Total scintillation channel energy in an event
   ├─E_Scorr - Total light attenuation corrected scintillation channel energy in an event
   ├─E_DR - Total dual-readout corrected energy in an event
   ├─E_DRcorr - Total dual-readout corrected energy with light attenuation correction as well in an event
   ├─n_C - total # of photoelectrons detected at Cerenkov channel in an event
   └─n_S - same with scintillation channel
      ├─towers - same information as above, but per tower
      └─fibers - reco-level information gained by a fiber/SiPM
        ├─IsCerenkov - true if Cerenkov fiber, else false
        ├─E - recorded energy of a fiber (calibration applied)
        ├─Ecorr - same with E (Cerenkov channel), or light-attenuation corrected energy (scintillation channel)
        ├─n - # of photoelectrons
        ├─t - the time when # of detected photoelectron is maximum
        ├─x & y - the row & column of the fiber
        ├─depth - estimated depth of a incident particle, according to the timing information
        └─pos - global position of SiPM in mm
```


