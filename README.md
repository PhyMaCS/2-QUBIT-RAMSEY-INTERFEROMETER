# 2-Qubit Ramsey Interferometry & Quantum Magnetometry

Exploration of a two-qubit Ramsey-style interferometric sequence for quantum magnetometry, paired with a learning-based surrogate/fitting workflow.

## Design & Scope
- **Workflow:** Sequence design, pulse framing, and limitations were worked out on paper first; AI was used as a tutor and for syntax/debugging support rather than replacing physical reasoning[span_3](start_span)[span_3](end_span)[span_4](start_span)[span_4](end_span)[span_5](start_span)[span_5](end_span).
- **Scope:** Pedagogical simulation of entangled Ramsey fringes and parameter-fitting prototypes; does not include calibrated hardware drift models, full decoherence/Lindblad dynamics, or certified metrological bounds[span_6](start_span)[span_6](end_span)[span_7](start_span)[span_7](end_span)[span_8](start_span)[span_8](end_span).

## Physics & Protocol Summary
- **Magnetometry goal:** Probes resonance/phase accumulation under a perpendicular drive/field component ($B_{\perp}$) and a parallel component ($B_{\parallel}$)[span_9](start_span)[span_9](end_span).
- **Sequence structure:** Entangles the two qubits, applies a Ramsey-style $\pi/2 - \tau - \pi/2$ pulse structure with a `RZ` phase evolution during the interrogation interval to capture parallel-field torque-like phase shifts, and uses `CX` coupling/uncoupling around the second pulse stage[span_10](start_span)[span_10](end_span)[span_11](start_span)[span_11](end_span).
- **Why 2 qubits:** Lets you inspect joint-state entanglement and correlations across the two-qubit space (and sets up the scaling discussion toward larger entangled probes)[span_12](start_span)[span_12](end_span)[span_13](start_span)[span_13](end_span).
- **Learning layer:** Trains a neural model on user-generated simulation data to retrace Ramsey interference fringes and estimate field parameters ($B_{\parallel}$, $B_{\perp}$) from plausible datasets[span_14](start_span)[span_14](end_span).

