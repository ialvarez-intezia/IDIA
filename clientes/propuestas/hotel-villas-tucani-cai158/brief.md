# Brief · Hotel Villas Tucaní · Servicio de Habilidades (CAI-158)

> Generado por `scripts/generar-habilidades-compacto.py` la primera vez (no se sobrescribe después, salvo el bloque marcado como automático). Completar a mano lo que falte; los datos del deck viven en `datos.json`.

## Datos administrativos

- **Cliente**: Hotel Villas Tucaní
- **Slug**: `hotel-villas-tucani-cai158`
- **División Intezia**: `educacion`
- **Servicio (§4.1a)**: `habilidades`
- **Alianza**: `no`
- **Tipo de documento**: categoría de catálogo Capacitación In-Company (`CAI-158`), presentada al cliente como **propuesta de proyecto**; formato compacto de 8 slides (con hoja de inversión (campos de monto vacíos para ventas))
- **Eje temático**: Instalar un criterio de compra y un flujo de caja diario con IA en el hotel, y un Cerebro Digital que centralice la búsqueda y evaluación de producto del e-commerce en Amazon y Walmart
<!--auto:inicio-->
- **Alcance**: 11 entregables en 4 bloques · 77 h de trabajo · seguimiento a 30, 60 y 90 días
- **Orden de las slides**: 1 Portada · 2 Alcance · 3 Ruta · 4 Cómo trabajamos · 5 Entregables · 6 Retorno · 7 Inversión · 8 Próximos pasos
- **Asesora comercial que ve el cliente (última slide)**: Verónica Rubio, Asesora comercial · vrubio01@intezia.com · +58 422 3355505
<!--auto:fin-->
- **Estado**: `Borrador`
- **Insumos (CLAUDE.md §4.23)**: Ficha de Levantamiento + transcripción de la reunión con el cliente (indicar la fecha de cada una y qué se tomó de cada una). Si se contradicen, manda la transcripción; el resumen o correo de la asesora no define la estructura de la propuesta.
- **fecha_arranque_deseada**: (preguntar; se usa en el kickoff, no en la propuesta: la propuesta no lleva fechas, semanas ni sesiones)
- **resultados_esperados**: (preguntar; sin esta respuesta no se agrega ROI, no se inventa)

## Origen y fuente

- **Origen**: Reunión de descubrimiento del 14-dic-2026 con un socio del grupo (Omar Gómez) y Ficha de Levantamiento del 17-dic-2026 elaborada por la asesora comercial
- **Fuente del insumo**: Transcripción de la reunión del 14-dic-2026 y Ficha de Levantamiento (14-dic-2026, entregada el 17-dic-2026); el socio técnico del e-commerce no estuvo en la reunión
- Las tablas completas (solución, horas C/T/A, fase) están en `programa.md`, generado desde `datos.json` con las sumas calculadas.

## Decisiones y supuestos (confirmar con el usuario)

- Insumos: transcripción de la reunión del 14-dic-2026 con Omar Gómez (socio) y Ficha de Levantamiento (2026-12-14, entregada el 17-dic-2026), más el correo de la asesora (17-dic-2026). Si se contradicen, manda la transcripción (§4.23).
- El correo de la asesora planteaba dos frentes y un Cerebro Digital para el e-commerce, pero dejaba el e-commerce a criterio del equipo. Se armó un solo proyecto con dos frentes (hotel y e-commerce). La ficha menciona Amazon y Walmart; en la reunión solo se habló de Amazon (Walmart y WAMP salen de la ficha).
- Alcance elegido por el equipo de Intezia, no por el cliente: el cliente no pidió soluciones concretas. Los entregables y las horas son una propuesta inicial basada en la ficha; no hay un informe de Detección. Confirmar con Keiber.
- Horas (internas, no van al cliente por §4.23 punto 4): 77 h. Hotel 37 h (compras 19 h: reglas 8, revisión de solicitudes 8, guía 3; finanzas 18 h: flujo de caja 8, reporte 5, compras frente a caja 5). E-commerce 40 h (búsqueda 16 h: criterios 6, Cerebro Digital 10; evaluación 24 h: evaluación 12, seguimiento 8, guía a los socios 4). Por fase: F1 22 h, F2 40 h, F3 15 h. Referencias: CAI-113 Cartonbar (69 h, plataforma de e-commerce) y CAI-147 Farmabien (46 h, piloto de compras).
- `sin_horas_trabajo: true` por defecto (Ivana, 2026-10-27). En CAI-147 Keiber pidió las horas visibles; aquí no se pidió, así que quedan ocultas. Cambiarlo si Keiber las quiere visibles.
- Sin facilidad de pago (regla permanente): se omite la lámina. Valor, descuento y total quedan vacíos para Ventas. Educación y sin alianza son supuestos: confirmar.
- Impacto con enfoque «operacion» (compras ajustadas y tiempo de los socios; no toca a las personas), como supuesto del equipo de Intezia: confirmar con Ivana. Retorno en modo método: el cliente no entregó volúmenes, tiempos ni valores.
- Nombres de personas del cliente no se exponen: se habla de roles (compras, administración, socios). Sí se nombran las herramientas del e-commerce (Keepa, SellerAmp y WAMP), que son del cliente y no se reemplazan (§4.11).
- Las cifras de la portada son de contexto (3 equipos de compra, 3 herramientas), tomadas de la ficha; el cliente no declaró volúmenes ni tiempos.
- El ejemplo del cliente (productos de limpieza para cuatro meses) no se cita en el deck: es contexto interno y toca a una persona del equipo.
- Herramienta de IA: el cliente no tiene ninguna de pago (Omar usa ChatGPT de forma personal) y espera la recomendación. No se nombra ninguna en el deck; la define Keiber tras el arranque, y las licencias van aparte.
- Hotel en Mérida y e-commerce remoto: la modalidad remota en vivo es un supuesto, la reunión no la definió. El arranque es después del 11-ene-2027 (Intezia retoma operaciones); la propuesta no lleva fechas.

