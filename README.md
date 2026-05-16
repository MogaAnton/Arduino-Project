# Smart Cane for the Visually Impaired: A Proximity-Sensing Assistive Device

An assistive hardware project featuring an intelligent, sensor-driven walking cane designed to improve mobility and spatial awareness for visually impaired individuals. The system leverages an ultrasonic ToF (Time-of-Flight) sensor to map environmental obstacles and dynamically drives multi-tier auditory and haptic feedback profiles based on real-time proximity.

---

## 🎯 Project Motivation & Impact
Navigating unfamiliar or dynamic environments poses major safety hazards for visually impaired individuals. Traditional walking canes rely completely on physical contact, meaning obstacles are only discovered upon impact. 

This project updates the classic design into an active, proactive device. By measuring distance through non-contact ultrasonic arrays, the cane alerts the user to incoming hazards ahead of time. This proactive approach gives users the feedback they need to change direction safely, boosting their independence and reducing daily navigation stress.

---

## 🛠️ System Architecture & Hardware BOM

The design focuses on efficiency, modular portability, and protecting the low-power microcontroller from high-current inductive spikes.

### Core Components
* **Microcontroller:** Arduino Uno R3 (ATmega328P 8-bit MCU architecture operating at 16 MHz)
*[Placeholder: Drag and drop your electrical diagram or schematic snapshot here]*
* **Sensor:** HC-SR04 Ultrasonic Module (Proximity mapping via 40 kHz acoustic soundwaves)
*[Placeholder: Drag and drop your electrical diagram or schematic snapshot here]*
* **Haptic Output:** 3V DC Coreless Vibration Motor (Driven via pulse-width modulation)
*[Placeholder: Drag and drop your electrical diagram or schematic snapshot here]*
* **Acoustic Output:** Piezoelectric Buzzer (Dynamic frequency and melody synthesis)
*[Placeholder: Drag and drop your electrical diagram or schematic snapshot here]*
* **Power Supply:** 6V DC Array (4x AA batteries configured in series to the `VIN` regulation rail)
*[Placeholder: Drag and drop your electrical diagram or schematic snapshot here]*

### Electrical Protection & Driver Configuration
* **NPN Transistor (2N2222):** Used as an electronic low-side saturated switch. Because the vibration motor's inductive current draws beyond the safe 40mA GPIO threshold of the ATmega328P, the microcontroller pin safely commands the transistor base terminal instead.
*[Placeholder: Drag and drop your electrical diagram or schematic snapshot here]*
* **Base Resistor (470 Ω):** Limits base current from the MCU to prevent thermal overload on the transistor junction.
*[Placeholder: Drag and drop your electrical diagram or schematic snapshot here]*
* **Flyback Diode (1N4148):** Connected in parallel across the inductive terminals of the vibration motor. This snubber configuration protects the switching transistor and MCU by absorbing back-EMF voltage spikes generated when the motor rapidly toggles off.
*[Placeholder: Drag and drop your electrical diagram or schematic snapshot here]*
* **Custom PCB Frame:** The entire circuit is routed on a robust printed circuit board to minimize parasitic resistance and replace messy breadboard wiring with solid, long-lasting connections.
*[Placeholder: Drag and drop your electrical diagram or schematic snapshot here]*
---

## ⚡ Circuit Topology & Schematic

### Reference Visuals
* **Electrical Circuit Schematic:** 
*[Placeholder: Drag and drop your electrical diagram or schematic snapshot here]*

---

## 💻 Firmware Implementation & Control Strategy

The C++ firmware tracks target reflections by capturing the echo pulse width through standard microcontroller input timers. Distance calculations are performed using acoustic flight time metrics:

$$\text{Distance (cm)} = \frac{\text{Echo Pulse Duration (\mu s)} \times 0.0343}{2}$$

The control engine divides proximity information into four zones, dynamically scaling haptic intensity via hardware PWM and adjusting audio notification patterns:

| Operational Proximity Zone | Haptic Output State (PWM Duty Cycle) | Auditory Feedback Response | Threat Level |
| :--- | :---: | :--- | :---: |
| **Out of Range** ($> 100\text{ cm}$) | `0%` (Fully Off) | Silent (`noTone`) | Safe |
| **Zone 1** ($75\text{ cm} \rightarrow 100\text{ cm}$) | `25%` Duty Cycle (`64 / 255`) | Play Short, Bright Melody Pattern | Low |
| **Zone 2** ($50\text{ cm} \rightarrow 75\text{ cm}$) | `50%` Duty Cycle (`128 / 255`) | Play Medium-Duration Alert Melody | Warning |
| **Zone 3** ($25\text{ cm} \rightarrow 50\text{ cm}$) | `75%` Duty Cycle (`192 / 255`) | Play Extended Urgent Notification Pattern | Elevated |
| **Critical Zone** ($0\text{ cm} \rightarrow 25\text{ cm}$) | `100%` Duty Cycle (`255 / 255`) | Continuous High-Frequency Audio (`NOTE_A4`) | Imminent Collision |

* **Code snippet:**
*[Placeholder: Drag and drop your electrical diagram or schematic snapshot here]*

---

## 🚀 Future Scalability & Product Roadmap
The system uses a modular, decoupled design, making it easy to integrate secondary assistive hardware networks:
1.  **Differentiated Obstacle Arrays:** Adding multiple sensor angles to separate ground-level hazards (potholes, steps) from overhanging hazards.
2.  **Navigation and Location Modules:** Integrating low-power GPS and Bluetooth Low Energy (BLE) transceivers to sync with mobile apps for voice navigation tracking.
3.  **On-Device Edge AI Integration:** Swapping out basic ultrasonic components for low-power micro-camera modules running object-recognition neural networks directly on chip.