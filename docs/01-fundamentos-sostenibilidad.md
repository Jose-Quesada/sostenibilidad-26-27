---
icon: lucide/globe
title: "01 · Fundamentos de sostenibilidad y marcos internacionales"
description: "Concepto de sostenibilidad, triple dimensión ASG/ESG, hitos y cumbres internacionales, Agenda 2030 y los 17 ODS aplicados al sector tecnológico."
modulo: "Sostenibilidad (1708)"
unidad: 1
---

# 01 · Fundamentos de sostenibilidad y marcos internacionales

<span class="badge badge-ra">RA1 · Criterios a, b, c</span>
<span class="badge badge-tic">Sector Informática & TIC</span>
<span class="badge badge-cloud">Cloud & Data Centers</span>
<span class="badge badge-e">Marcos Globales & ODS</span>

**Resultados de aprendizaje:** ==RA1== (criterios a, b, c) · ==RA2== (introducción contextual)  
**Duración orientativa:** 4 horas lectivas

!!! note "Objetivo de la unidad"
    Capacitar al futuro profesional de Informática y Comunicaciones para describir con rigor el concepto de sostenibilidad, identificar los grandes marcos y tratados internacionales (desde el Informe Brundtland hasta el Pacto Verde Europeo) y priorizar de forma crítica los Objetivos de Desarrollo Sostenible (ODS) de la Agenda 2030 directamente vinculados al sector TIC.

<div class="stat-grid">
  <div class="stat-card">
    <div class="stat-number">1,5 °C</div>
    <div class="stat-label">Límite ideal Acuerdo de París (COP21)</div>
  </div>
  <div class="stat-card">
    <div class="stat-number">6 / 9</div>
    <div class="stat-label">Límites planetarios ya superados</div>
  </div>
  <div class="stat-card">
    <div class="stat-number">2050</div>
    <div class="stat-label">Neutralidad climática UE (Net Zero)</div>
  </div>
  <div class="stat-card">
    <div class="stat-number">-55 %</div>
    <div class="stat-label">Reducción emisiones 2030 (Fit for 55)</div>
  </div>
</div>

---

## 1. ¿Qué es la sostenibilidad?

### 1.1 Definición clásica (Informe Brundtland, 1987)

El concepto contemporáneo de sostenibilidad se formalizó internacionalmente en ==1987== en el informe ==*«Our Common Future»* (Nuestro Futuro Común)==, elaborado por la Comisión Mundial sobre Medio Ambiente y Desarrollo de la ONU, presidida por Gro Harlem Brundtland:

???+ quote "Definición canónica · Informe Brundtland (ONU, 1987)"
    > **Desarrollo sostenible:** *«Aquel que ==satisface las necesidades del presente sin comprometer la capacidad de las generaciones futuras== para satisfacer sus propias necesidades».*

Esta definición universal introduce dos principios rectores que articulan todo el módulo:

Desarrollo sostenible
:   ==Proceso dinámico== de cambio y evolución en el que la explotación de los recursos, la dirección de las inversiones y la orientación del desarrollo tecnológico están en armonía y mejoran el potencial actual y futuro.

Límites planetarios
:   ==Fronteras ecológicas seguras== dentro de las cuales la humanidad puede operar, reconociendo que los recursos naturales (agua, minerales, energía fósil) y la capacidad de absorción de residuos de la Tierra son **finitos**. Actualmente, ==6 de los 9 límites planetarios ya han sido superados==.

---

### 1.2 La triple dimensión (Triple Balance o Pilares ASG / ESG)

La sostenibilidad **no es un concepto exclusivamente ambiental**. Se sustenta en el ==equilibrio indisociable de tres dimensiones interdependientes== conocidas por las siglas ==ASG== (**Ambiental, Social y Gobernanza**) o, en inglés, ==ESG== (*Environmental, Social, Governance*):

