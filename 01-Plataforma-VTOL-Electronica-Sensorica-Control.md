# Desarrollo Integral de Plataforma UAV VTOL: Diseño Aeromecánico, Electrónica, Sensórica Meteorológica y Control de Vuelo

## 1. Resumen Ejecutivo

El presente documento consolida la investigación técnica orientada al diseño, réplica, adaptación estructural e instrumentación de una aeronave no tripulada de despegue y aterrizaje vertical con transición a vuelo de ala fija (**Hybrid VTOL UAV**) para aplicaciones de investigación aplicada en laboratorio (**UAV Lab**).

El estudio abarca cuatro subsistemas acoplados:
1. **Arquitectura aeromecánica VTOL:** Evaluación del diseño abierto **MiniHawk-VTOL** (tricóptero *tilt-rotor* + ala volante) frente a arquitecturas alternativas de código abierto como **Arrow Air (Project Spearhead)**, configuraciones **QuadPlane 4+1 (Proyecto Condor)** y esquemas de rotores estáticos frente a rotores basculantes.
2. **Electrónica embarcada y actuadores (BOM):** Selección técnica y dimensionamiento de aviónica basada en **Matek F405-WING V2**, servomecanismos diferenciados para superficies aerodinámicas (**Hitec HS-65HB**) y mecanismos de vectorización de empuje (**Hitec HS-5065MG**), y regulación de potencia dedicada mediante **UBEC** externo.
3. **Sensórica embarcada especializada:** Integración de **anemómetros ultrasónicos compactos** para medición directa de vector de viento tridimensional/bidimensional y caracterización atmosférica desde plataformas UAV.
4. **Arquitectura de control y estación terrena (GCS):** Configuración comparada de firmware **ArduPlane (QuadPlane)** y **PX4 Autopilot** mediante **QGroundControl v5.1**, incluyendo la asignación geométrica de motores, mezcla de elevones, cinemática de servos *tilt* y compensación de par de guiñada (CW/CCW).

---

## 2. Análisis de Arquitecturas Aeromecánicas VTOL

Las aeronaves híbridas VTOL combinan la capacidad operativa sin pista de un multirrotor con la eficiencia aerodinámica en crucero de un avión de ala fija. En la investigación se contrastaron tres familias principales de diseño abierto:

### 2.1 Plataforma Base: MiniHawk-VTOL (Tricóptero Tilt-Rotor + Ala Fija)
Desarrollado originalmente por Stephen Carlson (`StephenCarlson/MiniHawk-VTOL`, licencia *CC BY-NC-SA 4.0*) y documentado para réplica y rediseño en el laboratorio (`VTOL.md`), el **MiniHawk-VTOL** emplea una configuración **tricóptero con dos rotores delanteros basculantes (*dual front tilt-rotor*) y un rotor trasero fijo de sustentación vertical**, integrada sobre un ala volante con perfil réflex.

* **Especificaciones físicas de referencia:**
  * **Envergadura:** ~800 mm.
  * **Perfil aerodinámico:** **MH45** (perfil para ala volante sin cola convencional, con bajo momento cabeceador $C_{m0}$, apto para control mediante elevones).
  * **Masa total de despegue (MTOW):** 1.000 – 1.200 g (dependiendo de batería y carga útil).
  * **Elemento estructural primario:** Larguero principal tubular de fibra de carbono (*carbon spar*) de ~640 × 6,5 mm que absorbe los momentos flectores del ala y las cargas de los brazos delanteros.
  * **Fabricación:** Fuselaje, costillas/secciones alares y bancadas impresas en 3D (originalmente concebidas en PLA ligero o materiales técnicos optimizados), unidas mecánicamente sobre el larguero tubular.
* **Ventajas operativas:**
  * Menor peso muerto y menor resistencia parásita en crucero que un *QuadPlane* tradicional: los dos motores delanteros basculan 90° hacia adelante para actuar como propulsores tractores en vuelo horizontal, mientras que solo el motor trasero se apaga y queda estacionario en crucero.
  * Alta autoridad de guiñada (*yaw*) en vuelo estacionario gracias a la vectorización diferencial de los dos servos de inclinación delanteros, eliminando la necesidad de inclinar el rotor trasero.
