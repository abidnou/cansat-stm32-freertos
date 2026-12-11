# CanSat: STM32 + FreeRTOS flight computer with LoRa telemetry

![STM32](https://img.shields.io/badge/MCU-STM32-blue) ![RTOS](https://img.shields.io/badge/RTOS-FreeRTOS-green) ![Radio](https://img.shields.io/badge/radio-LoRa-orange) ![Language](https://img.shields.io/badge/C%2B%2B-embedded-red)

End-of-year capstone project at **ENSTAB** (Jan – Apr 2023). A mini-satellite the size of a soda can,
with long-range wireless communication. During its descent it measures its environment (GPS position,
temperature, pressure) and streams the data to a ground station over **LoRa**. The telemetry is stored in
**Firebase** and shown in an Android app.

<p align="center">
  <img src="https://nourabid.netlify.app/images/cansat.png" width="32%" alt="CanSat">
  <img src="https://nourabid.netlify.app/images/cansat1.jpg" width="32%" alt="CanSat hardware">
  <img src="https://nourabid.netlify.app/images/cansat2.png" width="32%" alt="CanSat PCB">
</p>

## My role

- Architected the embedded **C++ firmware on STM32 with FreeRTOS** that runs the satellite
- Integrated the multi-sensor network (**GPS, temperature, pressure**) over **SPI and I2C**, with data logging
- Set up the **LoRa** downlink and the **Firebase** telemetry on the ground side
- Designed and prototyped the satellite's custom **2-layer PCB**

## System overview

```
 Sensors (GPS, temp, pressure) ──► STM32 + FreeRTOS ──► LoRa radio ))))  (((( LoRa receiver ──► Ground station ──► Firebase ──► Android app
          I2C / SPI                    │
                                       └── on-board log
```

### Firmware structure (FreeRTOS tasks)

| Task | Role |
|---|---|
| Sensor acquisition | Periodic reads of the sensors over I2C/SPI |
| Packet builder | Timestamps, packs and checks the measurements |
| LoRa TX | Sends telemetry frames to the ground station |
| Health / status | Battery and system state, LED feedback |

## Tools used

STM32 · FreeRTOS · C++ · SPI · I2C · LoRa · Firebase · HFSS (antenna simulation) · Android Studio · PCB design

## License

MIT, © Nour Abid
