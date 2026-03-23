# The Tungsten target Geant4 simulation with a 8 GeV electron beam

Run Geant4 
```
source /cvmfs/sft.cern.ch/lcg/views/LCG_106/x86_64-el9-gcc13-dbg/setup.sh
git clone git@github.com:DAMSA-SW/DAMSA_DMG4.git
mkdir build
cd build
cmake ..
make
python3 makeJop.py
```
## Photon distribution
[Download photon distribution](https://github.com/DAMSA-SW/DAMSA_DMG4/raw/target_photon/output/eBeam_t_photon_E_Theta_Z.pdf)