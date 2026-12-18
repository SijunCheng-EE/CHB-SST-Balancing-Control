# CHB-SST-Balancing-Control

Ten MATLAB/Simulink switching models for comparing dc-link voltage balancing and output current sharing in a single-phase cascaded H-bridge (CHB) solid-state transformer (SST). Each module feeds a dual active bridge (DAB) converter connected to a common dc output.

## Benchmark

The ten-module system is rated at 1.2 MW with a 10 kV rms, 50 Hz input and an 800 V output. Module 1 uses an 80 µH transfer inductance, compared with 100 µH in Modules 2–10. The nominal resistive load increases from 300 kW to 1.2 MW at 1.5 s and returns to 300 kW at 3.0 s. Each run lasts 4.5 s of simulated time.

## Control strategies

The method numbers follow the review article. Model filenames retain their original simulation IDs.

| Method | Model | Control strategy |
|:---:|:---|:---|
| I | [x01](models/x01.slx) | Dual-stage voltage and power balancing with direct DAB power feedback |
| II | [x02](models/x02.slx) | Current-sensorless power balancing using active modulation feedback |
| III | [x03](models/x03.slx) | DAB voltage balancing through phase-shift compensation |
| IV | [x09](models/x09.slx) | Output current reference compensation |
| V | [x07](models/x07.slx) | Coordinated current reference allocation |
| VI | [x05](models/x05.slx) | Power-linked predictive control (PLPC) |
| VII | [x08](models/x08.slx) | Feedback exact linearization (FEL) |
| VIII | [x06](models/x06.slx) | Adaptive virtual impedance control (AVIC) with adaptive feedforward |
| IX | [x04](models/x04.slx) | Adaptive droop control |
| X | [x10](models/x10.slx) | Asymmetric decentralized control with virtual capacitance and grid current feedforward |

## Requirements

- MATLAB R2025a and Simulink
- Simscape and Simscape Electrical with Specialized Power Systems
- A supported C/C++ compiler for Accelerator mode

## Run a model

Open the repository root as the MATLAB current folder. Run the following commands in a fresh session. Change the model ID to select another strategy.

```matlab
addpath(fullfile(pwd, 'models'))
mdl = 'x01';
open_system(mdl)
out = sim(mdl, 'SimulationMode', 'accelerator', ...
    'StopTime', '4.5', 'ReturnWorkspaceOutputs', 'on', ...
    'SignalLogging', 'on', 'SignalLoggingName', 'logsout');
out.logsout.getElementNames()
```

Use `'normal'` in place of `'accelerator'` to run without accelerator compilation. Inspect logged signals in `out.logsout`. To save the complete result, run `save([mdl '_out.mat'], 'out', '-v7.3')`.

The 0.25 µs circuit time step produces 18 million steps per run. Allow ample memory and disk space. Simulation outputs and build caches are excluded from this repository.
