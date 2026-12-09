# MediTrack Event Queue – CI and Regression Testing

## Project Overview

This repository contains an isolated version of the MediTrack event queue module, developed in Verilog HDL.

The project focuses on improving the reliability of the existing event queue through functional verification, automated regression testing, and continuous integration.

The objective is to ensure that changes to the event queue are tested automatically and that functional errors are detected before they can be integrated into the codebase.

## Project Objectives

- Examine the existing Verilog event queue implementation.
- Investigate important FIFO boundary conditions and potential functional failures.
- Improve the existing testbench with self-checking verification.
- Automate compilation and simulation using GitHub Actions.
- Detect functional regressions through controlled testing.
- Ensure failed simulations produce unsuccessful CI results.

## Project Structure

```text
new_demo/
├── event_queue.v
├── tb_event_queue.v
├── README.md
└── .gitignore
```

The GitHub Actions workflow will be maintained in:

```text
.github/
└── workflows/
    └── ci.yml
```

## Technologies Used

- **Verilog HDL:** Hardware description and event queue implementation.
- **Icarus Verilog:** Compilation and simulation.
- **GTKWave:** Optional waveform inspection.
- **GitHub:** Source code management and version control.
- **GitHub Actions:** Automated continuous integration and regression testing.

## Verification Scope

The verification process will examine the event queue's behaviour under different operating conditions, including:

- Reset behaviour.
- Single and multiple event insertion.
- Event ordering and removal.
- Simultaneous enqueue and dequeue operations.
- Full and empty queue transitions.
- Queue overflow detection.
- Boundary-condition handling.

Additional test cases will be introduced where necessary to improve verification coverage.

## Continuous Integration

GitHub Actions will be configured to automate the verification process whenever changes are pushed or pull requests are created.

The workflow will:

1. Set up the required Verilog simulation environment.
2. Compile the event queue and its testbench using Icarus Verilog.
3. Execute the simulation.
4. Report verification failures.
5. Return an unsuccessful CI status when a test fails.

## Regression Testing

A controlled modification will be introduced to demonstrate that the testbench can detect an incorrect event queue behaviour.

The regression experiment will involve:

1. Running the original implementation to establish a baseline.
2. Introducing a deliberate functional defect.
3. Executing the testbench and observing the failure.
4. Confirming that GitHub Actions detects the failed verification.
5. Restoring the correct implementation and confirming successful verification.

## Project Goal

The final objective is to establish a reliable and repeatable verification process for the MediTrack event queue, ensuring that functional regressions are identified before changes are integrated into the repository.

---

**Project Focus:** Verilog Functional Verification | Regression Testing | Continuous Integration
