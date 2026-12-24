# Sharo

<img src="images/sharo.webp" alt="Sharo quadruped with orange legs" width="720" />

Sharo is a modular, 3D-printed quadruped whose feet follow adjustable Bézier curves through each step.

**→ [Watch the project video (in Bulgarian)](https://www.instagram.com/p/DaPPi5dRST0/)**

<img src="cad/render-cad.webp" alt="Mechanical assembly" width="460" />

<img src="images/bezie.gif" alt="Foot trajectory during a step" width="460" />

## Overview

| Component | Part |
| --- | --- |
| Computer | Raspberry Pi 3 Model B V1.2 |
| Servo driver | PCA9685 16-channel 12-bit PWM (I²C) |
| Servos | DC5535 35 kg·cm digital servos |
| Battery | 2S4P Li-ion |
| Power regulation | LM2596S buck converter + high-current adjustable buck converter |
| Distance sensing | HC-SR04 ultrasonic sensor |
| Vision | Raspberry Pi Camera Module V2.1 |
| Display | 1.3″ I²C OLED display |

<img src="images/components.webp" alt="Sharo system components" width="460" />

- **CAD & Diagram:** [Mechanical assembly](cad/sharo.step) · [Control architecture](images/architecture.webp)
- **Software:** [Firmware](firmware/) · [GUI](gui/) · [Remote](remote/) · [VisionClient](vision-client/)

## Credits

Built together with [Kaloyan Dimitrov](https://github.com/kaloyankdimitrov).

## License

This project is licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0).

---

*2023*
