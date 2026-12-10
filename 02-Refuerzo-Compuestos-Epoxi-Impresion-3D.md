# Refuerzo Estructural con Materiales Compuestos Epóxicos sobre Impresión 3D para Aplicaciones Aeronáuticas (UAV)

## 1. Resumen Ejecutivo

La manufactura aditiva por deposición de filamento fundido (**FDM / FFF**) permite fabricar geometrías aerodinámicas complejas (perfiles alares, góndolas de transición *tilt-rotor*, encastres y fuselajes integrados) a una fracción del tiempo y costo del mecanizado de moldes tradicionales. Sin embargo, las piezas impresas en 3D presentan limitaciones inherentes para estructuras primarias de aeronaves no tripuladas (**UAVs**): **anisotropía mecánica** (baja resistencia a la tracción intercapa en el eje $Z$), **módulo elástico limitado** frente a cargas de flexión alar y **degradación térmica o fluencia (*creep*)** bajo radiación solar y vibraciones de motores.

Este documento desarrolla en profundidad la investigación realizada sobre **manufactura híbrida (impresión 3D + materiales compuestos de matriz epóxica y fibra de carbono)**, abarcando:
1. El comportamiento químico y la adherencia interfacial de la resina epóxica sobre filamentos técnicos (**PETG** vs. **PA-CF / Nylon con fibra de carbono** y **PLA**).
2. La comparación técnica de los distintos formatos de refuerzo epóxico con carbono (recubrimientos/masillas, fibra cortada o forjada, y tejido continuo laminado).
3. El diseño y protocolo paso a paso para fabricar **tubos y largueros estructurales de alta rigidez imprimiendo un mandril tubular delgado en PETG y laminándolo exteriormente con tela tejida de fibra de carbono y resina epóxica de curado lento**.

---

## 2. Compatibilidad Interfacial: Resina Epóxica sobre Sustratos Impresos en 3D

La eficiencia estructural de una pieza híbrida (núcleo termoplástico impreso + piel exterior termoestable epóxica) depende críticamente de que **no ocurra delaminación en la interfase** bajo esfuerzos cortantes de flexión o torsión.

### 2.1 Comparativa de Polímeros Base (PETG vs. PA-CF vs. PLA)

| Propiedad / Criterio | **PETG** *(Polietileno Tereftalato Glicol)* | **PA-CF** *(Poliamida / Nylon con Fibra de Carbono corta)* | **PLA / LW-PLA** *(Ácido Poliláctico)* |
| :--- | :--- | :--- | :--- |
| **Energía superficial y adherencia al epoxi** | **Media-Alta (Muy buena tras lijado):** Polaridad moderada que permite buena humectación química y excelente anclaje mecánico en los surcos de capa. | **Baja-Media (Difícil sin tratamiento):** Las poliamidas (Nylon 6 / 66 / 12) son químicamente resistentes y semi-autolubricantes; tienden a repeler adhesivos epóxicos estándar si no se prepara agresivamente la superficie. | **Alta:** Excelente adherencia inicial con epoxi, pero limitada por el propio sustrato térmico. |
| **Higroscopicidad (absorción de humedad)** | Moderada; una vez seca e impresa, la pieza es dimensionalmente estable. | **Muy alta en PA6/PA66:** La humedad retenida en el nylon interfiere con la polimerización amina-epoxi en la interfase, generando microburbujas o pérdida de adhesión. | Baja-Moderada. |
| **Temperatura de deflexión térmica (HDT)** | **~70 – 80 °C:** Suficiente para operación a pleno sol en campo y para soportar la exotermia suave de resinas de laminación lenta. | **~140 – 180 °C:** Excelente resistencia térmica para bancadas de motores calientes. | **~50 – 55 °C:** Riesgo crítico de deformación en pista bajo sol intenso o durante el post-curado térmico del epoxi. |
| **Comportamiento a falla** | **Dúctil y tenaz:** Absorbe impactos sin estallar en fragmentos frágiles; acompaña la deformación antes de fracturar. | Rígido y resistente, aunque menos dúctil que el nylon puro por la carga de fibra corta. | Frágil a impactos bruscos. |
| **Costo e imprimibilidad** | Económico, fácil de imprimir sin cámara calefactada cerrada, baja contracción (*warping*). | Costoso, abrasivo (requiere boquilla de acero endurecido/rubí), exige secado continuo a 70–80 °C y cámara cerrada. | Muy económico y fácil de imprimir. |

