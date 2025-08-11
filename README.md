# Capacity-Time Dilation in Quantum Systems

## What We're Doing (Plain English)

**The Core Idea**: A single number N (capacity/demand ratio) controls local clock rate. When computational demand increases (quantum state becomes more complex or "harder to keep updated"), proper time slows down according to:

```
dτ = N dt
```

Where:
- `τ` = proper time (experienced locally)
- `t` = coordinate time (external reference)
- `N = C/D` = capacity divided by demand

When demand D goes up (more complex states, more entanglement, more "work" to maintain), N decreases, and time flows slower locally.

## Our Experiments (Quantum Emulator Tests)

We test this concept through four "Kill Switch" (KS) experiments using IBM Qiskit Aer:

### KS-1: Clock Quadratic Test
**Goal**: Show that a minimal quantum "clock" exhibits quadratic distinguishability for tiny parameter changes.
- Test: Measure Bures distance² between states separated by small angle θ
- Expected: DB² ∝ θ² (universal small-delta behavior)
- **Pass criterion**: DB²/θ² ≈ constant as θ → 0

### KS-2: Motion → Demand Test
**Goal**: In a small lattice, demonstrate that "moving" patterns create higher demand than stationary ones.
- Test: Compare demand proxy D for moving vs stationary excitation patterns
- Expected: Moving patterns → higher local demand D
- **Pass criterion**: D_moving > D_stationary in active regions

### KS-3: Back-Reaction Toy Model
**Goal**: Show observable time dilation when N = C/D feeds back into evolution rate.
- Test: Evolve circuit with gate angles scaled by N each step
- Expected: Higher demand → smaller N → slower evolution → observable differences
- **Pass criterion**: Back-reaction run shows measurable slow-down vs control

### KS-4: Response Kernel Mapping
**Goal**: Map how local demand changes propagate spatially.
- Test: Create local demand "bump", measure ΔlnN at other sites
- Expected: Empirical response function G(r) showing spatial correlations  
- **Pass criterion**: G(r) shows reasonable decay and symmetry

## Why Quantum Emulator?

We're testing **logical relationships**, not hardware effects. Everything runs in IBM Qiskit Aer simulator - no actual quantum device required. This isolates the theoretical concepts from hardware noise and limitations.

## Pass/Fail Philosophy

Each KS test has explicit success criteria. **If it fails, we report failure** - no post-hoc adjustments or excuses. The kill-switch approach keeps us honest about what the theory predicts vs what we observe.

## Quick Start

```bash
# Setup environment
pip install -r env/requirements.txt

# Run tests
pytest -q

# Execute experiments
jupyter nbconvert --to notebook --execute notebooks/01_KS1_clock_quadratic.ipynb
jupyter nbconvert --to notebook --execute notebooks/02_KS2_motion_vs_demand.ipynb
jupyter nbconvert --to notebook --execute notebooks/03_KS3_backreaction_toy.ipynb
jupyter nbconvert --to notebook --execute notebooks/04_KS4_response_kernel.ipynb

# Or run all at once
bash scripts/run_all.sh
```

## Expected Results

- **KS-1**: DB²/θ² ≈ 0.25 for |+⟩ → Rz(θ) evolution
- **KS-2**: Moving patterns show D values 2-5x higher than stationary
- **KS-3**: Back-reaction creates 10-30% slower evolution in high-demand regions
- **KS-4**: Response G(r) decays exponentially with distance, symmetric about source

## Project Structure

```
capacity-time-dilation-qiskit/
├─ README.md                          # This file
├─ docs/                             # Documentation
│  ├─ plain_english_explainer.md     # Detailed concept explanation
│  ├─ experiments_overview.md        # KS-1 through KS-4 details
│  ├─ kill_switches.md              # Pass/fail criteria
│  └─ results_log.md                # Experimental results diary
├─ env/                             # Environment setup
│  ├─ requirements.txt              # Python dependencies
│  └─ environment.yml               # Conda environment
├─ src/                             # Core implementation
│  ├─ capacity_time/                # Main package
│  │  ├─ clocks.py                  # KS-1: Clock state helpers
│  │  ├─ qfi.py                     # QFI/fidelity utilities
│  │  ├─ circuits.py                # Small quantum circuits
│  │  ├─ demand_capacity.py         # D estimation, N = C/D
│  │  ├─ backreaction.py            # KS-3: Feedback loop
│  │  └─ response.py                # KS-4: Spatial response
│  └─ plotting/                     # Visualization utilities
├─ notebooks/                       # Jupyter experiments
│  ├─ 01_KS1_clock_quadratic.ipynb  # Clock quadratic test
│  ├─ 02_KS2_motion_vs_demand.ipynb # Motion vs demand
│  ├─ 03_KS3_backreaction_toy.ipynb # Back-reaction demo
│  └─ 04_KS4_response_kernel.ipynb  # Response kernel mapping
├─ tests/                           # Unit tests
└─ scripts/                         # Automation scripts
```

## Dependencies

- **Python**: 3.11+
- **Quantum**: Qiskit Aer ≥0.13, Qiskit ≥1.1
- **Scientific**: NumPy, SciPy, Matplotlib
- **Utilities**: tqdm for progress bars

## Theory Background

This work explores whether quantum information processing exhibits emergent spacetime-like behavior, where computational "load" creates time dilation effects. The hypothesis connects:

- **Capacity C**: Available computational resources (held constant in emulator)
- **Demand D**: Information-theoretic "cost" to maintain/update quantum state  
- **Time Dilation**: Local clock rate N = C/D modulates evolution speed

If successful, this suggests deep connections between quantum information, computation, and spacetime geometry.

## License

MIT License - see LICENSE file for details.
