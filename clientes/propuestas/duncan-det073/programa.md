# Programa interno · Duncan · Servicio de Detección y Habilidades (DET-073)

> Documento interno (no se muestra al cliente). **Generado** por `scripts/generar-habilidades-compacto.py` desde `datos.json`: no editar a mano.
> Fuente del insumo: Dos transcripciones (02/12/2026) del pedido de Verónica Rubio a Keiber Quintana. Sin Ficha de Levantamiento ni transcripción de reunión con el cliente.

## 1. Resumen

- **6 entregables en 3 bloques (más 1 paso previo)**, **20 h** de trabajo, más seguimiento a 30, 60 y 90 días.
- Herramienta **Cerebro Digital**: 6 entregables, 20 h.
- Horas por fase: F1 8 h (1 sol.) · F2 8 h (3 sol.) · F3 4 h (2 sol.).

## 2. Líneas de trabajo y ruta

| Línea de trabajo | Herramienta | Áreas | Horas | Soluciones |
|---|---|---|---|---|
| La estructura de costos | Cerebro Digital | Estructura de costos, de punta a punta, Insumos y componentes, Proceso de fabricación, Producto terminado y traspaso | 20 | 6 |

Sin semanas ni sesiones en la propuesta: el calendario se acuerda en la reunión de arranque (Brief de Kickoff, CLAUDE.md §12).

| Línea de trabajo | Detección (mapear la estructura de costos) | Cerebro, etapa 1 (insumos, importaciones y proceso) | Cerebro, etapa 2 (producto terminado y traspaso) |
|---|---|---|---|
| La estructura de costos | 8 h · 1 sol. | 8 h · 3 sol. | 4 h · 2 sol. |

- **Detección**: Estructura de costos mapeada, del insumo al producto terminado.
- **Etapa 1**: Insumos, importaciones y proceso, en el Cerebro Digital.
- **Etapa 2**: Costo del producto terminado y traspaso al equipo.
- **30 · 60 · 90 días**: Seguimiento: uso, ajustes y tiempo recuperado.

## 3. Soluciones y horas (C = construcción, T = pruebas, A = adopción)

### Estructura de costos, de punta a punta · 1 entregable · 8 h · Cerebro Digital · línea A · paso previo

Para qué (lo que ve el cliente): Mapear cómo se calcula cada costo y con qué reglas, del insumo al producto terminado

| ID | Entregable (nombre en el deck) | Detalle de la fuente | C | T | A | Total | Fase |
|---|---|---|---|---|---|---|---|
| LEV-1 | Mapa de la estructura de costos (incluye: Insumos y componentes, nacionales y de China; El costo que se suma en cada etapa del proceso; Reglas, datos y archivos que se usan hoy) | Referencia interna (8 h: 4 jornadas de 2 h, del 7 al 10 de diciembre, fechas dadas por Verónica Rubio). Con quien lleva hoy la estructura de costos, las 2 personas del departamento y la dirección del área. Se levanta, con ejemplos reales, cómo se calcula el costo de cada insumo y componente (nacional e importado de China), cómo se suma en cada etapa del proceso y cómo se llega al costo del producto terminado, y qué datos, archivos y reglas se usan y dónde viven. Entrega el mapa escrito de la estructura de costos, que es la base del Cerebro Digital. La Detección no pre-recomienda herramienta (§4.22). | - | - | - | 8 | F1 |

### Insumos y componentes · 2 entregables · 4 h · Cerebro Digital · línea A

Para qué (lo que ve el cliente): El costo de cada insumo, nacional o importado, calculado con una misma regla

| ID | Entregable (nombre en el deck) | Detalle de la fuente | C | T | A | Total | Fase |
|---|---|---|---|---|---|---|---|
| INS-1 | Costo de insumos y componentes nacionales (incluye: Cómo se calcula el costo de cada insumo; Las reglas, escritas en el cerebro; Prueba con casos reales) | Referencia interna (2 h, con las 2 personas del departamento). Se escribe en el Cerebro Digital la regla con la que se calcula el costo de cada insumo y componente nacional, con los datos que Duncan decida compartir. Se prueba con casos reales. Entrega la regla en uso y su explicación. | - | - | - | 2 | F2 |
| INS-2 | Costo de las importaciones de China (incluye: Del pedido al costo final de cada componente; Los gastos de importación, con el mismo método) | Referencia interna (2 h, con las 2 personas del departamento). Se escribe en el Cerebro Digital cómo se pasa del pedido de un componente importado a su costo final en planta, con los gastos de importación que Duncan use hoy, bajo el mismo método que los insumos nacionales. Se prueba con importaciones reales. Entrega la regla en uso. Qué gastos de importación se suman y en qué moneda se llevan: por confirmar en la Detección. | - | - | - | 2 | F2 |

### Proceso de fabricación · 1 entregable · 4 h · Cerebro Digital · línea A

