# Dark-Matter-Wind-Nested-Masses
Checking and extending recent Kavli IPMU proposals for detecting light dark matter with nested test masses

# When dark matter scatters strongly off nested test masses

**Author: Thomas Doherty, with computational and theory assistance from Claude (Anthropic) and Codex (OpenAI)**

**Status.** Awaiting expert review. Every result below is new and unconfirmed unless marked as known. The results were checked numerically against independent calculations and controls. No experimental data were reanalysed.

---

## The question

Very light dark matter behaves like a wave. As the Earth moves through it, that wave scatters off ordinary matter and pushes on it, like a faint wind. A recent paper with a Kavli IPMU co-author [1] noticed that the MICROSCOPE satellite carries two test masses, one nested inside the other, and used them as a detector for this wind. Its limits reach about $10^{-52}$ cm² at a dark-matter mass of 5 meV.

That calculation uses the **weak-scattering (first Born) approximation**. It treats each mass as if the wave passed through it almost undisturbed. From this it concludes that the difference in acceleration between the two masses vanishes at long wavelengths.

At the cross sections where the limits are set, the dark matter's potential energy inside platinum is roughly ten times its kinetic energy. The wave is not passing through undisturbed. This project asks what changes when the scattering is solved exactly, and what new measurements become possible as a result.

**Summary of results**

|Result|Status|
|---|---|
|An exact rule for how the wind force is shared between nested bodies|New, unconfirmed|
|The weak-scattering formula fails near the published MICROSCOPE limits, and the true signal depends on the sign of the coupling|New, unconfirmed|
|Screening thresholds quoted in an earlier torsion-balance paper appear inconsistent with that paper's own equations|New, unconfirmed|
|Comparing a target with a half-density copy cancels the weak-scattering signal and reveals the coupling's sign|New, unconfirmed|
|A tuned resonance in a nested shell could measure the dark matter's speed distribution, including direction|New, unconfirmed|
|An acoustic analogue: minimising total drag moves the remaining force entirely onto one body|New, unconfirmed|

## 1. How the force is shared between nested bodies

When a slow wave scatters off several bodies at once, the total force is a textbook result: it is set by the scattering length $a$, the effective size of the whole target as the wave sees it. The question here is how that total is divided between the bodies.

**Result.** At long wavelength, and exactly in the strength of the coupling, the force on body $i$ is

$$F_i \propto 4\pi k\, a\, Q_i,\qquad \sum_i Q_i = a.$$

Each $Q_i$ is a "screening charge". It is built from two static solutions, a monopole and a dipole, so it can be computed without solving the full scattering problem. When the scattering is weak, $Q_i$ reduces to each body's own weak-scattering length, and the formula of [1] is recovered.

**The dipole part matters.** Leaving it out gives errors of 34–156%.

**Checks.** The rule agreed with an exact partial-wave solver to about $10^{-5}$ across several two- and three-shell configurations, including attractive and mixed-sign couplings. The total force matched the far-field momentum transfer to $10^{-11}$.

## 2. Why the weak-scattering formula fails at the MICROSCOPE limits

In the exact calculation the outer mass partly shields the inner one. This adds a term to the acceleration difference that does not vanish at long wavelength. The weak-scattering term, by contrast, shrinks as $(kR)^2$. Writing $D$ for the fractional acceleration difference,

$$D = \alpha k^2 + \beta U + \cdots$$

where $U$ is the strength of the potential inside the masses. The first term is the weak-scattering result. The second is new and changes sign with the coupling.

For the real MICROSCOPE cylinders, the weak-scattering result is only valid when the potential divided by the kinetic energy is well below about 6.6 (SUREF) or 10 (SUEP). This condition does not depend on the size of the bodies. The approximation can fail for the *difference* between the two masses while still being accurate for each mass on its own.

**Exact signal divided by the weak-scattering prediction** (SUREF, cylinders, 300 km/s, cross section $10^{-52}$ cm²)