```mermaid
flowchart LR
    subgraph Pilares ["Modelo del Triple Balance (ASG / ESG) en TIC"]
        direction TB
        E["🌿 AMBIENTAL (E)<br/>Consumo eléctrico CPD · Emisiones CO₂<br/>Huella hídrica · Residuos RAEE"]
        S["👥 SOCIAL (S)<br/>Accesibilidad WCAG · Brecha digital<br/>Salud laboral · Ética y sesgos IA"]
        G["⚖️ GOBERNANZA (G)<br/>Privacidad RGPD · Ciberseguridad NIS2<br/>Reporte CSRD · Anti-Greenwashing"]
    end

    E --> R(("🏆 Producto o<br/>Servicio TIC<br/>Sostenible"))
    S --> R
    G --> R

    classDef env fill:#dcfce7,stroke:#15803d,stroke-width:2px,color:#0f172a
    classDef soc fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    classDef gov fill:#f3e8ff,stroke:#7e22ce,stroke-width:2px,color:#0f172a
    classDef res fill:#fef3c7,stroke:#b45309,stroke-width:2.5px,color:#0f172a

    class E env
    class S soc
    class G gov
    class R res
```

Explora a continuación la aplicación directa de cada pilar en la industria informática:

=== "🌿 Dimensión Ambiental (E - Environmental)"
    <span class="badge badge-e">Planeta y recursos</span>

    Examina el impacto directo e indirecto de las operaciones tecnológicas sobre los ecosistemas.

    * **Consumo eléctrico:** Suministro energético masivo de servidores, centros de datos y redes de telecomunicaciones.
    * **Emisiones GEI:** Huella de carbono derivada de los Alcances 1, 2 y 3 (fabricación y transporte de hardware).
    * **Huella hídrica:** Millones de litros de agua evaporada empleados en ==sistemas de refrigeración evaporativa== para enfriar racks de alta densidad (especialmente clústeres de IA).
    * **Residuos electrónicos (RAEE):** Gestión de chatarra electrónica, baterías de litio y fin de vida útil de terminales.

=== "👥 Dimensión Social (S - Social)"
    <span class="badge badge-s">Personas y derechos</span>

    Analiza la relación de la empresa tecnológica con las personas, empleados, usuarios y comunidades locales.

    * **Cadena de suministro:** Extracción de minerales críticos (cobalto, coltán, tierras raras) y condiciones laborales dignas.
    * **Brecha digital y accesibilidad:** Garantizar que los servicios web y apps no excluyan a personas mayores o con discapacidad (==estándar WCAG==).
    * **Salud laboral y ergonomía:** Teletrabajo sostenible, desconexión digital y salud mental de equipos de desarrollo.
    * **Ética de la Inteligencia Artificial:** Prevención de ==sesgos algorítmicos discriminatorios== y respeto a los derechos fundamentales.

=== "⚖️ Dimensión de Gobernanza (G - Governance)"
    <span class="badge badge-g">Ética y cumplimiento</span>

    Evalúa cómo se estructura la dirección, el cumplimiento normativo y la integridad corporativa.

    * **Ciberseguridad y privacidad:** Cumplimiento riguroso del ==RGPD== y directivas de ciberresiliencia (==NIS2==).
    * **Transparencia en el reporte:** Divulgación veraz de memorias de sostenibilidad según la directiva europea ==CSRD==.
    * **Prevención de Greenwashing:** Prohibición de afirmaciones ambientales engañosas sin respaldo técnico medible.
    * **Comités de ética tecnológica:** Protocolos sobre uso de datos de clientes, propiedad intelectual y derechos de autor.

!!! warning "Clave de examen para DAW / DAM · Las tres dimensiones son obligatorias"
    En el sector del desarrollo de software e infraestructuras, la dimensión de **Gobernanza (G)** y la **Social (S)** son tan críticas como la ambiental: ==un software con consumo energético casi nulo, pero que filtra contraseñas de usuarios o discrimina por sesgos algorítmicos, **NO es sostenible**==.

