# Project 1: bolus brief

Beam (not final): 6 MV photons.

## Background

1. A medical physicist exports the CT sim.
2. I extrude the bolus from the chest surface.
3. I test it in Geant4.

## Bolus material

3D printed: PETG, PLA or silicone.

## Problems

1. It might take a while (probably won't).
2. I don't have a metric to know if it's accurate or not.

## Main question

How can we make this quicker?

## Accuracy metric (for now)

Gamma index: compares two dose maps and gives the % of points that agree, for example within 3% dose and 2 mm.

- Geant4 vs a real measurement
- ML vs Geant4 (later)

## Hypothesis (draft, models not final)

A machine learning model trained on Geant4 results can predict the dose faster than running Geant4 again.

We test a bunch of models and compare them.

Part 1, predict one number (skin dose):

- Linear regression (start here)
- Polynomial regression
- Random forest
- XGBoost
- Gaussian process
- Small neural network (MLP)

Part 2, predict the whole dose map:

- U-Net
- Attention U-Net or transformer
- Fourier neural operator (FNO)

Compare: error or gamma index vs Geant4, speed, and how many simulations each one needs.

## Steps

Phase 1, bolus in Geant4:

1. Get a CT of a person (public dataset).
2. Extrude the bolus from the anatomy.
3. Define it in Geant4.
4. Run.

Phase 2, machine learning:

5. Make more cases: twist the STL with a script, and change bolus thickness, air gap and beam angle.
6. Run them all in Geant4. This is the training data.
7. Train the models. The trained model is the surrogate.
8. Test on at least 1 different patient the models have never seen.
9. Use it on a new bolus.
10. Done.

## To-do

- [ ] Research phase (before starting the steps)