### 2.2 Conclusión sobre Selección de Sustrato
* **¿Funciona el refuerzo epóxico sobre PA-CF?**
  Las piezas impresas en **PA-CF** ya poseen alta rigidez intrínseca en el plano $XY$ gracias a las microfibras cortas alineadas con la extrusión, pero el nylon presenta **baja afinidad química superficial con el epoxi**. Para lograr una unión estructural confiable sobre PA-CF se requiere secado previo en horno, lijado grueso (grano 80–120), limpieza exhaustiva con isopropanol anhidro y, preferentemente, flameado superficial (*flame treatment*) o promotores de adherencia para poliamidas. Por ello, usar PA-CF solo como núcleo interno de un laminado continuo resulta costoso y químicamente menos favorable.
* **¿Por qué el PETG es el sustrato óptimo como mandril estructural?**
  El **PETG** ofrece el equilibrio ideal para aeronaves experimentales: soporta temperaturas solares en terreno (~75 °C), no sufre la deformación prematura del PLA, es mucho más económico y fácil de imprimir en geometrías tubulares largas que el PA-CF, es tenaz ante vibraciones e impactos de aterrizaje, y desarrolla un **anclaje micromecánico sobresaliente con resinas epóxicas de laminación** gracias a la rugosidad natural entre capas FDM combinada con un lijado superficial ligero.

---

## 3. Evaluación de Formatos de Refuerzo Epóxico con Fibra de Carbono

No todas las combinaciones comercializadas como "epoxi con carbono" aportan resistencia estructural real a una aeronave. En la investigación se distinguieron tres categorías tecnológicas con desempeños radicalmente distintos:

### Opción 1: Solo Recubrimiento de Resina Epóxica o Masillas Epóxicas (*Epoxy Coating / Putty*)
* **Descripción:** Aplicación a brocha de resina epóxica pura (tipo recubrimiento *XTC-3D* o laminación sin tejido) o masillas epóxicas bicomponentes cargadas con polvo de carbono.
* **Efecto mecánico real:** Sella porosidades, suaviza aerodinámicamente las líneas de capa y mejora moderadamente la resistencia a la deslaminación superficial en $Z$, pero **aporta muy poco incremento en rigidez a flexión** (el módulo de Young de la resina epóxica pura ronda apenas 2,5 – 3,5 GPa, similar al del propio termoplástico, añadiendo peso muerto).

### Opción 2: Resina Epóxica con Fibra de Carbono Cortada o Molida (*Chopped / Milled / Forged Carbon*)
* **Descripción:** Mezcla de resina epóxica líquida con hebras cortas de fibra de carbono (fibras molidas de 0,2 mm o cortadas de 3–12 mm) aplicada como pasta de refuerzo en uniones, filetes (*fillets*), raíces alares o cavidades internas.
* **Efecto mecánico real:** Aumenta la rigidez local e isotrópica de adhesivos estructurales y refuerza concentradores de tensión (por ejemplo, encastres de bancadas de motor *tilt* o unión ala-fuselaje). Sin embargo, al ser fibras discontinuas y orientadas al azar, **no aprovecha la resistencia longitudinal a tracción de la fibra de carbono** (que supera los 230 GPa en módulo y 3.500 MPa en resistencia cuando es continua).