---

### 1.3 Glosario de términos clave y diferencias esenciales

<div class="two-cols">
  <div class="card-box" markdown="1">
  <span class="badge badge-e">Estado de equilibrio</span>

  **Sostenibilidad**  
  Es la ==propiedad o estado de equilibrio== de un sistema ecológico, económico o social que le permite mantenerse y autorregularse a lo largo del tiempo sin degradar sus recursos.
  </div>

  <div class="card-box" markdown="1">
  <span class="badge badge-tic">Proceso dinámico</span>

  **Desarrollo sostenible**  
  Es el ==proceso continuo y planificado==, guiado por políticas públicas y decisiones de ingeniería, orientado a alcanzar y sostener ese estado de equilibrio.
  </div>
</div>

Transición ecológica
:   ==Camino planificado, regulatorio y temporal== para transformar el modelo socioeconómico actual basado en combustibles fósiles hacia uno ==descarbonizado, circular y justo==.

Economía verde
:   Modelo productivo impulsado por la ONU (PNUMA) que busca el progreso humano y la equidad social al tiempo que reduce significativamente los riesgos ambientales y las escaseces ecológicas.

Greenwashing (Ecolavado)
:   <span class="badge badge-alerta">Muy preguntado</span> Práctica desleal de marketing y relaciones públicas en la que una empresa transmite una ==imagen engañosa de responsabilidad ecológica sin acometer transformaciones reales ni auditadas==.

---

## 2. Cronología de los marcos internacionales

El criterio ==RA1.b== exige identificar con precisión la evolución histórica de los tratados, cumbres y directivas internacionales:

```mermaid
flowchart TD
    subgraph F1 ["Etapa 1 · Bases conceptuales y primeros acuerdos ONU (1987–2012)"]
        direction LR
        C1987["📘 1987<br/>Informe Brundtland<br/>Our Common Future"]
        C1992["🌍 1992<br/>Cumbre de Río<br/>Agenda 21 · CMNUCC"]
        C2000["🎯 2000<br/>Cumbre del Milenio<br/>8 ODM (2000–2015)"]
        C2012["🌱 2012<br/>Cumbre Río+20<br/>Economía Verde"]
        C1987 --> C1992 --> C2000 --> C2012
    end

    subgraph F2 ["Etapa 2 · Compromisos vinculantes, Agenda 2030 y Unión Europea (2015–2022)"]
        direction LR
        C2015A["🤝 2015<br/>Agenda 2030 (ONU)<br/>17 ODS · 169 metas"]
        C2015B["🌡️ 2015<br/>Acuerdo de París<br/>COP21 (< 2 °C / 1,5 °C)"]
        C2019["🇪🇺 2019<br/>Pacto Verde Europeo<br/>Net Zero 2050 · -55%"]
        C2022["🐾 2022<br/>Kunming-Montreal<br/>Meta 30x30"]
        C2015A --> C2015B --> C2019 --> C2022
    end

    F1 ==> F2

    classDef stage1 fill:#e0f2fe,stroke:#0284c7,stroke-width:1.5px,color:#0f172a
    classDef stage2 fill:#dcfce7,stroke:#15803d,stroke-width:1.5px,color:#0f172a
    classDef eu fill:#ede9fe,stroke:#6d28d9,stroke-width:2px,color:#0f172a

    class C1987,C1992,C2000,C2012 stage1
    class C2015A,C2015B,C2022 stage2
    class C2019 eu
```

### 2.1 Principales cumbres y acuerdos globales

