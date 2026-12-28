# 2-Qubit Ramsey Interferometry & Quantum Magnetometry

Exploration of a two-qubit Ramsey-style interferometric sequence for quantum magnetometry, paired with a learning-based surrogate/fitting workflow.

## Design & Scope
- **Workflow:** Sequence design, pulse framing, and limitations were worked out on paper first; AI was used as a tutor and for syntax/debugging support rather than replacing physical reasoning. 
- **Scope:** Pedagogical simulation of entangled Ramsey fringes and parameter-fitting prototypes; does not include calibrated hardware drift models, full decoherence/Lindblad dynamics, or certified metrological. 

## Physics & Protocol Summary
- **Magnetometry goal:** Probes resonance/phase accumulation under a perpendicular drive/field component ($B_{\perp}$) and a parallel component ($B_{\parallel}$). 
- **Sequence structure:** Entangles the two qubits, applies a Ramsey-style $\pi/2 - \tau - \pi/2$ pulse structure with a `RZ` phase evolution during the interrogation interval to capture parallel-field torque-like phase shifts, and uses `CX` coupling/uncoupling around the second pulse stage.
- **Why 2 qubits:** Lets you inspect joint-state entanglement and correlations across the two-qubit space (and sets up the scaling discussion toward larger entangled probes).
- **Learning layer:** Trains a neural model on user-generated simulation data to retrace Ramsey interference fringes and estimate field parameters ($B_{\parallel}$, $B_{\perp}$) from plausible datasets.

![2-qubit Ramsey interferometry fringes and fit](download(1).png)
*Ramsey interference fringes and neural-model fit across swept phase/time parameters *