Para qué (lo que ve el cliente): El costo que se suma en cada etapa, hasta llegar al producto terminado

| ID | Entregable (nombre en el deck) | Detalle de la fuente | C | T | A | Total | Fase |
|---|---|---|---|---|---|---|---|
| PRO-1 | Costo acumulado por etapa del proceso (incluye: El costo que se suma en cada etapa; De la materia prima al producto terminado; Prueba con productos reales) | Referencia interna (4 h, con las 2 personas del departamento y la dirección del área en la revisión). Es el entregable más denso de la etapa 1: el Cerebro Digital sigue el proceso de fabricación completo y suma el costo en cada etapa, con los insumos de INS-1 e INS-2. Se construye sobre el mapa de la Detección y se prueba con productos reales. Entrega la regla de acumulación en uso y la explicación de cada etapa. Cuántas etapas y cuántos productos entran: por confirmar en la Detección. | - | - | - | 4 | F2 |

### Producto terminado y traspaso · 2 entregables · 4 h · Cerebro Digital · línea A

Para qué (lo que ve el cliente): Consultar el costo de cada producto y dejar al equipo operando el cerebro

| ID | Entregable (nombre en el deck) | Detalle de la fuente | C | T | A | Total | Fase |
|---|---|---|---|---|---|---|---|
| PTE-1 | Costo del producto terminado (incluye: Consultar el costo de cada producto; El cerebro explica cómo se calculó) | Referencia interna (2 h, con las 2 personas del departamento). Con lo construido en la etapa 1, el Cerebro Digital responde cuánto cuesta un producto terminado y explica cómo se calculó. Completa lo que no haya cerrado en la etapa 1 (productos o componentes que falten). Entrega la consulta en uso. | - | - | - | 2 | F3 |
| PTE-2 | Guía de uso y traspaso al equipo (incluye: Guía para consultar y actualizar el cerebro; Práctica con las personas del departamento; Criterios para agregar productos nuevos) | Referencia interna (2 h, con las 2 personas del departamento y la dirección del área). Guía escrita para consultar y actualizar el Cerebro Digital, práctica con quienes lo operarán y criterios para agregar productos y componentes nuevos sin empezar de cero. Es lo que permite que el equipo continúe solo. Entrega la guía y el cerebro en manos del equipo. | - | - | - | 2 | F3 |

## 4. Fuera de alcance

- Reemplazar los sistemas con los que hoy se llevan los costos: el cerebro trabaja con lo que ya existe.
- Decidir costos o aprobar compras: el cerebro calcula y explica, y decide el departamento.
- Agentes de IA y flujos automáticos: el cerebro responde cuando se le consulta.
- Las licencias de la herramienta de IA, que van aparte y se definen en la Detección.

## 5. Supuestos a confirmar (antes del método)