| Año | Cumbre / Instrumento | Hito principal (Clave de repaso) | Conexión con el Sector TIC |
|:---:|:---|:---|:---|
| **1992** | **Cumbre de la Tierra (Río de Janeiro)** | Nace la ==Agenda 21== y las convenciones marco sobre Cambio Climático (==CMNUCC==) y Biodiversidad. | Inicio de la monitorización ambiental de infraestructuras globales. |
| **2000** | **Cumbre del Milenio (ONU)** | Creación de los ==8 Objetivos de Desarrollo del Milenio (ODM)== (2000–2015), precursores de los ODS. | Inclusión por primera vez de la brecha digital y acceso a telefonía. |
| **2012** | **Cumbre Río+20** | Informe *«El futuro que queremos»* que consolida la ==Economía Verde== como pilar global. | Reconocimiento de las TIC como palanca para la eficiencia energética. |
| **2015** | **Acuerdo de París (COP21)** | Compromiso vinculante de limitar el calentamiento ==muy por debajo de 2 °C, aspirando a 1,5 °C==. Cada país aporta sus NDC. | Compromiso de grandes tecnológicas con acuerdos PPA 100 % renovables. |
| **2015** | **Cumbre de Nueva York (ONU)** | Aprobación unánime de la ==Agenda 2030== con sus ==17 ODS y 169 metas== universales. | Eje vertebrador del diagnóstico ASG en empresas tecnológicas. |
| **2022** | **Kunming-Montreal (COP15 Biodiversidad)** | Marco Global de Biodiversidad con la meta **30x30** (proteger el 30 % de tierra y océanos). | Presión regulatoria sobre la minería de litio, cobalto y tierras raras. |

---

### 2.2 El marco normativo de la Unión Europea (Pacto Verde)

El ==Pacto Verde Europeo (*European Green Deal*, 2019)== es la estrategia comunitaria para lograr que Europa sea el primer continente ==climáticamente neutro en 2050==, reduciendo las emisiones netas en al menos un ==55 % en 2030== respecto a 1990 (paquete ==*Fit for 55*==).

```mermaid
flowchart TD
    PVE["🇪🇺 PACTO VERDE EUROPEO (2019)<br/>Neutralidad climática 2050 · -55 % emisiones en 2030 (Fit for 55)"]

    CSRD["📊 Directiva CSRD<br/>(2022/2464)<br/>Reporte ESG obligatorio<br/>con Doble Materialidad"]
    ESPR["⚙️ Reglamento ESPR<br/>(2024/1781)<br/>Ecodiseño obligatorio y<br/>derecho a reparar"]
    TAX["🏷️ Taxonomía Verde<br/>(UE 2020/852)<br/>Clasificación oficial de<br/>actividades sostenibles"]
    RAEE["♻️ Directiva RAEE<br/>(2012/19/UE)<br/>Gestión de residuos<br/>eléctricos y electrónicos"]

    PVE --> CSRD
    PVE --> ESPR
    PVE --> TAX
    PVE --> RAEE

    classDef root fill:#1e3a8a,stroke:#1e40af,stroke-width:2px,color:#ffffff
    classDef norm1 fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#0f172a
    classDef norm2 fill:#dcfce7,stroke:#15803d,stroke-width:1.5px,color:#0f172a
    classDef norm3 fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#0f172a
    classDef norm4 fill:#f3e8ff,stroke:#7e22ce,stroke-width:1.5px,color:#0f172a

    class PVE root
    class CSRD norm1
    class ESPR norm2
    class TAX norm3
    class RAEE norm4
```

!!! warning "Cambio de paradigma · De la voluntariedad a la obligación legal"
    La sostenibilidad ha dejado de ser una declaración voluntaria de marketing. Normas como la ==Directiva CSRD== (informes de sostenibilidad obligatorios y auditados bajo doble materialidad), el ==Reglamento ESPR== (ecodiseño y derecho a reparar) y la ==Directiva RAEE== (residuos electrónicos) imponen **obligaciones legales directas** al sector tecnológico.

---

## 3. La Agenda 2030 y los 17 ODS en el Sector TIC

