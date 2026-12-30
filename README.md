<div align="center">

# S. Sherifred Singh
### Senior Embedded Firmware & Automotive Systems Engineer
**Coimbatore, India** | [LinkedIn](https://www.linkedin.com/in/sherifredsing/) | [Email](mailto:ssherifred@gmail.com) | [Portfolio](https://sherifred-singh.github.io/PORTFOLIO/)

<br>

<a href="https://github.com/sherifred-singh">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&pause=2000&color=38BDF8&center=true&vCenter=true&width=680&height=45&lines=Senior+Embedded+Firmware+Engineer+(6.7%2B+YOE);Embedded+Linux+%7C+FreeRTOS+%7C+Automotive+CAN+2.0B;ARM+Cortex-M4+Register-Level+Firmware+%26+STM32;Safety-Critical+C99+%7C+UDS+%2F+DoCAN+%7C+Pytest+HIL" alt="Typing SVG" />
</a>

</div>

---

## Executive Engineering Summary

Senior Embedded Systems Engineer with **6.7+ years of production experience** across industrial automation hardware/firmware and automotive embedded systems.

* **Bare-Metal & RTOS Firmware:** Register-level **Embedded C (C99/C11)** on **ARM Cortex-M4 (STM32F446RE @ 180 MHz)** and **Microchip PIC18**, static zero-heap **FreeRTOS**, deterministic timer/DMA scheduling, and safety watchdog supervision.
* **Embedded Linux Edge Systems:** Multi-process POSIX C11 daemons (`termios`, `pthreads`, `AF_UNIX` IPC, SQLite `WAL` persistence, TCP/IP MQTT, `systemd`), ARMv7-A cross-compilation (`BeagleBone Black / AM335x`), and Linux character drivers.
* **Automotive Networking & Diagnostics:** Classical **CAN 2.0A/2.0B (`bxCAN`)**, **ISO 14229-1 (UDS)**, **ISO 15765-2 (DoCAN)**, End-to-End (E2E) CRC/rolling-counter validation, and error confinement / bus-off recovery.
* **Verification & Signal Processing:** Cortex-M4 FPU DSP (**1024-Point Real FFT**), dual-slot **IAP Bootloaders**, host fault-injection test suites (`gcc -Wall -Wextra -Werror`), and **Python (`pytest`) HIL** automation.

---

## Technical Proficiencies

### Core Languages & Runtime Architectures
<p align="left">
  <img src="https://img.shields.io/badge/Embedded%20C%20(C99%2FC11)-00599C?style=for-the-badge&logo=c&logoColor=white" alt="C99"/>
  <img src="https://img.shields.io/badge/Python%203%20(HIL%20%2F%20Test)-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/FreeRTOS-7F00FF?style=for-the-badge&logoColor=white" alt="FreeRTOS"/>
  <img src="https://img.shields.io/badge/Embedded%20Linux%20(POSIX)-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux"/>
  <img src="https://img.shields.io/badge/Bare--Metal%20CMSIS-03234B?style=for-the-badge&logoColor=white" alt="Bare Metal"/>
</p>

### Silicon Platforms & Lab Tooling
<p align="left">
  <img src="https://img.shields.io/badge/STM32%20ARM%20Cortex--M4%20(180MHz)-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white" alt="STM32"/>
  <img src="https://img.shields.io/badge/BeagleBone%20Black%20(AM335x)-222222?style=for-the-badge&logo=linux&logoColor=white" alt="BeagleBone Black"/>
  <img src="https://img.shields.io/badge/Microchip%20PIC18%20%2F%20dsPIC-000000?style=for-the-badge&logo=microchip&logoColor=white" alt="PIC"/>
  <img src="https://img.shields.io/badge/ESP32--S3%20Dual--Core-E7352C?style=for-the-badge&logo=espressif&logoColor=white" alt="ESP32"/>
  <img src="https://img.shields.io/badge/DSO%20Oscilloscope%20%26%20Logic%20Analyzer-FF6600?style=for-the-badge&logoColor=white" alt="Lab Instrumentation"/>
</p>

### Automotive & Industrial Fieldbuses
<p align="left">
  <img src="https://img.shields.io/badge/CAN%202.0B%20(bxCAN)-004080?style=for-the-badge&logoColor=white" alt="CAN Bus"/>
  <img src="https://img.shields.io/badge/ISO%2014229--1%20UDS-8B0000?style=for-the-badge&logoColor=white" alt="ISO 14229"/>
  <img src="https://img.shields.io/badge/ISO%2015765--2%20DoCAN-4B0082?style=for-the-badge&logoColor=white" alt="ISO 15765"/>
  <img src="https://img.shields.io/badge/Modbus%20RTU%20(RS--485)-006400?style=for-the-badge&logoColor=white" alt="Modbus"/>
  <img src="https://img.shields.io/badge/SPI%20%7C%20I2C%20%7C%20UART%20DMA-333333?style=for-the-badge&logoColor=white" alt="Serial Buses"/>
</p>

### Verification & Toolchains
<p align="left">
  <img src="https://img.shields.io/badge/Pytest%20Automation-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="Pytest"/>
  <img src="https://img.shields.io/badge/Unity%20C%20Framework-2E8B57?style=for-the-badge&logoColor=white" alt="Unity"/>
  <img src="https://img.shields.io/badge/GitHub%20Actions%20CI-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions"/>
  <img src="https://img.shields.io/badge/ARM%20GCC%20%2F%20STM32CubeIDE-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white" alt="IDE"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
</p>

---

## Core Three-Architecture Reference Systems

Three strictly separated reference implementations isolating **Embedded Linux**, **FreeRTOS**, and **Bare-Metal Automotive CAN** concerns cleanly:

### 1. [bbb-industrial-modbus-mqtt-gateway](https://github.com/sherifred-singh/bbb-industrial-modbus-mqtt-gateway) — *Embedded Linux (`BeagleBone Black / TI AM3358`)*
> **Offline-First Industrial Modbus RTU to SQLite WAL & MQTT Edge Gateway in POSIX C11**
* **Multi-Process Isolation:** Separates `gateway_collector`, `gateway_uploader`, and `gatewayctl` (`AF_UNIX` IPC) under `systemd`, ensuring network stalls or `SIGKILL` crashes do not interrupt serial polling.
* **Bounded Crash-Safe Storage:** Vendored SQLite running in `WAL` (`synchronous=FULL`) mode with `CLOCK_MONOTONIC` thread waits and deterministic FIFO eviction when reaching `MAX_DB_ROWS`.
* **Verification (CI Green):** Cross-compiles for `arm-linux-gnueabihf-gcc` and passes 4 automated Linux fault-injection test suites (`test_modbus_pty`, `test_storage_wal`, `test_mqtt_broker`, `test_fault_e2e`).

### 2. [stm32f446re-freertos-pump-controller](https://github.com/sherifred-singh/stm32f446re-freertos-pump-controller) — *Real-Time FreeRTOS (`STM32 NUCLEO-F446RE`)*
> **Zero-Heap Static FreeRTOS V10.3.1 Industrial Pump Monitoring & Protection Controller**
* **Real-Time Architecture:** Static-allocation-only FreeRTOS (`configSUPPORT_DYNAMIC_ALLOCATION = 0`, `configCHECK_FOR_STACK_OVERFLOW = 2`) with register-level CMSIS drivers (`180 MHz` PLL, no HAL, CAN intentionally excluded).
* **Sub-Millisecond Fault Path:** `TIM2 TRGO` (`1 kHz`) -> `ADC1` 3-channel scan + `DMA2_Stream0` ping-pong wakes `ProtectionTask` via `vTaskNotifyGiveFromISR`; cuts `20 kHz` `TIM3_CH1` PWM and opens `PB0` contactor on open/short rails, overcurrent, overtemperature, dry-run cavitation, or DMA sequence overrun.
* **Watchdog & Concurrency:** Uses a priority-inherited mutex for shared state and kicks `250 ms` `IWDG` only after all tasks report alive and pass `uxTaskGetStackHighWaterMark()` checks.
* **Verification (CI Green):** Builds `pump_controller.elf` (`-std=c99 -Wall -Wextra -Werror`) and passes 7/7 host safety & edge-case tests.

### 3. [stm32f446re-can-dual-ecu-diagnostics](https://github.com/sherifred-singh/stm32f446re-can-dual-ecu-diagnostics) — *Bare-Metal CAN 2.0B (`STM32 NUCLEO-F446RE`)*
> **Dual-Node Classical CAN 2.0A/2.0B Distributed ECU Communication & Diagnostics System**
* **Event-Driven Dual-Node Design:** One unified bare-metal C99 codebase (zero RTOS, zero HAL) compiles both **Node A (`node_vcu.elf`)** and **Node B (`node_ecu.elf`)**.
* **Direct `bxCAN` Driver:** `500 kbps` on `45 MHz APB1` (`BRP=5, 15 Tq, 80.0%` sample point), 32-bit hardware mask filters splitting 11-bit StdIDs (`0x110`/`0x120` -> `FIFO 0`) from 29-bit ExtID diagnostics (`0x18FF3001`/`0x18FF3002` -> `FIFO 1`), lock-free RX ring buffer, and optional `CAN_BTR_LBKM` single-board loopback mode.
* **E2E Integrity & Error Confinement:** Enforces SAE J1850 `CRC-8`, 4-bit rolling counter anti-freeze checks, exact `DLC == 8`, `150 ms` peer timeout -> zero-torque clamp, and software-managed Bus-Off recovery (`CAN1->ESR` `TEC`/`REC`/`EWGF`/`EPVF`/`BOFF`).
* **Verification (CI Green):** Cross-compiles both `node_vcu.elf` and `node_ecu.elf` cleanly and passes 9/9 host C99 codec & dual-node FSM tests.

---

## Featured Systems & Automotive Repositories

### 1. [stm32-automotive-uds-isotp-node](https://github.com/sherifred-singh/stm32-automotive-uds-isotp-node)
> **ISO 14229-1 (UDS) Server & ISO 15765-2 (DoCAN) Transport Layer on STM32F446RE**
* Full Single Frame, First Frame, Flow Control (`BS`/`STmin`), and Consecutive Frame transport segmentation with `N_Bs`/`N_Cr` timing supervision.
* UDS services `0x10`, `0x11`, `0x14`, `0x19`, `0x22`, `0x27` (Security Access lockout), `0x2E`, `0x31`, and `0x3E` verified across Unity C unit tests and Python diagnostic client tests in CI.

### 2. [stm32-dsp-vibration-spectral-analyzer](https://github.com/sherifred-singh/stm32-dsp-vibration-spectral-analyzer)
> **Real-Time 1024-Point Real FFT & Ping-Pong DMA Edge DSP Engine on STM32F446RE FPU**
* `50 kHz` `TIM2 TRGO` -> `ADC1` -> `DMA2_Stream0` ping-pong capture, Cortex-M4 FPU 1024-point FFT, Hanning windowing, parabolic peak interpolation, THD calculation, and ISO 10816-3 evaluation.

### 3. [stm32-failsafe-iap-bootloader](https://github.com/sherifred-singh/stm32-failsafe-iap-bootloader)
> **Dual-Slot In-Application Programming (IAP) Bootloader on STM32F446RE (512 KB Flash)**
* Erase-sector-aligned dual application slots, hardware CRC-32 (`0x04C11DB7`) header validation, SRAM MSP bounds validation, `SCB->VTOR` relocation, and watchdog rollback recovery.

### 4. [stm32-esp32-industrial-edge-controller](https://github.com/sherifred-singh/stm32-esp32-industrial-edge-controller)
> **Dual-MCU Industrial Edge Controller (STM32F446RE + ESP32-S3 FreeRTOS)**
* Real-time deterministic acquisition on Cortex-M4 with DMA UART + `IDLE` interrupt framing (`CRC-16-CCITT`) and sub-millisecond `TIM1->BDTR` MOE emergency shutdown, paired with ESP32-S3 BLE/MQTT telemetry.

### 5. [pytest-bms-diagnostic-framework](https://github.com/sherifred-singh/pytest-bms-diagnostic-framework)
> **EV Battery Management System (BMS) Diagnostic HIL Test Framework in Python**
* Pytest validation suite covering cell balancing, over/under-voltage trips, thermal fault alerts, CAN telemetry assertions, and UDS diagnostic routines.

### 6. [linux-telemetry-char-driver](https://github.com/sherifred-singh/linux-telemetry-char-driver)
> **Linux Kernel Character Device Driver (`/dev/telemetry_dev`)**
* Kernel module implementing non-blocking I/O, wait queues, mutex concurrency protection, circular ring buffering, and custom `ioctl` control interfaces.

### 7. [automotive-tft-cluster](https://github.com/sherifred-singh/automotive-tft-cluster)
> **Zero-Heap Q15 Fixed-Point Automotive Digital Instrument Cluster in C99**
* Digital gauge cluster rendering speed, RPM, battery metrics, and ISO warning telltales using deterministic Q15 fixed-point graphics.

---

## Core Firmware Modules & References

* **[c-programming-interview-preparation](https://github.com/sherifred-singh/c-programming-interview-preparation)** — 30-Day Embedded C Architecture & Systems Reference (bitwise operations, alignment, `volatile`, memory layout, RTOS internals, bootloaders).
* **[embedded-c-ring-buffer](https://github.com/sherifred-singh/embedded-c-ring-buffer)** — Lock-free single-producer/single-consumer circular FIFO in C99 for ISR-to-main transport.
* **[embedded-fsm-engine](https://github.com/sherifred-singh/embedded-fsm-engine)** — Table-driven Finite State Machine framework modeled around an industrial Automatic Transfer Switch (ATS).
* **[embedded-software-timer](https://github.com/sherifred-singh/embedded-software-timer)** — Delta-tick software timer scheduler in C99.
* **[embedded-nvm-fault-logger](https://github.com/sherifred-singh/embedded-nvm-fault-logger)** — Anti-tearing wear-leveled EEPROM/NVM fault recorder with `CRC-16-CCITT` validation.
* **[smart-industrial-disinfection-controller](https://github.com/sherifred-singh/smart-industrial-disinfection-controller)** — Multi-phase industrial controller with Modbus RTU telemetry and hardware safety interlocks.
* **[industrial-sensor-hal](https://github.com/sherifred-singh/industrial-sensor-hal)** — Sensor HAL for `MAX6675` (SPI), `DS18B20` (1-Wire CRC-8), and NTC ADC LUT interpolation.
* **[modbus-rtu-slave-c](https://github.com/sherifred-singh/modbus-rtu-slave-c)** — Lightweight Modbus RTU slave protocol stack with table-driven `CRC-16`.

---

## Commercial Industrial Experience (Proprietary Firmware IP)

### Automatic Transfer Switch (ATS) Controller
**Target:** Microchip PIC18 | **Role:** Firmware & Hardware Bring-Up
* Fail-safe mains-to-generator transfer controller enforcing strict *break-before-make* relay interlocking, calibrated ADC under/over-voltage and phase-imbalance trips, and persistent EEPROM fault logging.

### 16-Loom Textile Production Monitor
**Target:** PIC18 / STM32 | **Role:** Edge Monitoring Firmware & RS-485 Master
* Factory-floor acquisition system collecting shift metrics across 16 looms simultaneously over RS-485 with DS3231 RTC timestamping and power-fail EEPROM snapshotting.

### Multi-Stage Industrial Refrigeration Controller
**Target:** PIC18F46K22 | **Role:** Temperature Control Firmware
* Multi-sensor temperature management combining NTC LUT linearization, DS18B20 (1-Wire), and MAX6675 (SPI) with compressor anti-short-cycle guard timers.

---

## Ecosystem Telemetry & Contribution Consistency

[![Firmware Ecosystem Status](https://img.shields.io/badge/Firmware_Ecosystem-Verified_Builds-brightgreen?style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/sherifred-singh/sherifred-singh/tree/main/telemetry)

<div align="center">
  <table border="0">
    <tr>
      <td align="center" valign="middle">
        <a href="https://github.com/sherifred-singh">
          <img src="https://streak-stats.demolab.com?user=sherifred-singh&theme=tokyonight&hide_border=true&date_format=j%20M%5B%20Y%5D&timezone=Asia%2FKolkata&v=12291630" height="145" alt="GitHub Streak" />
        </a>
      </td>
      <td align="center" valign="middle">
        <a href="https://github.com/sherifred-singh">
          <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=sherifred-singh&theme=tokyonight&v=12291630" height="145" alt="GitHub Profile Details" />
        </a>
      </td>
    </tr>
  </table>
</div>