|Dark-matter mass|Repulsive coupling|Attractive coupling|
|---|---:|---:|
|1 meV|−21|+30|
|3 meV|−1.45|+4.3|
|5 meV|+0.12|+2.2|
|10 meV|+0.78|+1.3|

**Consequences**

- The weak-scattering formula cannot distinguish a repulsive from an attractive coupling. The exact signal can.
- At 5 meV, a repulsive coupling makes the limit about 2× weaker. Averaged over the dark-matter speed distribution, the signal crosses zero almost exactly at the published limit. An attractive coupling makes the limit about 2× stronger.
- At 1 meV, the limits shift by factors of roughly 10–50.
- Above about 20 meV the two calculations agree to within 10–20%.

These figures rescale the published sensitivity from one point. They are not a reanalysis of MICROSCOPE data.

## 3. The earlier torsion-balance limits

An earlier paper from the same group [2, 3] sets limits with torsion balances and states the cross section above which weak scattering stops being reliable in air and in iron. Rederiving these thresholds from the paper's own interaction, by two independent routes, gives much smaller values.

At 10 meV and speed $10^{-3}c$:

|Medium|Published threshold|Recalculated|
|---|---:|---:|
|Air|$6\times10^{-40}$ cm²|$1.0\times10^{-44}$ cm²|
|Iron|$2\times10^{-47}$ cm²|$2.3\times10^{-52}$ cm²|

The iron values differ by a factor of about 86,000. The cause of the discrepancy is not known.

For the test bodies themselves, the correction is smaller than this suggests. At 30 meV the weak-scattering result is within about 11% at the experiment's sensitivity. The paper already notes that the beryllium–titanium signal cancels near 50 meV. What is new is that **the cancellation point moves with the coupling**. At $10^{-48}$ cm² it lies at about 62 meV with weak scattering, 61 meV with exact repulsive scattering and 51 meV with exact attractive scattering (for one of the two radius models). Near 60 meV an attractive coupling can reverse the predicted sign. The enclosure walls and the real apparatus geometry would need to be modelled before revised limits could be stated.

## 4. Measuring the sign of the coupling

Current searches cannot tell whether dark matter is attracted to or repelled by ordinary matter. A simple comparison removes the weak-scattering signal completely.

Take a target and an otherwise identical copy whose density is scaled by $t$, for example $t = 1/2$. The weak-scattering force scales as $t^2$ and the mass as $t$, so the quantity

$$Z = A(1) - \frac{A(t)}{t}$$

cancels the weak-scattering acceleration at every speed. What remains is the beyond-weak part, which is odd in the coupling.

**Result.** For the drag on a whole target at long wavelength, up to the first attractive resonance:

- **negative $Z$ means repulsion**;
- **positive $Z$ means attraction**.

This follows from a positivity property of the static scattering equation. It held in 2,000 randomised checks on uniform spheres. Counterexamples appear beyond the first resonance, as the proof predicts, and the same sign rule does not hold in general for the difference between nested masses.

## 5. A dark-matter speed spectrometer

The first resonance of a nested shell has an obvious use: it amplifies the signal. A second resonance, associated with the dipole wave, turned out to be more useful.

Near the dipole resonance, the inner and outer shells feel large forces in opposite directions, much larger than the total drag. The size of the outer shell selects which dark-matter speed is resonant.

|Configuration (0.1 meV)|Acceleration difference|
|---|---:|
|Original spherical geometry|$4.5\times10^{-10}$ cm/s²|
|Tuned to the first (monopole) resonance|$7.4\times10^{-8}$ cm/s²|
|Tuned to the dipole resonance|$9.5\times10^{-6}$ cm/s²|

That is about 21,000 times the original signal.

**Result.** Scanning the outer radius measures the **directional** part of the speed distribution at each speed, including its sign. An isotropic component is invisible.

**Test.** Two simulated streams moving in opposite directions, at 230 and 440 km/s, were injected. Both speeds were recovered. The reconstructed distribution correlated with the injected one at 0.999, against at most 0.57 in 1,000 shuffled controls. This was a noiseless forward check.