* **Consideraciones críticas de transición:**
  * Durante la transición directa (*hover* a ala fija), el controlador debe esperar a superar la velocidad de pérdida aerodinámica (`AirspeedWait`) medida por tubo Pitot antes de abatir completamente los rotores delanteros.
  * En la transición inversa (crucero a aterrizaje vertical), la gestión de energía total (**TECS**) y el cabeceo deben ajustarse cuidadosamente para evitar ganancias bruscas de altitud al reactivar el motor de cola y bascular las góndolas delanteras.

### 2.2 Alternativas Evaluadas de Código Abierto

| Plataforma / Concepto | Configuración Propulsiva | Escala / MTOW | Ventajas Principales | Limitaciones frente al MiniHawk |
| :--- | :--- | :--- | :--- | :--- |
| **MiniHawk-VTOL** | Tricóptero Y3 (*2 front tilt + 1 rear lift*) + elevones | Compacta (~0,8 m / 1,0–1,2 kg) | Ligero, bajo costo de prototipado 3D, alta eficiencia propulsiva al reutilizar 2 motores en crucero | Carga útil limitada (~150–250 g); mecánica de *tilt* sensible a holguras y vibraciones |
| **QuadPlane Condor** *(GrabCAD / Skyvein)* | **4+1 Rotores estáticos** (4 motores de levante + 1 tractor independiente), ala recta de gran alargamiento y cola en V | Media-Grande (7,8 kg MTOW, 3–5 h autonomía eléctrica/solar) | Separación total entre sustentación vertical y tracción horizontal; gran bahía de carga útil y estabilidad para sensores científicos | Mucho mayor costo de electrónica/baterías; 4 rotores parados generan resistencia aerodinámica en crucero; requiere logística de vuelo mayor |
| **Arrow Air (Project Spearhead)** | Plataforma VTOL abierta modular desarrollada por comunidad *Arrow DAO* | Media / Modular | Enfoque ingenieril colaborativo, diseño orientado a manufactura distribuida y bahía modular | Mayor complejidad mecánica e integración estructural que el MiniHawk |
| **VTOL de Rotores Estáticos Comerciales / DIY** *(Heewing T2, Flightory Stallion, ROC Wing)* | Mixtas (*QuadPlane SLT* de rotores fijos vs. *Tilt-rotor* comerciales en espuma EPP o impresión 3D) | 1,2 – 3,5 kg | Ausencia de servos de inclinación en esquemas *static rotor* (menor tasa de falla mecánica); en EPP absorben mejor impactos de prueba | Los esquemas *static rotor* cargan masa muerta en crucero; los kits de espuma permiten menor libertad de rediseño CAD interno |

### 2.3 Criterio de Selección: Rotores Basculantes (*Tilt-Rotor*) vs. Rotores Estáticos (*Static Rotor / QuadPlane*)
La revisión de ensayos estáticos y de transición (*VTOL static rotor tests*) evidencia un compromiso fundamental de diseño:
* **Esquema *Tilt-Rotor* (tipo MiniHawk):** Ideal para un demostrador compacto de laboratorio (< 1,5 kg) donde cada gramo cuenta. Exige servos digitales con engranajes metálicos de alta precisión en el mecanismo basculante.
* **Esquema *Static Rotor / QuadPlane 4+1* (tipo Condor):** Preferible cuando se escale la plataforma hacia misiones de larga autonomía (> 2 horas) o cuando la carga útil meteorológica/óptica supere los 500–1.000 g, priorizando la simplicidad mecánica y la seguridad ante fallos de servo durante la transición.

---

## 3. Ingeniería Electrónica, Actuadores y Lista de Materiales (BOM)

Para garantizar confiabilidad durante las fases críticas de vuelo estacionario y transición, la arquitectura electrónica investigada separa claramente la aviónica de control, el bus de potencia de servos y el sistema de propulsión en 4S.

