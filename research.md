---
layout:      page
title:       Research
description: >
  Gamma-ray bursts, quantum-gravity phenomenology, and accretion onto black holes and naked singularities.
hide_description: true
permalink:   /research/
---

<!--
  HOW TO EDIT THIS PAGE
  * Each "##" line is a section heading (it also appears in the table of contents).
  * Put figures in the folder  assets/img/research/  and show them with:
        ![Short description](/assets/img/research/my-figure.png)
        Caption text goes here.
        {:.figcaption}
  * Maths: write LaTeX between $$ ... $$
  * Sentences marked ✏️ are suggestions – check them and rewrite in your own words.
-->

My research is in **high-energy astrophysics**, from testing the foundations of physics
with gamma-ray bursts to simulating how matter falls onto compact objects.

* this line will be replaced by the table of contents
{:toc}

## Bayesian analysis of GRB time delays
*Master's thesis (in progress) · Supervisor: RNDr. Jakub Řípa, Ph.D.*

Gamma-ray bursts (GRBs) are the most energetic explosions in the Universe, and their
photons travel billions of light-years before reaching us. If the speed of light depended
slightly on photon energy, as some models of quantum gravity predict, photons of different
energies would arrive at slightly different times. To first order, the expected delay is

$$
\Delta t \simeq \frac{\Delta E}{E_\mathrm{QG}} \, \frac{1}{H_0}
\int_0^z \frac{(1+z')\,\mathrm{d}z'}{\sqrt{\Omega_\mathrm{m}(1+z')^3 + \Omega_\Lambda}},
$$

where $$E_\mathrm{QG}$$ is the energy scale of quantum gravity.
The challenge is to separate such an effect from the delays the burst itself produces at
its source. My thesis applies **Bayesian methods** to GRB time-delay measurements.
✏️ *Add 1–2 sentences on your specific approach or data (e.g. which instrument / GRB sample).*

## Accretion onto black holes vs. naked singularities
*Summer Student Program, Nicolaus Copernicus Astronomical Center (CAMK), Warsaw, 2026*

How does gas fall onto a compact object, and can the accretion flow tell us whether the
object is a black hole or a **naked singularity**, which has no event horizon? I ran
**3D SPH (smoothed-particle hydrodynamics) simulations of Bondi accretion** and compared
the two cases. The classical Bondi accretion rate is

$$
\dot{M}_\mathrm{B} = 4 \pi \lambda \, \frac{G^2 M^2 \rho_\infty}{c_{s,\infty}^3}.
$$

🏆 The poster *Accretion onto Black hole vs Naked singularity* won **1st place** in the
student award at the Student physics lectures, Masaryk University (2026).

**Code:** [bondi-like_accretion on GitHub](https://github.com/alzbetasobichova/bondi-like_accretion-BH-NkS-)

<!-- Add a figure from your simulations, e.g.:
![SPH simulation of Bondi accretion](/assets/img/research/sph-accretion.png)
Density of the accreting gas around a black hole (left) and a naked singularity (right).
{:.figcaption}
-->

## Ray tracing of accretion-disc coronae
*CAMK, Warsaw, 2026*

A general-relativistic **ray-tracing analysis of different coronal geometries** within the
accretion disc, studying how the shape of the hot corona above the disc changes the
light we observe.

## Threshold anomaly in quantum-gravity phenomenology
*Bachelor's thesis · Supervisor: doc. Mgr. Samuel Kováčik, PhD.*

In some approaches to quantum gravity, the relation between a particle's energy and
momentum is slightly modified at very high energies. This shifts the energy **thresholds**
of particle reactions, for example the production of electron–positron pairs when
high-energy gamma rays hit background photons. Such a *threshold anomaly* could make the
Universe more transparent to the highest-energy photons than expected, giving an
astrophysical way to test quantum gravity.

![Pair production: a gamma-ray photon and a background photon collide and create an electron–positron pair](/assets/img/research/pair-production.jpg){:.figure-medium width="859" height="563" loading="lazy"}

Pair production: a high-energy gamma-ray photon collides with a low-energy background photon
and creates an electron–positron pair. Drawing by my friend and colleague **Barbora Hudačková**.
{:.figcaption}

🏆 The poster *Threshold Anomaly effect in Quantum Gravity Phenomenology* won **3rd place**
in the student award at the Student physics lectures, Masaryk University (2025).

## Anomaly detection in Euclid data
*ESA Datalabs Euclid Hackathon, ESAC (European Space Agency), Spain, 2026*

Analysing data from ESA's **Euclid** space telescope on the ESA Datalabs cloud platform,
using the machine-learning tool **AnomalyMatch** to find rare and unusual objects in survey images.

## Posters & presentations

1. **Accretion onto Black hole vs Naked singularity**, poster. Student physics lectures,
   Masaryk University, 10/2026. 🏆 1st place
2. **Threshold Anomaly effect in Quantum Gravity Phenomenology**, poster. Student physics
   lectures, Masaryk University, 10/2025. 🏆 3rd place
