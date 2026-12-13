## Hello there 👋

I am a PhD researcher in cosmology at the Institute for Astronomy, University of Edinburgh, and a full member of the ESA Euclid Consortium.

I use weak gravitational lensing, galaxy clustering and the cosmic microwave background (CMB) to test extensions of **ΛCDM**, with a focus on **massive neutrinos** and **dynamical dark energy**. I work on primary cosmology analyses for **Euclid DR1 and DR2** and on cross-correlations between space- and ground-based Stage III and IV surveys.

## Neutrino mass and dark energy

**Do cosmic expansion and the growth of structure point to the same total neutrino mass?**

I use a **geometry–growth split** to separate the information on neutrino mass carried by cosmic distances from that carried by structure growth. I compare the two constraints from weak lensing and galaxy clustering in models with a time-varying dark energy equation of state. I also study how baryonic feedback can mimic the suppression of small-scale matter clustering by massive neutrinos.

I build Fisher forecasts for a Euclid-like survey using two sets of observables.

- **3×2pt** — I combine cosmic shear, galaxy–galaxy lensing and galaxy clustering.
- **6×2pt** — I add the CMB lensing power spectrum and its cross-correlations with galaxy positions and shapes.

I also include primary CMB anisotropies, baryon acoustic oscillations and Type Ia supernovae.

## PyTwinPeaks · 2D cosmic voids

I developed **[PyTwinPeaks](https://github.com/LeonardoMaggiore/PyTwinPeaks)**, an open-source Python pipeline for finding **2D tunnel voids** in weak-lensing maps. It identifies projected matter underdensities directly in the signal-to-noise field of convergence maps. It measures the angular radius of each void, computes the void size function and stacks the tangential shear around the selected centres.

In [Maggiore et al. (2025), A&A 701, A55](https://doi.org/10.1051/0004-6361/202554968), we used ray tracing through DUSTGRAIN-pathfinder light cones ([Giocoli et al. 2018](https://doi.org/10.1093/mnras/sty2465)) to construct convergence maps under Euclid-like survey conditions. We found that **modified gravity** in *f(R)* models deepens the stacked tangential shear profiles, while massive neutrinos make them shallower.

In a preliminary comparison with another 2D void finder, PyTwinPeaks produced deeper, less noisy tangential shear profiles. I’m now using **weak-lensing tomography** to study how void abundances and shear profiles vary with source redshift.

[Source code](https://github.com/LeonardoMaggiore/PyTwinPeaks) · [Example notebook](https://github.com/LeonardoMaggiore/PyTwinPeaks/blob/v1.0.0/notebooks/Tunnel_void_finder.ipynb) · [v1.0.0 on Zenodo](https://doi.org/10.5281/zenodo.25162135) · [Paper on arXiv](https://arxiv.org/abs/2504.02041)

**Tools I use** · Python · [CAMB](https://camb.readthedocs.io/en/latest/) · [BACCO](https://bacco.dipc.org/emulator.html) · [PyCCL](https://ccl.readthedocs.io/en/latest/) · [Cobaya](https://cobaya.readthedocs.io/en/latest/)

<details>
<summary><strong>Other publications and white papers</strong></summary>

- G. Degni et al. (2026). *Voids as probes of 2040s Cosmology: Testing Gravity and Dark Energy with the void-galaxy cross-correlation function*. ESO [Expanding Horizons](https://next.eso.org/call-for-white-papers/) white paper.
- S. Contarini et al. (2026). *Beyond the ΛCDM model: probing the Universe’s Framework with Cosmic Void Counts*. ESO [Expanding Horizons](https://next.eso.org/call-for-white-papers/) white paper.
- E. G. Campari et al. (2021). [Physics Laboratory at Home During the COVID-19 Pandemic](https://doi.org/10.1119/5.0020515). *The Physics Teacher*, 59, 68–71.

</details>

## Contact

[L.Maggiore@sms.ed.ac.uk](mailto:L.Maggiore@sms.ed.ac.uk) · [leo.mgr95@gmail.com](mailto:leo.mgr95@gmail.com)