## Reglas aplicadas (resumen; detalle en plantillas/habilidades-compacto.md, plantillas/deteccion-compacto.md y CLAUDE.md §4.21 a §4.23)

- **Orden = las preguntas del cliente** (Ventas, 2026-10-07): qué hago y para qué · cómo · cómo trabajamos · qué recibo · qué retorno espero · cuánto cuesta · cómo se paga · qué sigue y a quién escribo. La inversión es la antepenúltima.
- **Sin semanas, sesiones ni fechas** (Keiber, 2026-10-08): el calendario, el número de sesiones y su duración se acuerdan en la reunión de arranque (Brief de Kickoff, CLAUDE.md §12). La duración se dice en horas y la ruta, por fases o etapas.
- **Lenguaje del cliente**: sin «proceso base», «Frente A», «S1-S3», «carril» ni «8 de 15 h»; «valor» o «inversión», nunca «precio» ni «costo»; cada cifra dice de qué es y la entiende quien no estuvo en la reunión. Sin repetir información entre slides.
- Sin Metodología ABR ni Equipo facilitador (§4.10a); «Cómo trabajamos» explica los pasos, por qué en ese orden, cómo funciona en la práctica (límites incluidos) y cómo se cuidan los datos.
- El nombre del proyecto (titular de portada) es una frase-objetivo estilo título de tesis, y la propuesta se presenta como proyecto, no como capacitación.
- Los casos de éxito ya logrados solo se citan con fuente documentada del propio cliente (`metodo.ejemplos[].fuente`); la contratación evitada se plantea como probabilidad, nunca como compromiso. El dolor de la portada solo usa hechos que las soluciones del alcance resuelven (`resuelto_por`).
- Retorno esperado (módulo `retorno` de `datos.json`; va antes de la inversión): sin estudios ni citas de la web. En modo método explica cómo se calculará; en modo cifras muestra solo datos del cliente con su tipo (medido, declarado, estimación). La medición se ata a la línea base del arranque y al seguimiento a 30, 60 y 90 días, sin semanas. Datos: `retorno-captura.xlsx` (`scripts/habilidades-retorno-xlsx.py`).
- Montos de inversión, descuento, total: vacíos, los llena ventas.

## Pendientes

- Valor, descuento y total: campos vacíos para Ventas.
- Confirmar con Keiber las 77 h y el alcance (dos frentes en un solo proyecto, o dos propuestas separadas por la decisión independiente de cada negocio).
- Confirmar con Ivana el enfoque de impacto (operación) y las horas ocultas.
- Completar con el socio técnico del e-commerce (hermano de Omar, nombre sin confirmar) las preguntas por WhatsApp: software, criterios de selección y si Keepa, SellerAmp y WAMP permiten conexión directa o solo reportes. Puede cambiar las horas de E1 y E2.
- Confirmar quién firma: Omar y su hermano en el hotel; en el e-commerce son cuatro socios y no quedó explícito quién decide. Presentar la propuesta con quien decide.
- Presupuesto no definido (decisión bajo aprobación de los socios): preguntar el rango antes de cotizar.
- Confirmar el correo de la asesora comercial: el hilo del 17-dic muestra verubio@intezia.com y la memoria del equipo registra vrubio01@intezia.com (el deck usa este último, como CAI-147).
- Confirmar si Walmart está en el alcance del e-commerce desde el inicio (la reunión solo habló de Amazon).

## Flujo de generación

```bash
python3 scripts/generar-habilidades-compacto.py hotel-villas-tucani-cai158      # datos.json -> index.html, acroforms.json, programa.md
bash scripts/pdf-habilidades-compacto.sh hotel-villas-tucani-cai158             # verifica, genera el PDF y ajusta los campos
```
