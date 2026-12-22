<div align="center">
  <img src="assets/logo.png" alt="QuantumLens Logo" width="200" style="margin-bottom: 20px; filter: drop-shadow(0 0 20px rgba(139, 47, 240, 0.5));">
  
  # QuantumLens
  **A stunning, interactive 3D Bloch Sphere visualizer to explore single-qubit quantum states in real-time.**
</div>

## Live Demo
[View Live Demo](https://quantumlens.onrender.com/)

## About
QuantumLens is an educational web application designed to help students and enthusiasts explore the state space of a single pure qubit. Originally built as coursework, it makes complex amplitudes, relative phase, unitary gate operations and measurement probabilities visible through interactive 3D visualization. A responsive, dark glassmorphic interface combines the Bloch sphere, controls, state readouts and optional AI explanations. The application simulates single-qubit mathematics locally on the server; it does not execute circuits on physical quantum hardware or simulate multi-qubit entanglement, noise or mixed states.

## Features
- **Interactive 3D Manipulation**: Adjust polar angle θ (0–180°) and azimuthal angle φ (0–360°) using synchronized sliders or numeric inputs. Explore the Plotly sphere with an interactive camera, coordinate axes and a state vector arrow.
- **Quantum Gate Simulation**: Apply six single-qubit gates (X, Y, Z, H, S and T) sequentially to the current pure state using Qiskit unitary matrices; the vector and readouts update with each transformation.
- **State Presets & Random Sampling**: Reset to |0⟩, set |+⟩ or |−⟩, or sample a uniformly distributed random pure state on the Bloch sphere.
- **Live Observables**: Display complex amplitudes and exact theoretical Born-rule measurement probabilities in the computational Z basis, X basis and Y basis. No shot-based measurement or collapse is performed.
- **AI Tutoring**: Click **Analyze State with AI** to request a contextual Quick Intuition summary followed by a Mathematical Deep Dive using Groq. The last interaction, state vector, angles and all three probability distributions ground the explanation; simulation and readouts remain available without an AI key.
- **Responsive Interface**: Dark glass panels, desktop/mobile styles, visual button feedback, a landing section and an AI loading indicator.

## Tech Stack
| Layer | Technology |
| --- | --- |
| Web Framework | Dash / Flask |
| 3D Rendering | Plotly |
| Quantum Engine | Qiskit QuantumCircuit / Operator and NumPy |
| External API | Groq REST API via Requests (`llama-3.1-8b-instant`, `llama-3.3-70b-versatile`) |
| State & Styling | Dash dcc.Store, callbacks, HTML/CSS, clientside button feedback |
| Hosting | Render configuration / Gunicorn (WSGI) |

## Architecture
The application follows Dash's reactive client-server architecture: callbacks in `app.py` synchronize sliders and numeric inputs, apply gate actions and presets, and store the current angles, formatted state vector, probabilities and last action in a `dcc.Store`. In `bloch_sphere_logic.py`, NumPy constructs the normalized pure state |ψ⟩ = cos(θ/2)|0⟩ + exp(iφ) sin(θ/2)|1⟩. Qiskit's one-qubit `QuantumCircuit` and `Operator` supply unitary matrices for gate evolution; Pauli expectation values from the density matrix recover Cartesian coordinates and angles. Plotly renders the 3D sphere and state arrow. The Dash callbacks compute Z/X/Y probabilities directly from the amplitudes using the Born rule.

AI explanation is a separate, button-triggered, synchronous request path: the configured Llama 3.1 8B model produces a short intuitive summary (150-token limit) and Llama 3.3 70B consumes that summary plus the current state and probabilities to provide a detailed Markdown explanation. The HTTP calls use 15- and 35-second timeouts respectively, with missing-key and API-error messages. The configured model IDs and availability depend on the Groq service; the mathematical visualization itself does not require external inference.

## Running Locally

1. Clone the repository and navigate into the directory:
   ```bash
   git clone https://github.com/udarshcodes/quantumlens.git
   cd quantumlens
   ```

2. Set up a Python virtual environment and activate it:
   ```bash
   python -m venv venv
   # On macOS/Linux:
   source venv/bin/activate
   # On Windows:
   venv\Scripts\activate
   ```

3. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Configure the AI service (Optional):
   Set the server-side `GROQ_API_KEY` environment variable, or create a local `groq_key.txt` in the project root (ignored by Git). Key lookup uses the environment variable first, then `/etc/secrets/GROQ_API_KEY`, then `groq_key.txt`. Never commit actual keys. Without a valid key, the visualization still works and the AI panel reports that configuration is needed.

5. Run the application:
   ```bash
   python app.py
   ```

6. Open your browser and navigate to `http://localhost:8050`. This command starts Dash in development/debug mode. The included `render.yaml` specifies a production build using `pip install -r requirements.txt`, start command `gunicorn app:server`, and the unsynced `GROQ_API_KEY` environment variable.

## Project Structure
```text
.
├── app.py                     # Main Dash application entry point and UI layout
├── bloch_sphere_logic.py      # Core quantum state math, rendering, and API logic
├── requirements.txt           # Dash, NumPy, Qiskit, Plotly, Gunicorn and Requests
├── render.yaml                # Render build, WSGI start and environment configuration
├── README.md                  # Project documentation
├── LICENSE                    # Project license file
└── assets/
    ├── custom.css             # UI styling overrides for sliders and buttons
    ├── responsive.css         # Mobile and tablet responsiveness styles
    ├── hero_bg.png            # Background image for the landing section
    ├── logo.png               # QuantumLens application logo
    └── favicon.ico            # Site favicon
```

## Key Technical Decisions
- **Decoupling UI and Logic**: Separated the Dash reactive components (`app.py`) from the heavy mathematical lifting (`bloch_sphere_logic.py`) to keep the routing layer clean and modular.
- **Handling Coordinate Singularities**: Implemented uniform random sampling on the spherical surface by assigning `cos(theta)` uniformly between [-1, 1] to prevent probability clustering at the poles during state generation.
- **Numeric Stability Checks**: Added value clamping and domain bounding before trigonometric operations (e.g., `arccos(clip(z, -1, 1))`) to reduce trigonometric domain errors from floating-point inaccuracies after successive gate operations.
- **LLM Integration**: Two configured Groq models perform sequential summary and deeper explanation requests only when explicitly requested. The UI indicates loading, but the calls are synchronous; no measured latency improvement is claimed. The LLM is not used to calculate the state or probabilities.
- **Framework Choice**: Dash and Plotly provide reactive Python-native 3D visualization without a separate React or Three.js application. `render.yaml` deploys the exposed Flask WSGI server using Gunicorn. Dependencies are currently unpinned in `requirements.txt`; the repository has no automated test suite or CI workflow.
