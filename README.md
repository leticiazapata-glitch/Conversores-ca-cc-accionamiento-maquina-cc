# Simulación de Sistemas de Conversión CA/CC y CC/CC para Accionamiento de Máquina CC

Modelado y análisis dinámico en **PLECS** de una cadena completa de conversión de potencia: rectificación monofásica (no controlada y controlada por fase), etapa elevadora CC/CC (Boost) y accionamiento electromecánico de una máquina de corriente continua de excitación independiente bajo carga mecánica constante.

## Arquitectura del Sistema

1. **Etapa CA/CC (Rectificación Monofásica):** Red de 220 V<sub>rms</sub>, 50 Hz sobre carga resistiva ($R = 50\,\Omega$) y enlace capacitivo ($C_{DC} = 10\text{ mF}$).
2. **Etapa CC/CC (Conversor Boost):** Elevación de tensión ($L = 10\text{ mH}$, $C = 1000\,\mu\text{F}$, $f_s = 10\text{ kHz}$, $D = 0{,}25$) en modo de conducción continua (CCM).
3. **Carga Electromecánica (Máquina CC):** Máquina de excitación independiente ($400\text{ V}$, $5{,}5\text{ kW}$, $1500\text{ rpm}$, campo alimentado a $50\text{ V}$ con $I_f = 0{,}5\text{ A}$) sometida a un torque resistente constante $T_L = 10\text{ N}\cdot\text{m}$.

<p align="center">
  <img src="images/esquema_integrado.png" width="75%" alt="Esquema del sistema integrado" />
</p>

---

## Resultados Principales

### 1. Rectificadores Monofásicos de Onda Completa ($R = 50\,\Omega$)

| Topología / Condición | $V_{o,\text{mean}}$ | $V_{o,\text{rms}}$ | $I_{o,\text{mean}}$ | $I_{o,\text{rms}}$ |
| :--- | :---: | :---: | :---: | :---: |
| **Puente de diodos ($\alpha = 0^\circ$)** | $198{,}1\text{ V}$ | $220{,}0\text{ V}$ | $3{,}96\text{ A}$ | $4{,}40\text{ A}$ |
| **Puente de tiristores ($\alpha = 45^\circ$)** | $169{,}1\text{ V}$ | $209{,}8\text{ V}$ | $3{,}38\text{ A}$ | $4{,}20\text{ A}$ |
| **Puente de tiristores ($\alpha = 90^\circ$)** | $99{,}0\text{ V}$ | — | $1{,}98\text{ A}$ | — |

### 2. Conversor Boost ($V_s = 300\text{ V} \rightarrow V_o = 400\text{ V}$)

<p align="center">
  <img src="images/esquema_boost.png" width="60%" alt="Esquema del conversor Boost" />
</p>

* **Punto nominal ($D = 0{,}25$, $f_s = 10\text{ kHz}$):** Tensión de salida estabilizada en $400\text{ V}$ ($\Delta V_o = 0{,}10\text{ V}$) y corriente media de inductor $I_L \approx 5{,}33\text{ A}$ ($\Delta i_L = 0{,}75\text{ A}$).
* **Sensibilidad paramétrica:** Variar el ciclo de trabajo ($D \in \{0{,}25; 0{,}40; 0{,}50\}$) ajusta la ganancia estática ($400\text{ V}, 500\text{ V}, 600\text{ V}$), mientras que variar la frecuencia de conmutación ($f_s \in \{2\text{ kHz}, 10\text{ kHz}, 50\text{ kHz}\}$) atenúa inversamente el rizado sin alterar los valores medios.

<p align="center">
  <img src="images/Vm2boost_nominal.png" width="46%" alt="Tensión de salida del Boost en punto nominal" />
  <img src="images/Am1_boost_nominal.png" width="46%" alt="Corriente del inductor del Boost en punto nominal" />
</p>

### 3. Sistema Integrado y Arranque de la Máquina CC

* **Transitorio de arranque ($0 \le t \le 0{,}28\text{ s}$):** Con el rotor inicialmente en reposo ($\omega_m = 0 \Rightarrow E_a = 0\text{ V}$), la corriente del inductor alcanza un pico de $\sim 202\text{ A}$ y la tensión del enlace DC cae transitoriamente hasta $\sim 189\text{ V}$ antes de recuperarse tras el sobreimpulso de salida ($\sim 525\text{ V}$).
* **Régimen permanente ($t > 0{,}28\text{ s}$):**
  * Enlace DC estabilizado en **$V_{DC} \approx 307\text{–}308\text{ V}$** (rizado de $100\text{ Hz}$).
  * Salida del Boost / armadura en **$V_o \approx 408\text{–}410\text{ V}$** e **$I_L \approx 5{,}5\text{ A}$**.
  * Balance de potencia: potencia eléctrica entregada a armadura $P_{\text{conv}} \approx 1{,}71\text{ kW}$ frente a potencia mecánica útil $P_{\text{mec}} \approx 1{,}67\text{ kW}$ ($\omega_m \approx 1592\text{ rpm}$), explicando la diferencia por pérdidas en cobre de armadura ($21{,}0\text{ W}$) y fricción viscosa ($27{,}8\text{ W}$).

<p align="center">
  <img src="images/Vm1arranque_cc.png" width="32%" alt="Tensión del enlace DC durante el arranque y régimen permanente" />
  <img src="images/Varranque_cc.png" width="32%" alt="Tensión de salida del Boost y armadura de la máquina CC" />
  <img src="images/Iarranque_cc.png" width="32%" alt="Corriente de entrada del Boost durante el arranque" />
</p>

## Herramientas Utilizadas

* **PLECS:** Modelado circuital, conmutación de semiconductores y simulación electromecánica.

## Contexto Académico y Autoría

Proyecto desarrollado por **Leticia Zapata Acevedo** en el marco de la asignatura **EL4111 – Conversión de la Energía y Sistemas Eléctricos** (Primavera 2026), dictada por el **Departamento de Ingeniería Eléctrica (DIE), Facultad de Ciencias Físicas y Matemáticas (FCFM), Universidad de Chile**.

* **Objetivo:** Validar mediante simulación dinámica el diseño, los límites operativos y el acoplamiento electromecánico entre etapas rectificadoras CA/CC, convertidores conmutados CC/CC y máquinas de corriente continua.
