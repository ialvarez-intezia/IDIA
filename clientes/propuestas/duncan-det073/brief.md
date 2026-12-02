# Brief · Duncan · Servicio de Detección y Habilidades (DET-073)

> Generado por `scripts/generar-habilidades-compacto.py` la primera vez (no se sobrescribe después, salvo el bloque marcado como automático). Completar a mano lo que falte; los datos del deck viven en `datos.json`.

## Datos administrativos

- **Cliente**: Duncan
- **Slug**: `duncan-det073`
- **División Intezia**: `educacion`
- **Servicio (§4.1a)**: `deteccion`
- **Alianza**: `no`
- **Tipo de documento**: Detección y Habilidades · Detección de 8 h y Cerebro Digital de 12 h en dos etapas (estructura de costos de fabricación), 20 h · calendario referencial · formato compacto v3 (`DET-073`); formato compacto de 9 slides (con hoja de inversión (campos de monto vacíos para ventas))
- **Eje temático**: Mapear la estructura de costos de fabricación, del insumo al producto terminado, y sistematizarla en un Cerebro Digital que el equipo del departamento opera y sigue construyendo
<!--auto:inicio-->
- **Alcance**: 6 entregables en 3 bloques · 20 h de trabajo · seguimiento a 30, 60 y 90 días
- **Orden de las slides**: 1 Portada · 2 Alcance · 3 Ruta · 4 Calendario · 5 Cómo trabajamos · 6 Entregables · 7 Retorno · 8 Inversión · 9 Próximos pasos
- **Asesora comercial que ve el cliente (última slide)**: Verónica Rubio, Asesora comercial · vrubio01@intezia.com · +58 422 3355505
<!--auto:fin-->
- **Estado**: `Borrador`
- **Insumos (CLAUDE.md §4.23)**: Ficha de Levantamiento + transcripción de la reunión con el cliente (indicar la fecha de cada una y qué se tomó de cada una). Si se contradicen, manda la transcripción; el resumen o correo de la asesora no define la estructura de la propuesta.
- **fecha_arranque_deseada**: (preguntar; se usa en el kickoff, no en la propuesta: la propuesta no lleva fechas, semanas ni sesiones)
- **resultados_esperados**: (preguntar; sin esta respuesta no se agrega ROI, no se inventa)

## Origen y fuente

- **Origen**: Pedido de Verónica Rubio a Keiber Quintana, en dos transcripciones del 02/12/2026: sistematizar la estructura de costos de una empresa manufacturera (baterías y soluciones de energía), con una Detección y un Cerebro Digital. Sin Ficha de Levantamiento ni transcripción de una reunión con el cliente
- **Fuente del insumo**: Dos transcripciones (02/12/2026) del pedido de Verónica Rubio a Keiber Quintana. Sin Ficha de Levantamiento ni transcripción de reunión con el cliente
- Las tablas completas (solución, horas C/T/A, fase) están en `programa.md`, generado desde `datos.json` con las sumas calculadas.

## Decisiones y supuestos (confirmar con el usuario)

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

## Reglas aplicadas (resumen; detalle en plantillas/habilidades-compacto.md, plantillas/deteccion-compacto.md y CLAUDE.md §4.21 a §4.23)

- **Orden = las preguntas del cliente** (Ventas, 2026-10-07): qué hago y para qué · cómo · cómo trabajamos · qué recibo · qué retorno espero · cuánto cuesta · cómo se paga · qué sigue y a quién escribo. La inversión es la antepenúltima.
- **Sin semanas, sesiones ni fechas** (Keiber, 2026-10-08): el calendario, el número de sesiones y su duración se acuerdan en la reunión de arranque (Brief de Kickoff, CLAUDE.md §12). La duración se dice en horas y la ruta, por fases o etapas.
- **Lenguaje del cliente**: sin «proceso base», «Frente A», «S1-S3», «carril» ni «8 de 15 h»; «valor» o «inversión», nunca «precio» ni «costo»; cada cifra dice de qué es y la entiende quien no estuvo en la reunión. Sin repetir información entre slides.
- Sin Metodología ABR ni Equipo facilitador (§4.10a); «Cómo trabajamos» explica los pasos, por qué en ese orden, cómo funciona en la práctica (límites incluidos) y cómo se cuidan los datos.
- El nombre del proyecto (titular de portada) es una frase-objetivo estilo título de tesis, y la propuesta se presenta como proyecto, no como capacitación.
- Los casos de éxito ya logrados solo se citan con fuente documentada del propio cliente (`metodo.ejemplos[].fuente`); la contratación evitada se plantea como probabilidad, nunca como compromiso. El dolor de la portada solo usa hechos que las soluciones del alcance resuelven (`resuelto_por`).
- Retorno esperado (módulo `retorno` de `datos.json`): sin estudios ni citas de la web. En modo método explica cómo se estima el retorno de cada oportunidad y qué decide el cliente con el Informe Final, sin compromiso de resultado; en modo cifras muestra solo datos del cliente con su tipo (medido, declarado, estimación).
- Montos de inversión, descuento, total: vacíos, los llena ventas.

## Pendientes

- Valor, descuento y total: campos vacíos para Ventas (un solo total por las 20 h, Detección y Cerebro Digital juntos). Moneda REF.
- Confirmar con Ivana las 20 h y su reparto (Detección 8 h; etapa 1 de 8 h; etapa 2 de 4 h), el enfoque del impacto y si el valor cambia cuando el cerebro cierra en diciembre y no hace falta la etapa 2.
- Confirmar con Verónica el nombre del cliente (Duncan o Dunker), quiénes participan, la modalidad (presencial o virtual) y la disponibilidad de esas personas del 7 al 10 de diciembre.
- Recibir la Ficha de Levantamiento o la transcripción de una reunión con el cliente: sin ellas, el alcance sale solo del pedido de Verónica. Cuántos productos y componentes importados tiene la fabricación y en qué herramientas viven hoy los costos (hoja de cálculo o sistema) condiciona el tamaño real del cerebro y de la etapa 1.
- Confirmar si la etapa 1 (8 h) puede empezar el 11 de diciembre y cerrar este año, y las fechas de cierre de Intezia en diciembre; si no, pasa más a enero.
- Confirmar el reparto de los cuatro días de la Detección (insumos, importaciones, proceso y producto terminado) con quien lleva la estructura de costos.
- Confirmar que Educación y sin alianza son correctos, y el teléfono y el correo de Verónica Rubio.
- Ventas debe tener a mano el valor de las licencias de la herramienta de IA para cuando el cliente pregunte; el deck no lo trae.

## Flujo de generación

```bash
python3 scripts/generar-habilidades-compacto.py duncan-det073      # datos.json -> index.html, acroforms.json, programa.md
bash scripts/pdf-habilidades-compacto.sh duncan-det073             # verifica, genera el PDF y ajusta los campos
```