- **Pedido (Keiber Quintana, 02/12/2026):** propuesta DET-073 para Duncan a partir de dos transcripciones de lo que pidió Verónica Rubio (una de ellas, de Granola, escribe «Dunker»; se tomó «Duncan», que es como lo nombró Keiber). Empresa manufacturera de baterías y soluciones de energía. Pide sistematizar la estructura de costos de fabricación, del insumo al producto terminado, con componentes importados de China y muchos más, para que el equipo del departamento (2 personas y la dirección del área, que sabe algo del tema) pueda operarla y seguir construyéndola.
- **Insumos (§4.23):** no hay Ficha de Levantamiento ni transcripción de una reunión con el cliente; la fuente son esas dos transcripciones. Todo lo que dice el deck sale de ellas. No se nombran productos, procesos, sistemas ni personas del cliente, y no se inventan cifras (cuántos productos, componentes importados o etapas tiene la fabricación).
- **Estructura:** una sola propuesta en dos partes, Detección y Habilidades, en el formato de Habilidades con `servicio_rotulo` («Servicio de Detección y Habilidades») y `por_fases` (como CAI-032 y DET-063). `meta.json` queda en `deteccion` (código DET y combo parcial, §4.1a). La Detección es la fase 1 (`proceso_base`); el Cerebro Digital va en dos etapas, la 1 desde el 11 de diciembre y la 2 en enero.
- **Lo que no dice el deck (pedido de Keiber, 02/12/2026):** no se explica por qué se fijan esas fechas ni se habla de cambios en el equipo. El deck habla de levantar y escribir el criterio con el que hoy se calcula la estructura y de dejar al equipo operándola. El contexto concreto no se registra aquí.
- **División y alianza:** Educación y sin alianza, por la «estructura habitual» que pidió Keiber; no se lo confirmó nadie. Asesora comercial: Verónica Rubio (quien hizo el pedido); correo y teléfono tomados de la CAI-099.
- **Horas (estimación mía, por confirmar con Ivana): 20 h.** Detección 8 h (4 jornadas de 2 h, del 7 al 10 de diciembre, las fechas que dio Verónica). Cerebro Digital 12 h: etapa 1, 8 h (insumos nacionales 2, importaciones de China 2, proceso de fabricación 4); etapa 2, 4 h (costo del producto terminado 2, guía y traspaso 2). El reparto por día de la Detección (insumos, importaciones, proceso y producto terminado) también es mío, para confirmar con Verónica.
- **Calendario:** es la hoja pedida por Verónica (Detección del 7 al 10 de diciembre y Cerebro Digital con su parte de este año y su parte de enero). Es una excepción puntual al §4.23 (como Prodimic DET-059): fechas solo en esa slide, referenciales y sujetas a la reunión de arranque. El 7 de diciembre es lunes y el 10, jueves. No se asumió una pausa de fin de año: confirmar las fechas de cierre de Intezia en diciembre.
- **Etapa 2:** es el margen para completar en enero lo que no cierre este año. Si todo cierra en 2026, la etapa 2 se adelanta («o si este año se fue completo, bueno, sí», dijo Verónica). Las 12 h son el total del Cerebro Digital; por confirmar con Ivana si el valor cambia en ese caso.
- **Herramienta:** el deck habla de «Cerebro Digital» y «la herramienta de IA» sin nombrarla, como en la variante de GSC Moda (Claude no está oficialmente soportado en Venezuela) y porque una Detección no pre-recomienda herramienta (§4.22). Verónica mencionó tres opciones (agente de IA, Cerebro Digital o flujo automatizado) y pidió el Cerebro Digital; el deck deja los agentes y los flujos automáticos fuera del alcance. Las licencias van aparte y se definen en la Detección.
- **Impacto:** enfoque `operacion` (tiempo, calidad y coherencia del cálculo), sin cifras ni lenguaje de nómina; lo elegí yo, hay que confirmarlo con Ivana (§4.21).
- **Retorno:** modo `metodo` (línea base, horas recuperadas y coherencia del cálculo). No se inventan tiempos ni valores: el cliente no dio datos.
- **Palabra «costo»:** es el tema del cliente, así que se agregó a `frases_ok` para que el generador no avise de ella. Lo que paga el cliente se dice «valor» o «inversión» en todo el deck. Sin facilidad de pago (`omitir: pago`, regla de Ivana), seguimiento 30-60-90 estándar y hoja de inversión con valores vacíos para Ventas, en REF.
- **Datos sensibles:** costos, compras, proveedores e importaciones. El deck dice que solo se carga en el cerebro lo que Duncan decida compartir.

## 6. Cómo trabajamos (slide 5)

**Por qué en este orden:** Primero se mapea, porque el cerebro solo puede guardar lo que ya está claro; después se construye por partes, de los insumos al producto terminado.

- **Levantamos**: La estructura de costos, de punta a punta.
- **Construimos**: El cerebro, por partes, con el equipo.
- **Adoptamos**: El equipo calcula y consulta con el cerebro.
- **Medimos**: El avance, a 30, 60 y 90 días.

- En la práctica, **Un mapa antes del cerebro**: La Detección deja escrito cómo se calcula cada costo, para construir sobre algo verificado.
- En la práctica, **Construido por el equipo**: Las personas del departamento construyen con Intezia, con la dirección del área en cada revisión.
- En la práctica, **Lo que hace y lo que no**: Calcula y explica cuando se le consulta; no cambia ni aprueba costos por su cuenta.
- Datos: Los costos, las compras y los proveedores son información confidencial: solo se carga en el cerebro lo que Duncan decide compartir, y no se suben claves ni datos bancarios.
- Quién construye: Intezia guía y las personas del departamento construyen el cerebro sobre los costos reales de Duncan, para que quede instalado en el equipo.

**Logística:** modalidad: Presencial o virtual, a acordar en la reunión de arranque. · participantes: Quien lleva los costos, las 2 personas que los operarán en el departamento y la dirección del área. · ritmo: Según la agenda del departamento, sin frenar su operación diaria. · arranque: Primero la Detección; el Cerebro Digital sigue de inmediato, en dos etapas..

## 7. Retorno esperado (slide 7)

Modo **metodo**. La slide no cita estudios ni referencias de la web ni promete retorno.

Pasos del método: Punto de partida; Tiempo con el cerebro; Horas recuperadas; Coherencia del cálculo.

## 8. Impacto (cuadro de «Lo que se llevan», slide 6)

Enfoque decidido con Ivana: **operacion**. El impacto es de tiempo, calidad, servicio o ventas; no toca a las personas.

> La estructura de costos pasa de vivir en la experiencia de pocas personas a quedar escrita y viva en el Cerebro Digital, para que todo el departamento calcule con el mismo criterio.

## 9. Próximos pasos (slide 9)

Asesora comercial que ve el cliente: Verónica Rubio, Asesora comercial · vrubio01@intezia.com · +58 422 3355505.