### 3.1 Controladora de Vuelo: Matek F405-WING V2
Seleccionada como unidad central de procesamiento y navegación (cotizada localmente vía importación en torno a **CLP 61.000**):
* **Microcontrolador e IMU:** `STM32F405RGT6` acoplado al sensor inercial **ICM-42688-P** (bajo ruido giroscópico y mejor inmunidad a vibraciones mecánicas de alta frecuencia típicas de chasis impresos en 3D).
* **Compatibilidad nativa de firmware:** Soporte completo tanto para **ArduPilot (ArduPlane / QuadPlane)** como para **INAV** y adaptación en **PX4**, con ranura MicroSD para registro de logs de alta tasa (*Blackbox / Dataflash logs*) indispensables para ajuste de lazos PID y análisis de vibraciones FFT.
* **Salidas PWM y periféricos:** Múltiples salidas PWM para controlar simultáneamente los **3 ESCs de propulsión**, **2 servos de elevones** y **2 servos de inclinación (*tilt*)**, además de puertos UART/I2C dedicados para receptor GNSS/brújula, tubo Pitot digital I2C, telemetría MAVLink y sensor ultrasónico de viento (UART/RS485).

### 3.2 Selección de Servomecanismos (Diferenciación Funcional)
Uno de los puntos más importantes del diseño del MiniHawk-VTOL es no emplear servos genéricos idénticos en toda la aeronave, sino diferenciar según el régimen de esfuerzo mecánico:

1. **Superficies Aerodinámicas (Elevones – 2 unidades): `Hitec HS-65HB`**
   * **Tecnología:** Microservo analógico de alto rendimiento con tren de engranajes de **Karbonite** y rodamiento de bolas.
   * **Justificación técnica:** Los engranajes de Karbonite ofrecen hasta cuatro veces mayor resistencia al desgaste que el nylon convencional con prácticamente **cero holgura (*backlash*)**, algo crítico en un ala volante (perfil MH45) donde cualquier juego mecánico en los elevones induce oscilaciones de cabeceo (*flutter* o *porpoising*) a velocidad de crucero, manteniendo un peso unitario muy reducido (~11,2 g).
2. **Mecanismo Basculante Delantero (*Tilt-Rotor* – 2 unidades): `Hitec HS-5065MG`**
   * **Tecnología:** Microservo **digital programable con engranajes metálicos (*Metal Gear*)**.
   * **Justificación técnica:** Los servos de *tilt* soportan simultáneamente el empuje directo del motor, los momentos giroscópicos de precesión de la hélice al rotar el eje en pleno vuelo y vibraciones continuas. Un engranaje plástico o de Karbonite podría fracturarse ante un aterrizaje brusco o carga dinámica de impacto; el tren metálico (`MG`) y el lazo de control digital del `HS-5065MG` aseguran par de retención firme (*holding torque*) y resolución precisa para el control de guiñada diferencial en modo *hover*.

### 3.3 Distribución Eléctrica y Regulación de Potencia (UBEC)
Aunque muchas placas para aviones de ala fija incorporan reguladores BEC internos en placa, en un VTOL *tilt-rotor* los picos de corriente transitorios cuando los **dos servos digitales metálicos (`HS-5065MG`)** basculan bajo carga máxima de hélice junto con los **dos servos de elevón (`HS-65HB`)** pueden provocar caídas de tensión (*brownouts*) o sobrecalentamiento.
* **Integración de UBEC externo (5V / 6V, 5A–8A continuos):**
  * Regulador conmutado DC-DC (*Step-Down Switching Battery Eliminator Circuit*, tipo Hobbywing / Henge 5A–8A) alimentado directamente desde la batería principal **LiPo 4S (14,8 V nominales, 1300–1500 mAh)**.
  * Permite aislar térmicamente la línea de potencia del riel de servos respecto del regulador lógico de 5V que alimenta al microcontrolador, GPS y sensores críticos, eliminando el riesgo de reinicio en vuelo de la controladora.

### 3.4 Resumen Consolidado del BOM Base (Prototipo MiniHawk-VTOL)

