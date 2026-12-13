# Timing Evidence Report (RET) - SoilSense

## Header
*   **Equipo:** Carlos Andres Cardona Cardona
*   **Placas:** STM32F4-Discovery, ESP32-S3
*   **Fecha:** 12 de Diciembre de 2026

## §3 Week-1 Evidence

### Task A: Blinky (Environment Cross-check)
*Evidence of the board running the LED_Blink sample:*
![Blinky running on STM32F4](img/lab1/LED_Blink.png)

*Evidence of the board running the Blinky sample:*
![Blinky running on STM32F4](img/lab1/Blinky.png)

### Task B: Serial Console and Timing Measurements
*Evidence of the serial console showing the custom message:*
![Serial Console Output](img/lab1/consola.png)

### Task B: Serial Console and Timing Measurements
*Evidence of the serial console showing the custom message:*
![Serial Console Output](img/lab1/tiempo_pristine.png)

### Task B: Serial Console and Timing Measurements
*Evidence of the serial console showing the custom message:*
![Serial Console Output](img/lab1/tiempo_incremental.png)

*Evidence of the serial console showing the custom message:*
![Serial Console Output][def]

**Timing Table:**
| Measurement | Your Value | Target |
| :--- | :--- | :--- |
| Edit → build → flash (Pristine, with `-p`) | 47 s | < 60 s |
| Same, incremental build (without `-p`) | 1 s | |

## §1 Initial Task Set

| ID | Requirement (EARS) | Type | Period (T) | Deadline (D) | C_i (measured) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| REQ-CTRL-01 | While the system is irrigating, the control loop shall run every 10 ms. | Hard | 10 ms | 10 ms | ____ |
| REQ-ESTOP-01 | When pressure exceeds the threshold, the system shall close the valve within 5 ms. | Hard | Aperiodic | 5 ms | ____ |
| REQ-SAMP-01 | The system shall sample sensors at 1 kHz with bounded jitter. | Hard | 1 ms | 1 ms | ____ |
| REQ-TELEM-01 | The system shall send telemetry to the Hub every 1000 ms. | Soft | 1000 ms | N/A | ____ |
| REQ-CONS-01 | The console shall respond to commands (e.g., `status`) without blocking the system. | Firm | Aperiodic | 100 ms | ____ |

[def]: img/tiempo_incremental.png