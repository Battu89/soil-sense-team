# Timing Evidence Report (RET) - SoilSense

## Header
*   **Equipo:** Carlos Andres Cardona Cardona
*   **Placas:** STM32F4-Discovery, ESP32-S3
*   **Fecha:** 12 de Diciembre de 2026

## §3 Week-1 Evidence

### Task A: Blinky (Environment Cross-check)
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





## §3 Week-2 Evidence

### Task A: Superloop Diagram

*Physical setup: STM32F4-Discovery connected to the logic analyzer:*
![Hardware Setup](img/lab2/montaje_fisico.png)

*Diagram of the superloop flow with instrumentation GPIOs marked:*
![Superloop Diagram](img/lab2/diagrama.png)

*Physical setup: STM32F4-Discovery connected to the logic analyzer:*
![Hardware Setup](img/lab2/montaje_fisico.png)

### Task B: Baseline Measurements (Superloop)
*Evidence of the serial console showing the baseline telemetry:*
![Serial Console Baseline](img/lab2/consola_baseline.png)


****Baseline Results (Task B):**
- `backlog_peak` (idle/telemetry): **6 ticks**
- Observation: Even under normal operation, the system shows a backlog of 6 ticks because the blocking nature of the UART telemetry printing takes longer than the 1 ms sampling period. The CPU spends time sending text instead of processing ticks.

### Task C: Breaking the Superloop
*Evidence of the logic analyzer showing the system collapse during `calib` (the grey solid block between 21s and 23s):*
![Analyzer Blocked](img/lab2/analizador_bloqueado.png)

*Evidence of the serial console during `calib` (system blocked, backlog = 407):*
![Calib Blocking](img/lab2/consola_bloqueada.png)

**Degradation Results:**
- `backlog_peak` during/after `calib`: 407 ticks
- **Jitter Max during blocking**: **~2000 µs** (The system lost its 1 ms periodicity for about 2 seconds, as seen in the logic analyzer capture).
- Explanation: The `calib` command uses `k_busy_wait(400)` inside a loop of 1000 iterations. This blocks the superloop for ~10 seconds. While the CPU is stuck in this loop, the timer ISR continues to fire, but the main loop cannot process them, causing a massive backlog and destroying the real-time behavior.


### Task B & C: Measurement Table

| Measurement | Predicted | Your Value | Reference |
| :--- | :--- | :--- | :--- |
| Actual sampling period (average) | 1000 µs | **1000 µs** | 1000 µs (nominal) |
| Max sampling jitter (over 30s) | 10 µs | **15 µs** | *Estimated from normal pulses (PulseView)* |
| ISR → loop service latency (flow pulse) | 50 µs | **N/A** | *(No flow sensor connected)* |
| Max jitter with flash cache off | 30 µs | **N/A** | *(Test skipped in this setup)* |
| Max jitter with blocking command active | 5000 µs | **2,000,000 µs** | *Measured from the widest gap during blocking (~2 seconds)* |
| `backlog_peak`, idle → during `calib` | 0 → 100 | **6 → 407** ticks | Measured by firmware (PuTTY) |

**Notes:**
- The ISR-to-loop latency was not measured because the physical flow sensor was not connected to PA0.
- The flash cache test was skipped as it requires a specific build configuration.
- The jitter values are estimated based on the visual inspection of the logic analyzer capture (PulseView) and the backlog behavior.
- The massive increase in jitter (from 15 µs to 2 seconds) and the backlog spike (6 to 407) during `calib` demonstrates the superloop's inability to handle blocking tasks without missing its deadlines.



## §3 Week-3 Evidence

### Task C: The first thread (Multithreading)
*Evidence of the serial console during `calib` with the sampling thread active (telemetry continues):*
![Calib with Thread](img/lab3/consola_calib_hilo.png)

**Comparison (Lab 2 vs Lab 3):**
- **Lab 2 (Superloop):** During `calib`, the entire system froze. Telemetry stopped, and `backlog_peak` reached 407 ticks.
- **Lab 3 (Thread):** During `calib`, the `main` loop is blocked, but the `sampling_thread` (priority 2) preempts it and continues sampling. The system remains responsive for hard tasks, demonstrating the advantage of using a real-time kernel.


### Task C: The First Thread (Multithreading)
*Evidence of the serial console during `calib` with the sampling thread active:*
![Calib with Thread](img/lab3/consola_calib_hilo.png)

**Analysis (Lab 2 vs Lab 3):**
- **Lab 2 (Superloop):** During `calib`, the entire system froze. The `backlog_peak` jumped to **407 ticks**.
- **Lab 3 (Thread):** During `calib`, the `main` loop is blocked (because `calib` uses `k_busy_wait`), and telemetry stops. The `backlog` jumped to **401 ticks**. 
- **Conclusion:** Although the sampling thread has higher priority and continues to run, the accumulation of `control_pending` events still occurs because the main loop cannot process them during the blocking command. However, the thread itself was not starved, and the system recovered immediately after `calib` finished.


### Task A & B: S3 Port and Silicon Comparison
*Evidence of the superloop running on the ESP32-S3:*
![S3 Serial Console](img/lab3/consola_s3.png)

*Baseline telemetry with the sampling thread active (backlog = 0):*
![Baseline Thread](img/lab3/consola_baseline_hilo.png)

**Notes:**
- The port from STM32 to ESP32-S3 required **0 lines of C code changes** (handled by devicetree overlay).
- With the sampling thread active, `backlog` dropped to **0** (from 6 in the superloop).

### Task C: The First Thread (Multithreading)
*Evidence of the `status` command showing `lat_peak_us=5` and `backlog_peak=0`:*
![Status with Thread](img/lab3/consola_status_hilo.png)

**Results:**
- `backlog_peak`: **0 ticks**
- `lat_peak_us`: **5 µs**
- **Analysis:** The sampling thread runs at priority 2 and wakes up via the `tick_q` message queue. The worst-case latency from the timer ISR to the thread start is only 5 µs, proving that the kernel isolates the sampling task from the blocking main loop.


