# Double Slit Simulations with Coherent and Incoherent Light

These are finite-difference time-domain (FDTD) simulations of the double slit experiment with coherent light, spatially incoherent light and partially spatially coherent light.

The simulations are performed at three different time scales: femtoseconds, picoseconds and microseconds to show the differences between them.

The simulations use the [open source FDTD meep simulator](https://meep.readthedocs.io/en/latest/)

The simulations are stored in [HDF5](https://www.h5py.org/) file format which is very good to store large amounts of data.
Then, the simulation are represented and animated with matplotlib.

Check the [article](https://rafael-fuente.github.io/visual-explanation-of-the-van-cittert-zernike-theorem-the-double-slit-experiment-with-incoherent-and-coherent-light.html) and the [video](https://www.youtube.com/watch?v=5cyzdsd6AOs&list=PLYkZehxPE_IhJDMTJUob1ZbxWhL8AjHDi&index=2) for further explanation of the simulations.


## Installation

Just clone or download the repository. The package requeriments are:

1. meep
2. numpy
3. h5py
4. matplotlib

To install meep follow the guide of the official page: https://meep.readthedocs.io/en/latest/Installation/

## Simulations

To perform the simulations, just run from the command prompt the corresponding Python scripts:

```
python simulation_coherent_femtoseconds.py
```

[![animation](/double_slit_simulations/images/gaussian_femtoseconds.gif)](/double_slit_simulations/simulation_coherent_femtoseconds.py)


```
python simulation_coherent_picoseconds.py
```

[![animation](/double_slit_simulations/images/gaussian_picoseconds.gif)](/double_slit_simulations/simulation_coherent_picoseconds.py)


```
python simulation_incoherent_femtoseconds.py
```

[![animation](/double_slit_simulations/images/incoherent_femtoseconds.gif)](/double_slit_simulations/simulation_incoherent_femtoseconds.py)


```
python simulation_incoherent_picoseconds.py
```

[![animation](/double_slit_simulations/images/incoherent_picoseconds.gif)](/double_slit_simulations/simulation_incoherent_picoseconds.py)

```
python simulation_partially_incoherent_femtoseconds.py
```

[![animation](/double_slit_simulations/images/partially_coherent_femtoseconds.gif)](/double_slit_simulations/simulation_partially_incoherent_femtoseconds.py)


```
python simulation_partially_incoherent_picoseconds.py
```

[![animation](/double_slit_simulations/images/partially_coherent_picoseconds.gif)](/double_slit_simulations/simulation_partially_incoherent_picoseconds.py)


The fastest simulations are the femtoseconds, you can complete them in two minutes.

For the microseconds simulations, you need to run the simulation at least with 10000 samples and averaging them to get a denoised image. This task could take several hours on a personal computer. The smartest approach is taking a sample each time interval equal to the coherence time of the source: λ * λ / (c * Δλ). This is because it is the minimum time to make the electric field change considerably.


These simulations were made for illustration purposes. For a fast method to simulate incoherent/partially coherent light consult the following repository:

[Efficient convolution-based nonparaxial propagation of partially coherent light from extended incoherent sources
](https://github.com/rafael-fuente/fast-incoherent-light-propagation)

Specifically, the following notebook from the above repository enables fast simulation of the double-slit experiment with incoherent light sources:

[Double-slit diffraction with a spatially incoherent source
](https://github.com/rafael-fuente/fast-incoherent-light-propagation/blob/main/Double-slit%20diffraction%20with%20a%20spatially%20incoherent%20source.ipynb)
