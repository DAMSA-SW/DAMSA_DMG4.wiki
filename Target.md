# The tungsten target Geant4 simulation with a 8 GeV electron beam

Run Geant4 
```
source /cvmfs/sft.cern.ch/lcg/views/LCG_106/x86_64-el9-gcc13-dbg/setup.sh
git clone -b target_photon git@github.com:DAMSA-SW/DAMSA_DMG4.git
cd DAMSA_DMG4
mkdir build && cd build
cmake ..
make
python3 makeJop.py
```
## Photon distribution
![](https://github.com/DAMSA-SW/DAMSA_DMG4/blob/target_photon/output/eBeam_2D_E_Theta_t_photon_E_Theta_Z.png)
* The photon flux as a function of energy and angle is shown. Photons with energies above 1 GeV exhibit a peak around 0.001 rad.


![](https://github.com/DAMSA-SW/DAMSA_DMG4/blob/target_photon/output/eBeam_2D_E_Z_t_photon_E_Theta_Z.png)
* The photon flux as a function of energy and Z position is presented. Photons with energies above 1 GeV are highly localized within 2 mm.


![](https://github.com/DAMSA-SW/DAMSA_DMG4/blob/target_photon/output/eBeam_1D_E_t_photon_E_Theta_Z.png)
* The photon energy distribution.

![](https://github.com/DAMSA-SW/DAMSA_DMG4/blob/target_photon/output/eBeam_1D_Z_t_photon_E_Theta_Z.png)
* The photon flux as a function of Z position indicates that photons with energies below 10 MeV exhibit a peak around 2 cm.
