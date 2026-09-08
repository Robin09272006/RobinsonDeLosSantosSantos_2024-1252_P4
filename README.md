# Simulación y Análisis de un Ataque DTP (VLAN Hopping) mediante Scapy en un Ambiente Controlado

**Instituto Tecnológico de Las Américas (ITLA)**

**Estudiante:** Robinson De Los Santos Santos

**Matrícula:** 2024-1252

**Materia:** Ciberseguridad / Seguridad de Redes

---

## 🎯 Objetivo del Script
El presente script en Python utiliza el framework **Scapy** para explotar el protocolo DTP (Dynamic Trunking Protocol) de Cisco. El objetivo principal es inyectar tramas DTP manipuladas con el estado `Desirable` (0x03) hacia un puerto de switch configurado en modo dinámico (`dynamic auto` o `dynamic desirable`). Esto fuerza al switch a negociar y levantar un enlace troncal (Trunk) no autorizado, permitiendo posteriormente realizar un ataque de **VLAN Hopping** (salto de VLAN) para acceder a segmentos de red aislados.

## 🗺️ Topología y Direccionamiento IP
La infraestructura de prueba se basa en una red segmentada con los siguientes hosts principales:

* **Kali Linux (Atacante):** `24.12.52.4`
* **Gateway (Router R1):** `24.12.52.1`
* **PC1 (Víctima):** `24.12.52.2`
* **Ubuntu Server:** `24.12.52.3`

*Nota: El ataque se lanza a nivel de Capa 2 desde la interfaz de Kali Linux conectada directamente al switch víctima.*

<img width="580" height="415" alt="Captura de pantalla 2026-02-27 233140" src="https://github.com/user-attachments/assets/ecfce9aa-0730-4fbe-bf3f-d8d3a1f52597" />


<img width="385" height="171" alt="Captura de pantalla 2026-02-27 233205" src="https://github.com/user-attachments/assets/58ba0012-323e-4e14-9108-f362e72b81f6" />


<img width="454" height="163" alt="Captura de pantalla 2026-02-27 233217" src="https://github.com/user-attachments/assets/218160fe-e33f-4c62-86c3-421ce84712ea" />


**Topología de la red:**
<img width="1008" height="603" alt="Captura de pantalla 2026-02-27 232003" src="https://github.com/user-attachments/assets/71706e9a-e2d9-40f9-8bbb-7a92694d13ce" />


## ⚙️ Requisitos para utilizar la herramienta
Para la correcta ejecución de este script, el entorno del atacante debe cumplir con los siguientes requisitos:
1.  Sistema Operativo basado en Linux (Ej. Kali Linux).
2.  **Python 3** instalado.
3.  Librería **Scapy** instalada (`pip install scapy`).
4.  Permisos de superusuario (`root`) para inyectar paquetes a nivel de enlace de datos.
5.  Una interfaz de red conectada directamente a un puerto del switch vulnerable.

## 🛠️ Parámetros y Uso
El script está diseñado para ejecutarse de forma directa. Requiere definir la interfaz de red de salida (por defecto `eth0`).

**Comando de ejecución:**
```bash
sudo python3 DTP_VLAN_HOPPING.py
