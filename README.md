<div align="center">

# Hi there, I'm Yu Yu 👋

### Computational Engineering | Artificial Intelligence | Industrial IoT

📍 Darmstadt, Germany (🇩🇪)

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/YYde12)

</div>

---

## 👨‍💻 About Me

<img align="right" src="https://github.com/user-attachments/assets/f6642bbb-c2a9-4a07-a37a-4bfea3ce051d" width="180" alt="Yu Yu">

I am a Computational Engineering master's student at 
**Technische Universität Darmstadt**, with a background 
in Energy and Power Engineering from **Shandong University**.

- 🎓 Computational Engineering @ TU Darmstadt
- ⚡ Energy and Power Engineering @ Shandong University
- 🤖 Artificial Intelligence & Reinforcement Learning
- 🏭 Industrial IoT & Automation
- 🖥️ IT Infrastructure & Data Center Operations
- 🌱 Exploring Data Engineering & Cloud Technologies
- 🏸 Badminton & Traveling

<br clear="right"/>

---

## 🛠️ Tech Stack

### Programming Languages

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)

### Artificial Intelligence & Machine Learning

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![RL](https://img.shields.io/badge/Reinforcement_Learning-00897B?style=for-the-badge)
![SB3](https://img.shields.io/badge/Stable_Baselines3-4051B5?style=for-the-badge)

### Industrial IoT & Automation

![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white)
![OPCUA](https://img.shields.io/badge/OPC_UA-005A9C?style=for-the-badge)
![IIoT](https://img.shields.io/badge/Industrial_IoT-0078D4?style=for-the-badge)

### Development Tools & Platforms

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![VSCode](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

---

## 🚀 Featured Projects

### 🤖 [Sequential Object Placement using Reinforcement Learning](https://github.com/YYde12/RL-Sequential-Object-Placement)

**Master's Thesis | Technische Universität Darmstadt | 2026**

Developed a deep reinforcement learning framework for sequential
2D and 3D object packing using MaskablePPO and heuristic-guided
action masking.

| 2D Tetris Packing | 3D Suitcase Packing |
|:---:|:---:|
| ![2D](https://raw.githubusercontent.com/YYde12/RL-Sequential-Object-Placement/main/media/packing-2d.gif) | ![3D](https://raw.githubusercontent.com/YYde12/RL-Sequential-Object-Placement/main/media/packing-3d.gif) |

#### Key Results

| Environment | Proposed Method | Best Heuristic |
|:---|:---:|:---:|
| 2D · 10×16 | **94.12%** | 93.78% |
| 3D · 20×20×20 | **86.97%** | 86.48% |
| 3D · 15×10×8 | **86.17%** | 74.88% |
| 3D · 10×8×6 | **81.44%** | 71.79% |

Achieved an improvement of up to **11.29 percentage points**
in average packing fill rate over the best heuristic baseline
in the evaluated 3D environments.

**Technologies:** Python, PyTorch, Gymnasium, Stable-Baselines3,
MaskablePPO, Reinforcement Learning, Combinatorial Optimization

[![View Project](https://img.shields.io/badge/View_Project-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/YYde12/RL-Sequential-Object-Placement)

---

### 📦 [3D Bin Packing Simulation](https://github.com/YYde12/Packing-3D-Sim)

Developed a physics-based 3D packing simulator using NVIDIA Isaac Sim and Isaac Lab, integrating geometric optimization, ray-casting perception, and automated object placement.

<p align="center">
  <img src="https://raw.githubusercontent.com/YYde12/Packing-3D-Sim/main/media/suitcases.gif"
       width="480"
       alt="3D Bin Packing Simulation in NVIDIA Isaac Sim">
</p>

- Ray-casting-based heightmap generation
- Heuristic placement optimization
- Static stability analysis using convex hulls
- 3D object orientation and pose computation
- Physics-based simulation and visualization

**Technologies:** Python, NVIDIA Isaac Sim, Isaac Lab, NumPy, Shapely, Computational Geometry

[![View Project](https://img.shields.io/badge/View_Project-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/YYde12/Packing-3D-Sim)

---

### 🏭 [Industrial IoT – OPC UA & MQTT](https://github.com/YYde12/Industrial-IoT-MQTT-OPCUA)

Developed an Industrial IoT simulation platform integrating
OPC UA and MQTT for industrial machine monitoring and data acquisition.

- CNC machine simulation with 9 object groups and 71 OPC UA variables.
- Event-driven OPC UA-to-MQTT status gateway.
- Configurable JSON-based industrial telemetry replay.
- Multi-topic MQTT publishing and subscription testing.
- OPC UA client development and communication verification.

**Technologies:** Python, OPC UA, MQTT, JSON, Industrial IoT

[![View Repository](https://img.shields.io/badge/View_Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/YYde12/Industrial-IoT-MQTT-OPCUA)

---

### 🖨️ [OPC UA Sensor Monitoring for 3D Printing](https://github.com/YYde12/OPCUA-3D-Printer)

**Advanced Design Project | TU Darmstadt**

Developed a multi-sensor data acquisition system for monitoring
the Fused Filament Fabrication (FFF) process as part of a
university engineering team.

- Integrated 15 Tinkerforge sensor modules using two Raspberry Pi hosts.
- Developed a Python-based OPC UA server exposing 42 sensor variables.
- Monitored mechanical, environmental, and electrical parameters.
- Enabled real-time data visualization and logging through UaExpert.
- Added simulation, CSV recording, and statistical analysis tools.

**Technologies:** Python, OPC UA, Raspberry Pi, Tinkerforge,
UaExpert, Industrial IoT, Data Analysis

[![View Repository](https://img.shields.io/badge/View_Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/YYde12/OPCUA-3D-Printer)

---

## 🔬 Research Interests

- Deep Reinforcement Learning
- Machine Learning
- Natural Language Processing
- Computer Vision
- Robotics and Intelligent Systems
- Combinatorial Optimization
- Industrial Internet of Things
- AI for Engineering Applications

---

## 📫 Connect with Me

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/YYde12)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yu-yude/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:yuyu.de0210@gmail.com)

---

<div align="center">

### Thanks for visiting my profile!

</div>