**The catch.** At 0.1 meV a single speed is resolved over a radius range of only about 0.13 µm, equivalent to a density tolerance of about 7 parts per million. This is a theoretical concept. Its experimental feasibility is open.

## 6. An acoustic analogue

The same mathematics describes sound waves pushing on layered particles. Acoustic designs that cancel the total radiation force on a particle are already known [4].

Consider a fluid core and a fluid shell separated by a gap, with matched density and no losses. At low frequency the core and shell are pushed in opposite directions, with forces growing as $k^6$, while their sum grows only as $k^8$.

**Result.** Tuning the shell to minimise the total drag leaves nearly all the remaining force on the core. Tuning the core instead leaves it on the shell. **The same minimum total drag can hide two completely different internal force distributions.** A small net force is therefore a poor guide to the stress inside a layered particle.

This held in 80 randomised geometries and 13 optimisation tests.

## What is known and what is new

**Known.** The total force law $\propto 4\pi k a^2$ is textbook. The first-order shielding coefficient in Section 2 matches one derived by Banerjee & Brzeminski [5] for a different, static force ($-0.950$ there, $-0.949$ here). Exact scattering off single or separated spheres [6, 7], higher partial-wave resonances [7], the effective-range identity [8], directional dark-matter detection [9] and the acoustic force density [10] are all established.

**New (unconfirmed).** The exact force-sharing rule. Its use to show that the weak-scattering differential fails at the MICROSCOPE limits, with cylinder coefficients and the coupling-sign dependence. The torsion-balance threshold discrepancy and the moving cancellation point. The density-scaling sign test. The dipole-resonance speed spectrometer. The acoustic load-exchange result. Targeted literature searches found no direct match for any of these.

## Limits

- The cylinder results use a long-wavelength approximation, accurate to about 20% up to 5 meV. There is no full three-dimensional finite-wavelength solution for cylinders.
- The satellite (about 300 kg) and the real housing geometry are not modelled.
- Changes to published limits are rough recalibrations from a single published point, not reanalyses of experimental data.
- The resonator and acoustic results assume ideal, lossless, perfectly concentric systems.
- None of this has been reviewed by an outside expert.

## Open questions

1. **Breaking the symmetry.** Slightly deforming the resonator should split the dipole resonance into directional modes. Could that give a full three-dimensional velocity measurement?
2. **Self-calibration.** Could the monopole and dipole resonances together determine the unknown coupling strength while also measuring the velocity distribution?
3. **The torsion-balance enclosure.** Does modelling the real enclosure change the interpretation of the existing limits?
4. **A laboratory test.** The acoustic prediction could be tested cheaply and would check the underlying force-sharing mathematics directly.

## References

1. [MICROSCOPE as a dark-matter-wave interferometer](https://arxiv.org/pdf/2606.07008), arXiv:2606.07008 (2026).
2. Matsumoto et al., [Torsion balances and sub-eV dark matter](https://arxiv.org/pdf/2506.07763), arXiv:2506.07763.
3. [Phys. Rev. Lett. **136**, 121803](https://doi.org/10.1103/8lbh-lblh) (published version of [2]).
4. Leão-Neto et al., [Phys. Rev. Applied **6**, 024025](https://doi.org/10.1103/PhysRevApplied.6.024025) (2016).
5. Banerjee & Brzeminski, [EP-preserving wake force](https://arxiv.org/pdf/2611.00200), arXiv:2611.00200.
6. Gan et al., [Matter effects](https://arxiv.org/pdf/2504.11522), arXiv:2504.11522.
7. Gan & Xu, [Non-reciprocal background forces](https://arxiv.org/pdf/2612.17532), arXiv:2612.17532.
8. Hammer & Lee, [Effective range expansion](https://arxiv.org/pdf/1002.4603), arXiv:1002.4603.
9. [Directional axion detection](https://arxiv.org/abs/1806.05927), arXiv:1806.05927.
10. Karlsen et al., [Acoustic force density](https://arxiv.org/pdf/1605.06089), arXiv:1605.06089.

Text licensed under CC BY 4.0.
