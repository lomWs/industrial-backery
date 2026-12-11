
# 🏭 Industrial Bakery Automation

![CODESYS](https://img.shields.io/badge/CODESYS-V3.5-orange?style=for-the-badge)
![Factory IO](https://img.shields.io/badge/Factory%20I%2FO-Simulation-0088CC?style=for-the-badge)
![IEC](https://img.shields.io/badge/IEC-61131--3-blue?style=for-the-badge)
![Modbus](https://img.shields.io/badge/Modbus-TCP-green?style=for-the-badge)
![PLC](https://img.shields.io/badge/Programming-PLC-red?style=for-the-badge)

## 📖 Project Overview

This project presents the design and implementation of a PLC-based
automation system for a simulated industrial bakery production line.

The control system was developed using **CODESYS V3.5** and integrated
with **Factory I/O** through the **Modbus TCP** communication protocol.

The production line manages the manufacturing process, from raw
material preparation to automated warehouse storage, including
weighing, water dosing, sorting, fermentation, baking, packaging
and product transportation.

The main objective of this project is to develop a modular,
maintainable and scalable industrial control architecture based
on IEC 61131-3 programming languages and finite state machines.

---
### Production Line Overview

<!-- Upload an image to media/production-line.png
and uncomment the following line:

![Production Line](media/production-line.png)

-->
<img width="1343" height="298" alt="image" src="https://github.com/user-attachments/assets/c4d86225-572a-406c-b001-fb2dad72e001" />

---

## 🎯 Project Objectives

- Design a complete PLC-based industrial automation system.
- Implement a modular and hierarchical software architecture.
- Coordinate multiple production stations within a single PLC task.
- Develop deterministic control sequences using finite state machines.
- Implement recipe-based raw material dosing.
- Manage communication between the PLC and the simulated plant.
- Prevent process congestion through station interlocks.
- Implement automated product handling and warehouse management.
- Improve software readability, maintainability and reusability.

---

## ⚙️ Production Line

The industrial bakery is divided into four interconnected
production stations.

```mermaid
flowchart TD
    A["Station 1 - Weighing and Water Dosing"]
    B["Station 2 - Sorting and Fermentation"]
    C["Station 3 - Baking and Packaging"]
    D["Station 4 - Transport and Storage"]

    A --> B --> C --> D

    style A fill:#EA7317,color:#fff,stroke:#EA7317
    style B fill:#0088CC,color:#fff,stroke:#0088CC
    style C fill:#EA7317,color:#fff,stroke:#EA7317
    style D fill:#0088CC,color:#fff,stroke:#0088CC
```

### Station 1 — Weighing and Water Dosing

Responsible for raw material preparation and recipe management.

**Main functionalities:**

- Flour weight measurement.
- Conversion of raw sensor data into physical quantities.
- Recipe-based water volume calculation.
- Water flow integration.
- Tank level monitoring.
- Batch release management.
- Timeout and fault handling.

<!-- INSERT STATION 1 VIDEO HERE -->
<img width="1900" height="1034" alt="image" src="https://github.com/user-attachments/assets/b518bcf7-c338-4916-bf8d-7951620427de" />


### Station 2 — Sorting and Fermentation

Responsible for product classification and intermediate accumulation.

**Main functionalities:**

- Vision sensor data acquisition.
- Color-based product classification.
- Automatic diverter control.
- Independent conveyor management.
- Fermentation buffer management.
- Timed fermentation sequence.
- Upstream production interlocking.

<!-- INSERT STATION 2 VIDEO HERE -->
<img width="1861" height="1036" alt="image" src="https://github.com/user-attachments/assets/9ea19442-ad25-4e53-b461-bcb14f73c781" />
<img width="1872" height="1040" alt="image" src="https://github.com/user-attachments/assets/43c52e13-decf-4252-8a46-e21b5344ee2e" />



### Station 3 — Baking and Packaging

Responsible for baking and automated product packaging.

**Main functionalities:**

- Oven control and status monitoring.
- Automated pick-and-place sequence.
- Gripper and actuator management.
- Product counting.
- Packaging into groups of three products.
- Synchronization with downstream transportation.

<!-- INSERT STATION 3 VIDEO HERE -->
<img width="1872" height="1040" alt="image" src="https://github.com/user-attachments/assets/d890cb3a-4b80-4208-864f-574a8ae39358" />


### Station 4 — Transportation and Warehouse

Responsible for final product transportation and automated storage.

**Main functionalities:**

- Management of six roller conveyors.
- Pallet transportation and positioning.
- Automated stacker crane control.
- Sequential warehouse position assignment.
- Management of 54 storage positions.
- Warehouse occupancy tracking.
- Warehouse-full condition management.

<!-- INSERT STATION 4 VIDEO HERE -->
<img width="1952" height="1047" alt="image" src="https://github.com/user-attachments/assets/7c793e72-297a-4d01-85ed-75d69c6640e2" />


---

## 🧠 Software Architecture

The PLC software follows a hierarchical and modular architecture.

The main program, `PLC_PRG`, acts as the central coordinator
of the production line and is executed within a cyclic task
with a period of **20 ms**.

Each production station is managed by a dedicated sequence
function block, which coordinates lower-level function blocks
responsible for individual machines and processes.

```mermaid
flowchart TD
    TASK["MainTask - 20 ms"] --> MAIN["PLC_PRG"]

    IO["GVL_IO"] <--> MAIN
    PARAM["GVL_PARAM"] -.-> MAIN

    MAIN --> BTN["FB_BUTTONS"]
    MAIN --> S1["FB_STATION1_SEQUENCE"]
    MAIN --> S2["FB_STATION2_SEQUENCE"]
    MAIN --> S3["FB_STATION3_SEQUENCE"]
    MAIN --> S4["FB_STATION4_SEQUENCE"]

    S1 --> W["FB_WEIGHT_STATION"]
    S1 --> D["FB_WATER_DOSING"]

    S2 --> SORT["FB_SORTING_STATION"]
    S2 --> FERM["FB_BUFFER_FERMENTATION"]

    S3 --> OVEN["FB_OVEN"]
    S3 --> ROBOT["FB_PICKANDPLACE"]

    S4 --> ROLL["FB_ROLLERS"]
    S4 --> STORE["FB_STORAGE"]

    FIO["Factory I/O"] <-->|Modbus TCP| IO

    style MAIN fill:#EA7317,color:#fff
    style S1 fill:#0088CC,color:#fff
    style S2 fill:#0088CC,color:#fff
    style S3 fill:#0088CC,color:#fff
    style S4 fill:#0088CC,color:#fff
```

### Architectural Design Choices

| Design choice | Purpose |
| :--- | :--- |
| Modular architecture | Divide the production process into independent software modules. |
| Hierarchical function blocks | Separate station coordination from equipment-level control. |
| Encapsulation | Maintain internal states and expose explicit input/output interfaces. |
| Finite state machines | Implement structured and predictable process sequences. |
| Cyclic execution | Evaluate all station logic within a common 20 ms PLC task. |
| Global variable lists | Separate process signals and shared parameters from control logic. |
| Interlocking | Coordinate adjacent stations and prevent process congestion. |
| Mixed programming languages | Use the most suitable IEC 61131-3 language for each control function. |

This architecture reduces coupling between software components
and simplifies debugging, maintenance and future extensions.

---

## 📂 CODESYS Application Structure

The following tree represents the internal organization
of the PLC application.

```text
Application
│
├── PLC_PRG
├── FB_BUTTONS
├── GVL_IO
├── GVL_PARAM
│
├── Station 1
│   ├── FB_STATION1_SEQUENCE
│   ├── FB_WEIGHT_STATION
│   └── FB_WATER_DOSING
│
├── Station 2
│   ├── FB_STATION2_SEQUENCE
│   ├── FB_SORTING_STATION
│   └── FB_BUFFER_FERMENTATION
│
├── Station 3
│   ├── FB_STATION3_SEQUENCE
│   ├── FB_OVEN
│   └── FB_PICKANDPLACE
│
└── Station 4
    ├── FB_STATION4_SEQUENCE
    ├── FB_ROLLERS
    └── FB_STORAGE
```

### Main Software Components

| Component | Responsibility |
| :--- | :--- |
| `PLC_PRG` | Central coordination and execution of station function blocks. |
| `FB_BUTTONS` | START, STOP and RESET command management. |
| `GVL_IO` | Global sensor and actuator interface. |
| `GVL_PARAM` | Shared process parameters, recipes and timing constants. |
| `FB_STATIONx_SEQUENCE` | Coordination of individual production stations. |
| Equipment function blocks | Implementation of machine-specific control logic. |

---

## 🔄 Control Strategies

### Finite State Machines

Finite state machines are used to describe sequential
industrial processes.

Each process is divided into discrete operating states,
with transitions determined by:

- Sensor feedback.
- Timer expiration.
- Process conditions.
- Operator commands.
- Equipment availability.
- Interlocking signals.

The following diagram illustrates the general control pattern.

```mermaid
stateDiagram-v2
    [*] --> Idle

    Idle --> Running: Start and conditions satisfied
    Running --> Waiting: Waiting for process conditions
    Waiting --> Running: Conditions satisfied
    Running --> Completed: Sequence completed
    Completed --> Idle

    Running --> Fault: Fault detected
    Waiting --> Fault: Timeout
    Fault --> Idle: Reset
```

This approach improves code readability, simplifies debugging
and makes process behavior easier to analyze.

### Recipe-Based Water Dosing

The water dosing process calculates the required amount of
water based on the measured flour weight and the recipe ratio.

```iecst
water_target_l := flour_kg * GVL_PARAM.WATER_RATIO;
```

The dispensed water volume is estimated by integrating
the measured flow rate over the PLC scan period.

```iecst
dosed_l := dosed_l + flow_lps * cycle_s;
```

This strategy allows the dosing process to adapt to different
flour quantities instead of relying exclusively on fixed
actuator activation times.

### Inter-Station Coordination

Production stations exchange synchronization signals
to coordinate material flow.

| Signal | Function |
| :--- | :--- |
| `st2_buffer_full` | Prevents upstream batch release when the fermentation buffer is full. |
| `box_count` | Coordinates packaging completion with downstream transportation. |
| `pallet_at_warehouse` | Triggers the warehouse storage sequence. |
| `warehouse_busy` | Coordinates pallet transportation with warehouse availability. |

These mechanisms allow different sections of the production
line to progress concurrently across PLC scan cycles while
respecting process constraints.

### Operator Control and Fault Handling

The operator interface is managed by `FB_BUTTONS`
using Ladder Diagram.

The control logic includes:

- START, STOP and RESET commands.
- STOP priority over START.
- Rising-edge detection.
- Process monitoring through sensor feedback.
- TON timers for timed operations.
- Local timeout and fault states.
- Reset and recovery logic.

The implemented fault handling is intended for process
supervision in simulation and does not constitute a
certified industrial safety system.

---

## 🌐 Industrial Communication

Communication between the PLC application and Factory I/O
is implemented through **Modbus TCP**.

Global I/O variables provide an interface between the
control software and the simulated industrial plant.

```mermaid
flowchart LR
    A["CODESYS PLC Runtime"]
    B["Global I/O Variables"]
    C["Modbus TCP"]
    D["Factory I/O"]
    E["Sensors and Actuators"]

    A <--> B
    B <--> C
    C <--> D
    D <--> E

    style A fill:#EA7317,color:#fff
    style D fill:#0088CC,color:#fff
```

This separation allows the PLC control logic to interact
with a virtual industrial environment through an
industrial communication protocol.

---

## 🛠️ Technologies and Tools

| Technology | Application |
| :--- | :--- |
| CODESYS V3.5 | PLC software development |
| Factory I/O | Industrial process simulation |
| Structured Text (ST) | Sequential control and process algorithms |
| Ladder Diagram (LD) | Operator command management |
| IEC 61131-3 | Industrial PLC programming standard |
| Modbus TCP | Industrial communication |
| Finite State Machines | Sequential process modeling |
| Function Blocks | Modular software design |
| TON Timers | Time-dependent process control |

---

## 📊 Technical Specifications

| Parameter | Value |
| :--- | :--- |
| PLC task cycle | 20 ms |
| Production stations | 4 |
| Station-level sequence blocks | 4 |
| Equipment-level function blocks | 8 |
| Fermentation buffer conveyors | 3 |
| Simulated fermentation delay | 10 seconds |
| Products per packaging cycle | 3 |
| Roller conveyors | 6 |
| Warehouse storage capacity | 54 positions |
| Communication protocol | Modbus TCP |
| Programming languages | ST and LD |

---

## 🚀 Getting Started

### Prerequisites

To reproduce the complete simulation, the following
software and project files are required:

- CODESYS V3.5 Development System.
- Compatible PLC runtime.
- Required CODESYS device descriptions and libraries.
- Factory I/O with Modbus TCP connectivity.
- CODESYS application export.
- Matching Factory I/O industrial bakery scene.

### Installation and Configuration

1. Download or clone this repository.
2. Open CODESYS and create or prepare a compatible project.
3. Import the provided `.export` file.
4. Verify the device configuration and required libraries.
5. Check the `MainTask` configuration and its 20 ms cycle time.
6. Open the corresponding industrial bakery scene in Factory I/O.
7. Configure the Modbus TCP connection.
8. Verify the correspondence between PLC variables,
   sensors and actuators.
9. Build and download the application to the PLC runtime.
10. Start the simulation and activate the production sequence.

> The CODESYS export contains the PLC application objects.
> The corresponding Factory I/O scene is also required
> to reproduce the complete virtual production line.

---

## 🧪 Validation and Testing

The following scenarios are proposed to validate
the behavior of the automation system.

| Test scenario | Expected behavior |
| :--- | :--- |
| Normal production cycle | Correct progression through all production stations. |
| Water dosing | Water volume calculated according to the recipe. |
| Buffer full | Upstream batch release is inhibited. |
| Color sorting | Products are directed according to sensor classification. |
| Fermentation | Products remain in the buffer for the configured delay. |
| Packaging | Products are grouped into batches of three. |
| Warehouse busy | Transportation is coordinated with storage availability. |
| Warehouse full | Additional storage operations are inhibited as appropriate. |
| STOP and RESET | Operator commands produce the expected control response. |
| Process timeout | Relevant control blocks enter their fault states. |

<!--
Add actual test results, screenshots or measurements here
after validating the corresponding scenarios.
-->

---

## 📸 Gallery

<!-- Uncomment and update the paths after uploading images.

### Industrial Plant

![Industrial Plant](media/production-line.png)

### CODESYS Application

![CODESYS Application](media/codesys-architecture.png)

### Automated Warehouse

![Warehouse](media/warehouse.png)

-->

---

## 🎥 Additional Demonstrations

| Demonstration | Video |
| :--- | :--- |
| Complete production cycle | [Watch video](INSERT_VIDEO_URL) |
| Weighing and water dosing | [Watch video](INSERT_VIDEO_URL) |
| Sorting and fermentation | [Watch video](INSERT_VIDEO_URL) |
| Baking and pick-and-place | [Watch video](INSERT_VIDEO_URL) |
| Automated warehouse | [Watch video](INSERT_VIDEO_URL) |

---

## 📈 Future Improvements

Potential extensions of the project include:

- Development of a dedicated HMI dashboard.
- Integration of centralized alarm and diagnostic management.
- Implementation of production statistics and KPIs.
- Introduction of configurable production recipes.
- Replacement of numeric states with enumerated types.
- Implementation of automated PLC testing.
- Integration with higher-level SCADA or MES systems.
- Production cycle optimization.
- Energy consumption monitoring.

---

## 🎓 Engineering Competencies

This project demonstrates practical knowledge in:

- Industrial automation.
- PLC programming.
- Control software architecture.
- Sequential control systems.
- Industrial communication protocols.
- Virtual commissioning and process simulation.
- Sensor and actuator integration.
- Automated material handling.
- Industrial process coordination.
- Modular software engineering.

---

## 📁 Suggested Repository Structure

```text
industrial-bakery-automation/
│
├── README.md
│
├── codesys/
│   └── IndustrialBakery.export
│
├── factory-io/
│   └── IndustrialBakery.factoryio
│
├── docs/
│   └── Presentation.pdf
│
└── media/
    ├── production-line.png
    ├── codesys-architecture.png
    ├── warehouse.png
    └── demo.gif
```

---

## 📝 Project Scope

This project was developed for educational and engineering
purposes, with a focus on industrial control software
design and virtual process simulation.

Deployment on physical industrial machinery would require
additional commissioning, risk assessment, hardware-specific
validation and certified safety systems.

---

<p align="center">
    <b>Industrial Automation • PLC Engineering • Control Systems</b>
</p>

