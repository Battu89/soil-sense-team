\# Timing Evidence Report (RET) - SoilSense



\## Header

\*   \*\*Equipo:\*\* \[Tu Nombre] y \[Nombre de tu compañero]

\*   \*\*Placas:\*\* STM32F4-Discovery, ESP32-S3

\*   \*\*Fecha:\*\* \[Fecha de hoy]



\## §1 Task Set Inicial



| ID | Requerimiento (EARS) | Tipo | Periodo (T) | Deadline (D) | C\_i (medido) |

| :--- | :--- | :--- | :--- | :--- | :--- |

| REQ-CTRL-01 | Mientras el sistema riega, el bucle de control debe ejecutarse cada 10 ms. | Hard | 10 ms | 10 ms | \_\_\_\_ |

| REQ-ESTOP-01 | Cuando la presión exceda el umbral, el sistema debe cerrar la válvula en menos de 5 ms. | Hard | Aperiódico | 5 ms | \_\_\_\_ |

| REQ-SAMP-01 | El sistema debe muestrear los sensores a 1 kHz con jitter acotado. | Hard | 1 ms | 1 ms | \_\_\_\_ |

| REQ-TELEM-01 | El sistema debe enviar telemetría al Hub cada 1000 ms. | Soft | 1000 ms | N/A | \_\_\_\_ |

| REQ-CONS-01 | La consola debe responder a comandos (ej. `status`) sin bloquear el sistema. | Firm | Aperiódico | 100 ms | \_\_\_\_ |



\*Nota: Los valores de C\_i se medirán en los laboratorios posteriores.\*