Aprobada en septiembre de ==2015== por los 193 Estados miembros de la ONU, la **Agenda 2030** propone ==17 Objetivos de Desarrollo Sostenible (ODS) y 169 metas== para erradicar la pobreza, proteger el planeta y asegurar la prosperidad global bajo el lema: *«No dejar a nadie atrás»*.

### 3.1 Los ODS prioritarios para un profesional informático

No todos los ODS impactan con la misma intensidad en un proyecto de software o de infraestructura. En el módulo 1708 priorizamos los siguientes objetivos (los marcados con ⭐ son los más directamente ligados a la práctica diaria en DAW/DAM):

| ODS | Nombre del Objetivo | Relevancia crítica en el sector TIC |
|:---:|:---|:---|
| ⭐ **ODS 7** | ⚡ **Energía asequible y no contaminante** | ==Suministro 100 % renovable== para centros de procesamiento de datos (CPD), servidores cloud e infraestructuras de IA. |
| ⭐ **ODS 9** | 🚀 **Industria, innovación e infraestructura** | Despliegue de redes de fibra y 5G eficientes, *green cloud*, arquitecturas de software sostenibles e I+D verde. |
| ⭐ **ODS 12** | 🔄 **Producción y consumo responsables** | ==Fabricación modular== de dispositivos, ==lucha contra la obsolescencia programada==, ecodiseño de hardware y reutilización de RAEE. |
| ⭐ **ODS 13** | 🌍 **Acción por el clima** | Descarbonización de la cadena de valor (Alcances 1, 2 y 3) y reducción de la huella de CO₂ por consulta o transacción web. |
| ⭐ **ODS 6** | 💧 **Agua limpia y saneamiento** | Minimización de la ==huella hídrica en refrigeración evaporativa== de centros de datos y modelos de IA generativa. |
| **ODS 5** | ⚖️ **Igualdad de género** | Erradicación de la brecha de género en vocaciones STEM y en puestos de desarrollo y liderazgo tecnológico. |
| **ODS 8** | 💼 **Trabajo decente y crecimiento** | Condiciones laborales éticas y libres de explotación en la extracción de minerales y ensamblaje electrónico. |
| **ODS 10** | 🤝 **Reducción de las desigualdades** | Erradicación de la brecha digital de acceso y uso, precios asequibles e interfaces accesibles (WCAG). |
| **ODS 16** | 🛡️ **Paz, justicia e instituciones sólidas** | Ética de algoritmos de IA, privacidad por diseño (RGPD), transparencia y ciberseguridad ciudadana. |
| ⭐ **ODS 17** | 🌐 **Alianzas para lograr los objetivos** | ==Estándares abiertos, código abierto== (ej.: *Green Software Foundation*), consorcios de neutralidad climática e interoperabilidad. |

!!! example "Caso real en la industria · El reto del agua en la IA generativa (ODS 6 y ODS 13)"
    Entrenar y operar un gran modelo de lenguaje (LLM) requiere millones de litros de agua potable en ==torres de refrigeración evaporativa== de centros de datos. Investigadores de la Universidad de California estiman que generar entre 20 y 50 consultas complejas a un modelo de IA consume indirectamente cerca de medio litro de agua. Por este motivo, gigantes como Google y Microsoft se han fijado metas de **reposición hídrica neta positiva** para 2030.

---

## 4. Conceptos complementarios indispensables

### 4.1 Principio de Doble Materialidad (CSRD)

La directiva europea **CSRD** exige que las empresas informáticas analicen la sostenibilidad en ==dos direcciones complementarias==:

```mermaid
flowchart LR
    IMP["🌍 MATERIALIDAD DE IMPACTO<br/>(Inside-Out · De dentro hacia afuera)<br/>────────────────────<br/>Efecto de la empresa TIC sobre<br/>el planeta y las personas<br/>(CO₂, agua, RAEE, sesgos IA)"]

    EMP["🏢 EMPRESA<br/>TECNOLÓGICA<br/>(DAW / DAM / Cloud)"]

    FIN["💶 MATERIALIDAD FINANCIERA<br/>(Outside-In · De fuera hacia adentro)<br/>────────────────────<br/>Efecto del entorno externo sobre<br/>las finanzas de la empresa<br/>(multas, impuestos CO₂, falta de chips)"]

    EMP -- "Impacta al entorno" --> IMP
    FIN -- "Afecta a resultados" --> EMP

    classDef imp fill:#dcfce7,stroke:#15803d,stroke-width:2px,color:#0f172a
    classDef emp fill:#1e3a8a,stroke:#1e40af,stroke-width:2px,color:#ffffff
    classDef fin fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#0f172a

    class IMP imp
    class EMP emp
    class FIN fin
```

<div class="two-cols">
  <div class="card-box" markdown="1">
  <span class="badge badge-e">Inside-Out</span>

  **Materialidad de Impacto**  
  Mide cómo ==la actividad de la empresa informática afecta al medio ambiente y a las personas== (emisiones de CO₂ de servidores, generación de RAEE o sesgos en sus algoritmos de IA).
  </div>

  <div class="card-box" markdown="1">
  <span class="badge badge-alerta">Outside-In</span>

  **Materialidad Financiera**  
  Mide cómo ==los factores externos (cambio climático, escasez de semiconductores, multas o impuestos al carbono) generan riesgos u oportunidades económicas== en las finanzas de la empresa.
  </div>
</div>

---

### 4.2 Los tres alcances de la huella de carbono (GHG Protocol)

El estándar internacional **GHG Protocol** clasifica las emisiones de gases de efecto invernadero de cualquier organización en ==tres alcances (*Scopes*)==:

```mermaid
flowchart LR
    S1["🔥 ALCANCE 1 (Scope 1)<br/>Emisiones DIRECTAS<br/>────────────────<br/>Fuentes propias o controladas:<br/>generadores diésel de CPD,<br/>vehículos corporativos"]

    S2["⚡ ALCANCE 2 (Scope 2)<br/>Indirectas por ENERGÍA<br/>────────────────<br/>Electricidad, calor o vapor<br/>comprados a la red para<br/>servidores y oficinas"]

    S3["🌐 ALCANCE 3 (Scope 3)<br/>CADENA DE VALOR COMPLETA<br/>────────────────<br/>Fabricación de hardware, logística,<br/>uso del software por clientes y RAEE<br/>★ 70 % – 85 % EN EL SECTOR TIC ★"]

    S1 --- S2 --- S3

    classDef sc1 fill:#fee2e2,stroke:#dc2626,stroke-width:1.5px,color:#0f172a
    classDef sc2 fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#0f172a
    classDef sc3 fill:#dcfce7,stroke:#15803d,stroke-width:2.5px,color:#0f172a

    class S1 sc1
    class S2 sc2
    class S3 sc3
```

* **Alcance 1 (*Scope 1* — Emisiones directas):** Generadas por fuentes propiedad o bajo control directo de la empresa (ej.: ==generadores diésel de emergencia== en un centro de datos o vehículos propios).
* **Alcance 2 (*Scope 2* — Emisiones indirectas por energía):** Derivadas de la ==electricidad, calor o vapor comprados a la red== para alimentar servidores y oficinas.
* **Alcance 3 (*Scope 3* — Cadena de valor completa):** Todas las demás emisiones indirectas aguas arriba y aguas abajo (extracción de minerales, fabricación de portátiles, logística, uso del software por los clientes y tratamiento de residuos al final de su vida útil). ==En el sector TIC es con diferencia el mayor: representa entre el **70 % y el 85 %** de la huella total==.

---

## 5. Guía de repaso rápido para el examen