| Subsistema | Especificación / Modelo | Cantidad | Función en la Aeronave |
| :--- | :--- | :---: | :--- |
| **Controladora de Vuelo** | Matek F405-WING V2 (o F765-WING) | 1 | Autopiloto, IMU ICM-42688-P, OSD, logging SD |
| **Motores Brushless** | Tamaño 2207 / 2306 (rango 1700–2400 KV para 4S) | 3 | 2 motores delanteros *tilt* + 1 motor trasero vertical |
| **Variadores (ESC)** | ESCs 40A BLHeli_S / BLHeli_32 (individuales o 4-en-1 + 1) | 3 | Control de velocidad de rotores y telemetría RPM/DShot |
| **Servos de Elevón** | **Hitec HS-65HB** (Karbonite) | 2 | Control de alabeo (*roll*) y cabeceo (*pitch*) en ala fija |
| **Servos de Tilt** | **Hitec HS-5065MG** (Digital Metal Gear) | 2 | Basculación 0°–90° y vectorización diferencial de *yaw* |
| **Regulador Auxiliar** | **UBEC** externo conmutado 5V/6V (≥ 5A) | 1 | Alimentación robusta y aislada para el bus de servos |
| **Sensor de Velocidad** | Tubo Pitot digital I2C (MS4525DO / DLVR) | 1 | Medición de velocidad indicada (IAS) para transición segura |
| **Navegación GNSS** | Módulo GPS M9N / M10 con magnetómetro integrado | 1 | Posicionamiento global, RTL y estimación EKF |
| **Batería Principal** | LiPo 4S (14,8 V) 1300 – 1500 mAh (alta tasa C) | 1+ | Fuente de energía primaria para hover y crucero |
| **Estructura Primaria** | Tubo de carbono 640 × 6,5 mm (o compuesto PETG+CF) | 1 | Larguero estructural principal del ala |

---

## 4. Sensórica Embarcada: Anemometría Ultrasónica para Drones

Una de las líneas diferenciadoras de investigación detectadas es la incorporación de **sensores ultrasónicos de viento (*ultrasonic wind sensors / anemometers*)** a bordo del UAV para monitoreo meteorológico, perfilamiento de capa límite atmosférica, agricultura de precisión, dispersión de contaminantes o apoyo a operaciones en entornos de viento complejo.

### 4.1 Principio de Funcionamiento y Ventajas en UAVs
Los anemómetros ultrasónicos miden el tiempo de vuelo (*Time-of-Flight*, ToF) o el desfase acústico de pulsos ultrasónicos emitidos entre pares de transductores enfrentados:
* **Sin partes móviles:** A diferencia de anemómetros mecánicos de cazoletas o hélice, no sufren desgaste, fricción de arranque ni descalibración por vibración.
* **Respuesta de alta frecuencia (10 Hz – 40 Hz):** Permiten resolver ráfagas turbulentas rápidas y sincronizar cada muestra con la actitud (roll, pitch, yaw) y velocidad respecto a tierra (GNSS/INS) de la controladora de vuelo.
* **Medición vectorial (2D o 3D):** Determinan simultáneamente magnitud y dirección del viento aparente, e incluso temperatura sónica virtual.

### 4.2 Opciones Tecnológicas de Mercado para Integración en Drones
1. **Ultraligeros de Grado Científico (ej. *Anemoment TriSonica Mini / Sphere*):**
   * Peso aproximado de **~50 g**, consumo muy bajo y medición **3D** (componentes $u, v, w$).
   * Viables incluso en plataformas compactas cercanas a 1,2–2,0 kg si se optimiza el peso estructural.
2. **Sensores Industriales Compactos Robustos (ej. *FT Technologies FT205 / serie FT742-SM*):**
   * Sensores ultrasónicos de resonancia acústica (~100 g en el modelo FT205 diseñado específicamente para UAVs), inmunes a interferencias de lavado de hélice moderado y lluvia, con interfaz **UART / RS485**.
3. **Mini-anemómetros Ultrasónicos OEM RS485 / TTL:**
   * Alternativas de menor costo (150–250 g) útiles para pruebas iniciales de integración de protocolo Modbus/RS485 hacia convertidor TTL en un puerto serial libre de la controladora o computadora de misión secundaria, o para montaje en una plataforma VTOL escalada tipo *Condor*.

