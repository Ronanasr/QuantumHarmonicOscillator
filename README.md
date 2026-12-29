# Quantum Harmonic Oscillator Simulation

A Jupyter notebook that simulates the one-dimensional quantum harmonic oscillator in Python with QuTiP.

![Time evolution of the position expectation value](Animations/qho_animation.gif)

## What it does

- Builds the Hamiltonian H = a†a + 1/2 (units ħ = m = ω = 1) in a truncated Fock space with 20 states
- Plots the position-space probability densities of the first four energy eigenstates
- Evolves a coherent state (α = 2) in time and plots ⟨x⟩ and ⟨p⟩
- Animates ⟨x⟩ over time

## Physics

The energy levels are E_n = n + 1/2. For a coherent state with real α, the expectation values follow the classical motion:

⟨x⟩(t) = √2 α cos(t),  ⟨p⟩(t) = −√2 α sin(t)

## How to run

```bash
git clone https://github.com/Ronanasr/QuantumHarmonicOscillator.git
cd QuantumHarmonicOscillator
pip install -r requirements.txt
jupyter lab quantum_harmonic_oscillator_simulation.ipynb
```

## Limitations

The Fock space is truncated at 20 states, so results are accurate only for low energies and small α.

## Author

Rona Nasr Esfahani, M.Sc. Physics student, University of Cologne

## License

MIT License, see [LICENSE](LICENSE).