!!! abstract "Mapa de repaso exprés · Todo lo esencial de la Unidad 01"
    === "1. Conceptos y ASG"
        * **Informe Brundtland (1987 · *Our Common Future*):** Satisfacer necesidades presentes sin comprometer las futuras.
        * **Sostenibilidad vs. Desarrollo sostenible:** Estado de equilibrio frente a proceso dinámico para alcanzarlo.
        * **Límites planetarios:** Fronteras ecológicas seguras; ==6 de 9 superados==.
        * **Transición ecológica:** Camino planificado hacia un modelo descarbonizado, circular y justo.
        * **Greenwashing:** Marketing ecológico engañoso sin transformaciones reales ni auditadas.
        * **Triple Balance (ASG / ESG):** **A**mbiental (electricidad, agua CPD, RAEE) + **S**ocial (WCAG, brecha digital, salud laboral, ética IA) + **G**obernanza (RGPD, NIS2, CSRD, comités éticos). Las 3 son obligatorias.

    === "2. Cumbres y Normativa UE"
        * **Río 1992:** Agenda 21, CMNUCC y Biodiversidad.
        * **Milenio 2000:** 8 ODM (2000–2015), precursores de los ODS.
        * **Río+20 (2012):** Consolidación de la **Economía Verde**.
        * **París 2015 (COP21):** Límite vinculante **< 2 °C**, aspirando a **1,5 °C**.
        * **Pacto Verde Europeo (2019):** **Neutralidad climática en 2050** y **-55 % en 2030 (*Fit for 55*)**.
        * **Directiva CSRD:** Reporte ESG obligatorio y auditado con doble materialidad.
        * **Reglamento ESPR:** Ecodiseño y derecho a reparar. **Directiva RAEE:** Residuos electrónicos.

    === "3. ODS, Doble Materialidad y Alcances"
        * **Agenda 2030 (2015):** **17 ODS** y **169 metas** (*«No dejar a nadie atrás»*).
        * **ODS clave en TIC:** **ODS 7** (energía renovable en CPD), **ODS 12** (modularidad, contra obsolescencia, RAEE), **ODS 6** (agua en refrigeración de CPD/IA), **ODS 17** (estándares abiertos y *Green Software Foundation*).
        * **Doble Materialidad:** **Impacto (*Inside-Out*)** = empresa → planeta/personas · **Financiera (*Outside-In*)** = entorno externo → finanzas de la empresa.
        * **GHG Protocol:** **Alcance 1** (directas propias) · **Alcance 2** (electricidad comprada) · **Alcance 3** (cadena de valor, ==70 %–85 % en TIC==).

    === "4. Checklist de cifras clave"
        - [x] **1987:** Informe Brundtland (*Our Common Future*).
        - [x] **6 de 9:** Límites planetarios ya superados.
        - [x] **< 2 °C / 1,5 °C:** Límites de temperatura del Acuerdo de París (2015).
        - [x] **17 ODS / 169 metas:** Agenda 2030 (2015).
        - [x] **2050 y -55 % (2030):** Metas del Pacto Verde Europeo (*Fit for 55*).
        - [x] **70 % – 85 %:** Peso del Alcance 3 (*Scope 3*) en el sector tecnológico.

---

## 6. Cuestionario interactivo de autoevaluación

??? question "¿Cuál es la diferencia sustancial entre 'Sostenibilidad' y 'Desarrollo Sostenible'?"
    ???+ success "Respuesta técnica"
        La **sostenibilidad** es una propiedad o estado de equilibrio en el que un sistema se mantiene en el tiempo sin degradar sus recursos. El **desarrollo sostenible** es el proceso dinámico, guiado por políticas públicas y decisiones de ingeniería, orientado a alcanzar ese estado de equilibrio.

??? question "¿Por qué la directiva CSRD de la Unión Europea es tan disruptiva para las consultoras y empresas de desarrollo de software?"
    ???+ success "Respuesta técnica"
        Porque convierte los informes ASG en una obligación legal con validez mercantil equiparable a las cuentas financieras anuales. Exige auditar mediante el principio de **doble materialidad** tanto el impacto de la actividad digital en el planeta como los riesgos financieros climáticos sobre el negocio, erradicando el greenwashing.

