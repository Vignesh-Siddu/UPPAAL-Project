# Smart Traffic Intersection using UPPAAL

A formal verification project that models and analyzes a smart traffic intersection using **UPPAAL Timed Automata**. The system coordinates vehicle traffic, pedestrian crossings, and emergency vehicle handling while satisfying critical safety and timing constraints through model checking.

---

## Overview

This project simulates a two-direction traffic intersection consisting of:

- North–South and East–West traffic signals
- Vehicle queues
- Pedestrian crossings
- Emergency vehicle handling
- Traffic light controller
- Environment generator

The model is designed to ensure safe traffic flow while maintaining fairness and prioritizing emergency vehicles when required.

---

## Features

- Timed automata-based traffic intersection model
- Vehicle and pedestrian queue management
- Emergency vehicle prioritization
- Configurable traffic signal timings
- Deadlock-free controller
- Formal verification using temporal logic queries

---

## Technologies Used

- UPPAAL
- Timed Automata
- Temporal Logic
- Formal Verification

---

## System Components

- Traffic Light
- Controller
- Vehicle Queue
- Pedestrian Queue
- Emergency Vehicle
- Environment Generator

---

## Verification

The following properties were verified using UPPAAL:

- No conflicting green traffic signals
- Deadlock freedom
- Safe pedestrian crossing
- Bounded vehicle crossing time
- Bounded pedestrian crossing time
- Maximum green signal duration
- Emergency vehicle servicing
- Vehicle and pedestrian liveness

---

## Project Structure

```
UPPAAL-Project/
│
├── smart_intersection.xml
├── tracetest.xtr
└── README.md
```

---

## Running the Project

1. Install UPPAAL.
2. Open `smart_intersection.xml`.
3. Simulate the model.
4. Execute the verification queries to validate system properties.

---

## Future Improvements

- Adaptive traffic signal timing
- Dynamic traffic density optimization
- Multiple connected intersections
- AI-assisted traffic prediction
- Enhanced emergency vehicle routing