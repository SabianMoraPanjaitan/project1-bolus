# project1-bolus

A 3D-printed bolus for radiotherapy, designed from a CT scan and tested in Geant4. A later phase will test machine learning models that predict the dose faster.

**Status:** planning. The code here is still the Geant4 B1 example, set up as a starting point.

The full plan is in [BRIEF.md](BRIEF.md).

## Build and run

Needs Geant4 11.4 with visualization.

```bash
mkdir -p build && cd build
cmake ..
make -j4
./bolus macros/run1.mac
```

## Credit

The starter code comes from the Geant4 basic example B1, copyright of the Geant4 Collaboration, under the [Geant4 Software License](http://cern.ch/geant4/license).