??? question "¿En qué consisten los 3 Alcances de emisiones de CO₂ y cuál suele ser el más voluminoso en empresas de software?"
    ???+ success "Respuesta técnica"
        * **Alcance 1:** Emisiones directas de fuentes propias (generadores diésel de CPD).
        * **Alcance 2:** Emisiones indirectas por electricidad comprada de la red.
        * **Alcance 3:** Emisiones indirectas de toda la cadena de valor (fabricación de hardware, uso del software por usuarios finales y reciclaje).  
        En el sector tecnológico, el **Alcance 3** es con diferencia el mayor (representa entre el **70 % y el 85 %** del total).

---

## 7. Actividad práctica guiada · «Ruta ODS de una empresa TIC»

| Parámetro | Detalle operativo |
|---|---|
| **Modalidad** | Parejas de trabajo (máximo 3 alumnos). |
| **Tiempo de ejecución** | 1 sesión lectiva de investigación (50 min) + 1 sesión de defensa (5 min por pareja). |
| **Criterios asociados** | ==RA1.b==, ==RA1.c== (arranque del Proyecto Integrador T1). |
| **Entregables** | Lámina/Infografía digital «Ruta ODS» + Hoja de justificación y fuentes. |

### Enunciado del reto

Seleccionad una de las organizaciones tecnológicas del [Banco de Casos de Estudio](09-casos-empresas-sector-informatico.md) (ej.: *Microsoft, HP, Google, Dell, Indra/Minsait, Amazon Web Services o una startup nacional*) y construid su **Hoja de Ruta ODS**:

1. **Selección fundamentada:** Escoged entre **3 y 5 ODS prioritarios**, vinculando cada uno a un aspecto ASG con datos numéricos verificables de su último informe de sostenibilidad.
2. **Justificación de descartes:** Explicad formalmente por qué descartáis al menos 2 ODS que a priori parecían relevantes pero no forman parte del núcleo material de la actividad de la empresa.
3. **Marcos regulatorios:** Identificad qué dos normativas o acuerdos internacionales (ej. Acuerdo de París, CSRD, Directiva RAEE) condicionan directamente a la empresa elegida.

```mermaid
flowchart LR
    A["1. Elegir<br/>Empresa TIC"] --> B["2. Investigar<br/>Memoria ASG / GRI"]
    B --> C["3. Seleccionar<br/>3–5 ODS Prioritarios"]
    B --> D["4. Argumentar<br/>2 Descartes de ODS"]
    C --> E["5. Vincular Marcos<br/>(CSRD, París, RAEE)"]
    D --> E
    E --> F["6. Infografía y<br/>Defensa Oral (5 min)"]

    classDef step fill:#e0f2fe,stroke:#0284c7,stroke-width:1.5px,color:#0f172a
    classDef out fill:#dcfce7,stroke:#15803d,stroke-width:2px,color:#0f172a

    class A,B,C,D,E step
    class F out
```

### Rúbrica de corrección analítica (10 Puntos)

* **Rigor y datos verificables (35% - 3,5 pts):** Los ODS elegidos se sustentan en cifras reales (PUE, MWh de renovables, % de reciclaje) y no en declaraciones genéricas de marketing.
* **Coherencia en los descartes (25% - 2,5 pts):** Justificación sólida de por qué determinados ODS no resultan prioritarios para el modelo de negocio tecnológico analizado.
* **Marcos internacionales y normativa (20% - 2,0 pts):** Correcta vinculación con la Agenda 2030, el Acuerdo de París y la directiva europea CSRD o taxonomía verde.
* **Calidad de la infografía y defensa oral (20% - 2,0 pts):** Claridad expositiva, diseño visual limpio, capacidad de síntesis y respeto estricto del tiempo asignado (5 min).