### 4.3 Retos de Integración Aerodinámica en un VTOL
* **Efecto del flujo inducido (*Propwash / Downwash*):**
  * En modo **multirrotor (*hover*)**, el sensor debe ubicarse sobre un mástil vertical por encima del plano de succión de los rotores (típicamente 1,5 a 2 radios de rotor por encima del disco propulsivo) para evitar sesgos por la estela inducida.
  * En modo **ala fija (crucero)**, un VTOL ofrece una ventaja extraordinaria frente a un cuadricóptero convencional: puede montar la sonda anemométrica en una pértiga frontal (*nose boom*) adelantada respecto del borde de ataque en flujo limpio no perturbado, al igual que las aeronaves tripuladas de investigación atmosférica.
* **Fusión de Datos ( Transformación de Viento Aparente a Viento Real):**
  $$\mathbf{V}_{\text{viento}} = \mathbf{V}_{\text{UAV/tierra}} + \mathbf{R}_{b}^{n} \left( \mathbf{V}_{\text{aire/medido}} + \boldsymbol{\omega} \times \mathbf{r}_{\text{sensor}} \right)$$
  Donde $\mathbf{V}_{\text{UAV/tierra}}$ proviene del filtro EKF del autopiloto (GPS + IMU), $\mathbf{R}_{b}^{n}$ es la matriz de rotación cuerpo-a-navegación (roll, pitch, yaw), y $\boldsymbol{\omega} \times \mathbf{r}_{\text{sensor}}$ corrige la velocidad tangencial inducida por el brazo de palanca del mástil durante giros o cabeceos.

---

## 5. Configuración de Autopiloto y Estación de Control Terrena (PX4 vs. ArduPlane)

Se investigaron dos ecosistemas abiertos compatibles con **QGroundControl (QGC) v5.1** (en Windows, Linux Ubuntu —configurando permisos `dialout` y deshabilitando `ModemManager`— y Android): **PX4 Autopilot** y **ArduPilot (ArduPlane / QuadPlane)**.

### 5.1 Configuración en PX4 Autopilot + QGroundControl v5.1
Al configurar un tricóptero *tilt-rotor* sin cola convencional en la pestaña **Actuators (Actuadores)** de QGroundControl v5.1 sobre PX4, es fundamental adaptar correctamente la geometría y mezcla (*Control Allocation*):

1. **Geometría de Motores (`MC Motors` – 3 motores activos):**
   * No debe dejarse un cuarto motor fantasma habilitado si se parte de una plantilla genérica de 4 motores/V-Tail. Se configuran exactamente **3 motores**:
     * **Motor 1 (Delantero Derecho – *Tilt*):** Posición $X > 0, Y > 0$. Sentido de giro recomendado: **CCW** (*Counter-Clockwise*).
     * **Motor 2 (Delantero Izquierdo – *Tilt*):** Posición $X > 0, Y < 0$. Sentido de giro opuesto al delantero derecho: **CW** (*Clockwise*), de modo que los pares reactivos de ambos rotores delanteros se cancelen mutuamente tanto en *hover* como en tracción horizontal.
     * **Motor 3 (Trasero Central – *Fijo vertical*):** Posición $X < 0, Y = 0$. Puede girar **CW o CCW**; su par reactivo remanente en vuelo estacionario es compensado automáticamente mediante una ligera inclinación diferencial (*trim* de breves grados) entre los dos servos de *tilt* delanteros.
   * **Nota sobre casilla `Direction CCW` en QGC:** El ajuste lógico en QGC indica al mezclador dinámico hacia qué lado genera par reactivo cada motor; el sentido físico real de rotación del motor brushless se define por el orden de conexión de sus tres fases (o mediante inversión en *BLHeliSuite / ESC Configurator*) y siempre debe verificarse **sin hélices instaladas** antes del primer armado.