### Opción 3: Laminado Húmedo con Tela Tejida Continua de Fibra de Carbono + Resina Epóxica de Laminación (*Woven Carbon Cloth Wet Layup*)
* **Descripción:** Envoltura exterior de la pieza impresa mediante **tejido continuo de fibra de carbono** (tafetán/*plain* o sarga/*twill 2x2*, típicamente de 120 a 200 $\text{g/m}^2$, o manga trenzada tubular biaxial *braided carbon sleeve*) impregnado con **resina epóxica estructural de baja viscosidad y curado lento**.
* **Efecto mecánico real:** **Transforma por completo el desempeño mecánico de la pieza.** El núcleo impreso pasa a trabajar únicamente como mandril geométrico y soporte contra el pandeo local (*buckling*), mientras que la piel exterior continua de fibra de carbono absorbe prácticamente el **85 % – 95 % de los esfuerzos normales de tracción/compresión por flexión y los esfuerzos cortantes de torsión**.

---

## 4. Caso de Aplicación: Tubo Impreso en PETG Laminado con Tejido de Carbono

### 4.1 Mecánica Estructural del Conjunto Híbrido (Mandril PETG + Piel CFRP)
Al imprimir un tubo de pared delgada en **PETG** y envolverlo exteriormente con **tela tejida continua de fibra de carbono + resina epóxica de laminación** (la *3.ª opción* evaluada), se obtiene una viga tubular compuesta de **altísima resistencia y rigidez específica**:

1. **Momento de inercia máximo ($I = \frac{\pi}{64}(D_{\text{ext}}^4 - D_{\text{int}}^4)$):**
   Al colocar la fibra de carbono exactamente en el **perímetro exterior** del tubo de PETG, el material de mayor módulo elástico ($E_{\text{CFRP}} \approx 60\text{–}70\text{ GPa}$ en tejido bidireccional, frente a $E_{\text{PETG}} \approx 2,1\text{ GPa}$) queda situado a la distancia máxima respecto del eje neutro, maximizando la rigidez flexural $EI$ y torsional $GJ$ con el mínimo peso de carbono posible.
2. **Eliminación de la debilidad intercapa del eje $Z$:**
   Los tubos largos impresos verticalmente en FDM suelen fracturarse fácilmente entre capas horizontales cuando se someten a flexión (como el larguero principal de un ala de 800 mm o un *boom* de cola de un VTOL). Las hebras continuas longitudinales ($0^\circ$) del tejido de carbono puentean todas las capas del PETG de extremo a extremo, impidiendo la apertura de grietas intercapa.
3. **Resistencia a torsión aerodinámica y cargas de *tilt-rotor*:**
   En una arquitectura como el **MiniHawk-VTOL** o un *QuadPlane*, los motores montados en brazos generan fuertes momentos torsores sobre los tubos soporte. Orientando una capa de tejido o manga trenzada a **$\pm 45^\circ$**, la rigidez torsional se multiplica drásticamente, eliminando oscilaciones elásticas que desestabilizan el giroscopio del autopiloto.
4. **Geometrías personalizadas imposibles con tubos comerciales estándar:**
   A diferencia de comprar un tubo pultruido cilíndrico comercial (que solo existe en diámetros fijos y fibras unidireccionales propensas a rajarse longitudinalmente al apretar abrazaderas), imprimir el mandril en PETG permite fabricar:
   * Tubos de **sección elíptica, cuadrada con esquinas redondeadas o cónica ahusada** hacia la punta del ala.
   * **Orejetas de montaje, topes angulares para góndolas *tilt*, pasacables internos y asientos planos para servos** ya integrados monolíticamente en el mandril antes de laminar.

---

## 5. Protocolo de Fabricación Recomendado en Laboratorio

Para garantizar resistencia aeronáutica real y evitar exceso de peso por acumulación de resina, se recomienda el siguiente procedimiento técnico:

### Paso 1: Diseño e Impresión del Mandril Tubular en PETG
* **Espesor de pared del mandril:** Imprimir el tubo de PETG lo más ligero posible pero capaz de no colapsar al comprimir el laminado: **2 perímetros** (boquilla 0,4 mm → pared de ~0,8 – 1,0 mm), sin relleno sólido innecesario (o con costillas internas tipo *bamboo* cada 60–80 mm para impedir el ovalamiento bajo flexión).
* **Secado del filamento:** Secar la bobina de PETG (60–65 °C durante 4–6 h) antes de imprimir para evitar porosidad y *stringing*.

### Paso 2: Preparación Superficial del PETG
1. **Lijado mecánico:** Lijar toda la superficie exterior del tubo con lija al agua grano **120 a 180** en patrón cruzado hasta eliminar completamente el brillo superficial del PETG.
2. **Desengrase:** Limpiar con paño sin pelusa humedecido en **alcohol isopropílico (IPA ≥ 99 %)** para retirar polvo y grasa de manipulación. No tocar el tubo sin guantes de nitrilo después de este paso.

### Paso 3: Selección de Materiales Compuestos
* **Resina:** Usar exclusivamente **resina epóxica de laminación estructural de baja viscosidad** (~300–600 mPa·s) y **curado lento** (tiempo de trabajo o *pot life* de 30–60 min).
  * *Precaución:* No utilizar adhesivos epóxicos rápidos de ferretería ("epoxi 5 minutos") ni resinas gruesas de joyería/mesas de río; son demasiado viscosas para impregnar la fibra y tienen propiedades mecánicas y térmicas inferiores.
  * *Control térmico:* Un curado lento evita picos exotérmicos que puedan reblandecer el mandril de PETG ($T_g \approx 75\text{–}80\text{ °C}$).
* **Refuerzo textil:**
  * **Tejido Twill 2x2 de 3K ($160\text{–}200\text{ g/m}^2$):** Se adapta con facilidad a superficies curvas sin deshilacharse tanto como el tejido plano.
  * **Alternativa óptima para tubos:** **Manga tubular trenzada biaxial de fibra de carbono (*Braided Carbon Fiber Sleeve*)**. Se desliza como un calcetín sobre el tubo de PETG; al estirarla longitudinalmente se ajusta con apriete uniforme a todo el diámetro sin costura lateral de solape.

### Paso 4: Laminado y Compactación (Clave para Alta Relación Resistencia/Peso)
Un error común en laminado manual es dejar exceso de resina (la resina extra solo aporta peso frágil, no resistencia; la fracción ideal es ~50–55 % fibra / 45–50 % resina en peso):
1. Aplicar una película muy fina de resina de imprimación ("*tack coat*") sobre el tubo de PETG.
2. Envolver con **1 a 2 vueltas** de tela de carbono (dejando un solape longitudinal de ~8–10 mm si es tela plana, o deslizando la manga trenzada) e impregnar uniformemente con brocha o espátula plástica desde adentro hacia afuera.
3. **Compactación exterior (imprescindible):**
   * Envolver helicoidalmente con **cinta perforada (*peel ply*)** o **cinta termocontraíble para compuestos (* Dunstone Hi-Shrink Tape* / cinta eléctrica de PVC invertida con el adhesivo hacia afuera y microperforada)** aplicando tensión firme desde un extremo al otro.
   * Esta presión radial expulsa las microburbujas de aire y exprime el exceso de resina, dejando una pared compacta, delgada, lisa y fuertemente adherida al PETG.

### Paso 5: Curado y Post-Curado Controlado
* Dejar curar a temperatura ambiente (20–25 °C) durante **24 horas** colgado verticalmente o apoyado en los extremos para evitar deformaciones.
* **Post-curado suave opcional:** Una cámara térmica controlada a **50–55 °C durante 4–6 horas** (manteniéndose siempre al menos 20 °C por debajo de la $T_g$ del PETG) eleva el grado de reticulación de la matriz epóxica y aumenta su resistencia térmica en servicio.

---

## 6. Aplicaciones Directas en la Plataforma UAV del Laboratorio

Esta técnica híbrida **PETG + Tejido de Carbono Epóxico** permite resolver varios componentes críticos de las plataformas VTOL investigadas:
1. **Largueros alares a medida (*Custom Wing Spars*):** Fabricación en el propio laboratorio de largueros con conicidad o diedro integrado cuando no se disponga localmente de tubos pultruidos exactos (como el tubo de 640 × 6,5 mm especificado en el MiniHawk-VTOL) o al escalar la envergadura a 1,2 – 2,0 m.
2. **Brazos portamotores (*VTOL Booms*) con bancadas integradas:** Impresión de brazos de sección aerodinámica (perfil gota/elíptico en vez de cilindro redondo para reducir el bloqueo del flujo de hélice en *hover* y la resistencia en crucero) reforzados exteriormente con manga de carbono.
3. **Mástil rígido ultraligero para el sensor ultrasónico de viento:** Un tubo delgado de PETG recubierto con 1 capa de carbono permite elevar o adelantar la sonda anemométrica con alta frecuencia natural de vibración (alta rigidez con mínima masa en voladizo), evitando resonancias que contaminen las mediciones de viento o acelerometría.
