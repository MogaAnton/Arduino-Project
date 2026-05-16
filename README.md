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
  
*<img width="342" height="262" alt="image" src="https://github.com/user-attachments/assets/84f7a8bd-6130-4bf2-8e1c-0bc0adc78c8b" />*


* **Sensor:** HC-SR04 Ultrasonic Module (Proximity mapping via 40 kHz acoustic soundwaves)
  
*<img width="410" height="411" alt="image" src="https://github.com/user-attachments/assets/92beafe4-3cca-47d2-b2d0-26ac1c3d74dd" />*


* **Haptic Output:** 3V DC Coreless Vibration Motor (Driven via pulse-width modulation)
 
*<img width="371" height="306" alt="image" src="https://github.com/user-attachments/assets/6c3ea5b5-6e0e-4108-9d2b-66fdaf58e508" />*


* **Acoustic Output:** Piezoelectric Buzzer (Dynamic frequency and melody synthesis)
  
*<img width="385" height="392" alt="image" src="https://github.com/user-attachments/assets/d9d7d7c6-1b60-4ea8-9122-9d444c50c3c0" />*


* **Power Supply:** 6V DC Array (4x AA batteries configured in series to the `VIN` regulation rail)

*<img width="437" height="307" alt="image" src="https://github.com/user-attachments/assets/4a422154-1fa9-4663-8afc-7f383cda40d6" />*


### Electrical Protection & Driver Configuration

* **NPN Transistor (2N2222):** Used as an electronic low-side saturated switch. Because the vibration motor's inductive current draws beyond the safe 40mA GPIO threshold of the ATmega328P, the microcontroller pin safely commands the transistor base terminal instead.

*<img width="302" height="347" alt="image" src="https://github.com/user-attachments/assets/420033e2-eb11-44c0-9227-786827588819" />*


* **Base Resistor (470 Ω):** Limits base current from the MCU to prevent thermal overload on the transistor junction.
  
*<img width="352" height="347" alt="image" src="https://github.com/user-attachments/assets/e5ec15e4-ca84-4d8d-9e9f-776a3cc7849c" />*


* **Flyback Diode (1N4148):** Connected in parallel across the inductive terminals of the vibration motor. This snubber configuration protects the switching transistor and MCU by absorbing back-EMF voltage spikes generated when the motor rapidly toggles off.

*<img width="336" height="332" alt="image" src="https://github.com/user-attachments/assets/31d2eee3-adea-44e8-84d9-97766dd8d8be" />*


* **Custom PCB Frame:** The entire circuit is routed on a robust printed circuit board to minimize parasitic resistance and replace messy breadboard wiring with solid, long-lasting connections.

*<img width="395" height="337" alt="image" src="https://github.com/user-attachments/assets/80c9ce97-4889-4780-9da9-00e211cd035f" />*
---

## ⚡ Circuit Topology & Schematic

### Reference Visuals
* **Electrical Circuit Schematic:**
  
*<img width="960" height="880" alt="image" src="https://github.com/user-attachments/assets/2082fa6a-e1b3-4f13-b78f-463a2a6c5356" />*

---

## 💻 Firmware Implementation & Control Strategy

The C++ firmware tracks target reflections by capturing the echo pulse width through standard microcontroller input timers. Distance calculations are performed using acoustic flight time metrics:

$$\text{Distance (cm)} = \frac{\text{Echo Pulse Duration (s)} \times 0.0343}{2}$$

The control engine divides proximity information into four zones, dynamically scaling haptic intensity via hardware PWM and adjusting audio notification patterns:

| Operational Proximity Zone | Haptic Output State (PWM Duty Cycle) | Auditory Feedback Response | Threat Level |
| :--- | :---: | :--- | :---: |
| **Out of Range** ($> 100\text{ cm}$) | `0%` (Fully Off) | Silent (`noTone`) | Safe |
| **Zone 1** ($75\text{ cm} \rightarrow 100\text{ cm}$) | `25%` Duty Cycle (`64 / 255`) | Play Short, Bright Melody Pattern | Low |
| **Zone 2** ($50\text{ cm} \rightarrow 75\text{ cm}$) | `50%` Duty Cycle (`128 / 255`) | Play Medium-Duration Alert Melody | Warning |
| **Zone 3** ($25\text{ cm} \rightarrow 50\text{ cm}$) | `75%` Duty Cycle (`192 / 255`) | Play Extended Urgent Notification Pattern | Elevated |
| **Critical Zone** ($0\text{ cm} \rightarrow 25\text{ cm}$) | `100%` Duty Cycle (`255 / 255`) | Continuous High-Frequency Audio (`NOTE_A4`) | Imminent Collision |



* **Code snippet:**
  
*<img width="997" height="1015" alt="image" src="https://github.com/user-attachments/assets/4e1309e8-0bcd-414d-93aa-aa39de020ed9" />*

---

## 🚀 Future Scalability & Product Roadmap
The system uses a modular, decoupled design, making it easy to integrate secondary assistive hardware networks:
1.  **Differentiated Obstacle Arrays:** Adding multiple sensor angles to separate ground-level hazards (potholes, steps) from overhanging hazards.
2.  **Navigation and Location Modules:** Integrating low-power GPS and Bluetooth Low Energy (BLE) transceivers to sync with mobile apps for voice navigation tracking.
3.  **On-Device Edge AI Integration:** Swapping out basic ultrasonic components for low-power micro-camera modules running object-recognition neural networks directly on chip.
