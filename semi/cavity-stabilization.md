# Cavity Stabilization Techniques (Ultra-stable Lasers)

Entries derived from recent literature and standard techniques. User has authoritative expertise in this area (optical signal transfer and ultra-stable lasers). Status is candidate; suitable for second-layer discrimination.

## tf-s-001 PDH locking as standard method
- type: semi
- statement: The Pound-Drever-Hall (PDH) technique is the dominant active method for locking a laser to a high-finesse Fabry-Pérot reference cavity to achieve ultra-stable operation.
- applicability: Continuous-wave lasers requiring sub-Hz to few-Hz linewidths; requires phase modulation and reflection-based error signal.
- status: candidate
- derived_from: [tf-p-003]
- evidence: Standard in the field since 1983; widely documented in ultrastable laser literature.
- boundaries: Performance ultimately limited by cavity thermal noise and residual environmental perturbations.

## tf-s-002 Thermal Brownian noise as fundamental limit
- type: semi
- statement: Macroscopic reference cavities are ultimately limited by thermal Brownian noise; reductions come from low-loss crystalline coatings, optimized geometry, and temperature control.
- applicability: Room-temperature and cryogenic ULE or similar cavities aiming for 10^{-16} to 10^{-17} fractional instability.
- status: candidate
- derived_from: [tf-p-001]
- evidence: Multiple recent reviews and experimental demonstrations (e.g., crystalline AlGaAs coatings, cubic vibration-insensitive designs).
- boundaries: Other noise sources (vibration, temperature, residual amplitude modulation) can dominate before the thermal limit is reached.

## tf-s-003 Current performance benchmark
- type: semi
- statement: State-of-the-art cavity-stabilized lasers achieve fractional frequency instabilities down to approximately 4×10^{-17}.
- applicability: Best laboratory systems with advanced isolation and coatings; not yet routine for transportable or field systems.
- status: candidate
- derived_from: [tf-s-001, tf-s-002]
- evidence: Recent tutorials and experimental reports (2024–2025).
- boundaries: Long-term drift and operational robustness remain challenges for many applications.

## tf-s-004 Emerging alternatives
- type: semi
- statement: Hollow-core fibre references are emerging as a potentially simpler alternative to traditional ULE cavities, with demonstrated instabilities approaching cavity-based systems.
- applicability: Applications prioritizing compactness or reduced complexity over absolute best performance.
- status: candidate
- derived_from: []
- evidence: Recent experimental demonstration (arXiv 2025).
- boundaries: Long-term predictability and absolute performance still under characterization; not yet a replacement for top-tier cavities.