2. **Servos de Inclinación (`Tilt Servos` – 2 canales):**
   * Se asignan **Tilt 1** al motor delantero derecho y **Tilt 2** al motor delantero izquierdo.
   * Se calibran los límites PWM de recorrido físico para garantizar exactamente **0° (vertical puro en *hover*)** y **90° (horizontal puro alineado con la cuerda de referencia en crucero)** sin forzar topes mecánicos (*binding*).
   * Se habilita la contribución de **Yaw (Guiñada)** sobre ambos servos de *tilt* con signo diferencial: para girar el morro a la derecha en *hover*, el motor izquierdo se inclina ligeramente hacia adelante y el derecho ligeramente hacia atrás (o menos hacia adelante).

3. **Superficies de Control (`Elevon Left` y `Elevon Right`):**
   * El mezclador combina comandos de **Pitch** (ambos elevones suben o bajan en fase) y **Roll** (movimiento diferencial opuesto).
   * En ala volante con perfil MH45, la posición neutra en crucero requiere habitualmente unos pocos grados de deflexión positiva hacia arriba (*reflex trim*) para equilibrio longitudinal.

### 5.2 Configuración en ArduPlane (Subsistema QuadPlane)
El repositorio original del **MiniHawk-VTOL** y la guía interna `VTOL.md` disponen de soporte altamente maduro en **ArduPlane**, cuya arquitectura paramétrica para tricóptero *tilt-rotor* se define mediante:

* `Q_ENABLE = 1`: Activa las funciones híbridas VTOL (*QuadPlane*) dentro de ArduPlane.
* `Q_FRAME_CLASS = 7`: Define explícitamente la geometría **Tri (Tricóptero)**.
* `Q_TILT_TYPE = 2`: Define servos de inclinación de tipo **continuo / vectored** (*Continuous Tilt* con control vectorial de guiñada).
* `Q_TILT_MASK = 3`: Máscara binaria (`0b0011` = Motores 1 y 2) que indica al autopiloto que **únicamente los dos motores delanteros basculan** hacia adelante para el vuelo de crucero, mientras el Motor 4/3 trasero permanece vertical y se detiene al completar la transición.
* `ARSPD_USE = 1` y `Q_TRANSITION_MS`: Uso obligatorio del tubo Pitot para gobernar la transición progresiva de los servos *tilt* hasta alcanzar velocidad segura de sustentación alar.

### 5.3 Recomendación Práctica de Firmware para el Laboratorio
* **Para poner en vuelo el primer prototipo MiniHawk-VTOL rápidamente:** **ArduPlane** ofrece la ruta de menor riesgo, ya que existen archivos `.param` probados en vuelo por el autor del MiniHawk y soporte nativo directo con `Q_FRAME_CLASS = 7` + `Q_TILT_TYPE = 2` en la Matek F405-WING V2.
* **Para integración profunda con simulación ROS 2 / Gazebo / MAVSDK:** **PX4** presenta una integración muy limpia con el ecosistema ROS 2 (`uxrce_dds`) que ya maneja el laboratorio (`UAV-LAB`), por lo que documentar y validar ambas plantillas de mezcla aporta gran valor académico y experimental.

---

## 6. Próximos Pasos Técnicos Recomendados

1. **Banco de pruebas estático (*Static Transition Stand*):** Antes del vuelo libre, montar el prototipo sobre un pedestal articulado de 1 o 2 grados de libertad para validar consumos de corriente del UBEC, calentamiento de servos `HS-5065MG`, ausencia de vibraciones resonantes en la IMU `ICM-42688-P` y respuesta de guiñada diferencial.
2. **Caracterización del mástil del sensor ultrasónico:** Realizar pruebas en túnel de viento o recorridos calibrados en vehículo terrestre para cuantificar el error inducido por *propwash* en modo *hover* versus montaje frontal en modo ala fija.
3. **Escalabilidad estructural:** Reemplazar piezas críticas de PLA estándar por estructuras reforzadas (PETG + laminado epóxico de fibra de carbono, detallado en el Documento 02) y evaluar una segunda iteración a mayor escala (clase 3–7 kg tipo *Condor*) cuando el proyecto requiera mayor autonomía y carga útil multisensor.
