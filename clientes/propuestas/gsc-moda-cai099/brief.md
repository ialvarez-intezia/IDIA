# Brief · GSC Moda · Servicio de Habilidades (CAI-099)

> Generado por `scripts/generar-habilidades-compacto.py` la primera vez (no se sobrescribe después, salvo el bloque marcado como automático). Completar a mano lo que falte; los datos del deck viven en `datos.json`.

## Datos administrativos

- **Cliente**: GSC Moda
- **Slug**: `gsc-moda-cai099`
- **División Intezia**: `educacion`
- **Servicio (§4.1a)**: `habilidades`
- **Alianza**: `no`
- **Tipo de documento**: categoría de catálogo Capacitación In-Company (`CAI-099`), presentada al cliente como **propuesta de proyecto**; formato compacto de 8 slides (con hoja de inversión (campos de monto vacíos para ventas))
- **Eje temático**: Construcción guiada de un Cerebro Digital (asistente personal) en Claude para la dueña de GSC Moda, en dos etapas: lo urgente (atención a clientes y envíos) y lo importante (inventario y compras, contabilidad y facturación, redes y contenido, ventas y nuevas vías de venta), con seguimiento a 30, 60 y 90 días
<!--auto:inicio-->
- **Alcance**: 8 entregables en 5 bloques · 12 h de trabajo · seguimiento a 30, 60 y 90 días
- **Orden de las slides**: 1 Portada · 2 Alcance · 3 Ruta · 4 Cómo trabajamos · 5 Entregables · 6 Retorno · 7 Inversión · 8 Próximos pasos
- **Asesora comercial que ve el cliente (última slide)**: Verónica Rubio, Asesora comercial · vrubio01@intezia.com · +58 422 3355505
<!--auto:fin-->
- **Estado**: `Borrador`
- **Insumos (CLAUDE.md §4.23)**: Ficha de Levantamiento + transcripción de la reunión con el cliente (indicar la fecha de cada una y qué se tomó de cada una). Si se contradicen, manda la transcripción; el resumen o correo de la asesora no define la estructura de la propuesta.
- **fecha_arranque_deseada**: (preguntar; se usa en el kickoff, no en la propuesta: la propuesta no lleva fechas, semanas ni sesiones)
- **resultados_esperados**: (preguntar; sin esta respuesta no se agrega ROI, no se inventa)

## Origen y fuente

- **Origen**: Ficha de Levantamiento de GSC Moda (Verónica Rubio, 11/11/2026; Carmen Carrero, dueña y CEO, quien decide) y transcripción de la reunión del 11/11/2026 (parcial: llega hasta el minuto 49), más instrucciones de Ivana del 16/11/2026: Cerebro Digital aparte de la CAI-098, de 8 h, herramienta Claude, impacto con enfoque operación, nombrando los 4 procesos de la ficha. **Versión inicial de 8 h.** Ajuste del 02/12/2026: la matriz de cuatro cuadrantes de la dueña (23 tareas) y el pedido de Verónica Rubio de incluirlas todas, con lo urgente en la etapa 1 (se evaluaría realizar este mismo año) y lo importante en la etapa 2 (a completar en enero), cuidando que la cotización no varíe significativamente
- **Fuente del insumo**: Ficha de Levantamiento (11/11/2026) y transcripción de la reunión de Verónica Rubio con GSC Moda (11/11/2026); matriz de cuatro cuadrantes de la dueña (archivo «cuatro cuadrantes GSC Moda.xlsx») y pedido de Verónica Rubio del 02/12/2026
- Las tablas completas (solución, horas C/T/A, fase) están en `programa.md`, generado desde `datos.json` con las sumas calculadas.

## Ajuste del 02/12/2026: la matriz de la dueña y las 12 h

Verónica Rubio pidió incluir todos los puntos de la matriz de cuatro cuadrantes (Eisenhower) que envió la dueña. La fila de lo urgente es lo prioritario que se evaluaría realizar incluso este mismo año (**etapa 1**); lo importante pero no urgente queda para una segunda etapa a completar en enero (**etapa 2**). Pidió ajustar las horas para que la cotización final no varíe significativamente frente a la inicial, porque la dueña quiere aprobar la propuesta de una vez.

**Horas: 12 h (antes 8 h, +4 h, +50 %)**, estimación mía, por confirmar con Ivana. Es la opción holgada, pedida por Keiber el 02/12/2026 para probarla: EN-1 y VN-1, los dos entregables más densos (5 puntos de la matriz cada uno), pasan de 1 h a 2 h. La primera versión de este ajuste, publicada en GitHub (commit `20cf6ec`), tiene **10 h** (+25 %). Los 23 puntos se agrupan por afinidad en 8 entregables que comparten el mismo método (criterios escritos, prueba con casos reales y uso).

| Etapa | Entregable | Horas | Antes (8 h) |
|---|---|---|---|
| 1 | RE-1 Claude explicado y criterios de respuesta | 1 | CD-1 · 2 h (base y criterios de atención) |
| 1 | RE-2 Respuestas a MercadoLibre, Kommo y correo | 2 | nuevo |
| 1 | EN-1 Envíos preparados y checklist del día | 2 | nuevo (en la versión de 10 h: 1 h) |
| 2 | IN-1 Inventario recibido y publicado | 1 | CD-2 · 2 h (inventario) |
| 2 | IN-2 Compras a proveedores con histórico | 1 | CD-3 · 2 h (compras) |
| 2 | CO-1 Cuentas, retenciones y facturación | 2 | CD-4 · 2 h (paperwork contable y control financiero) |
| 2 | RC-1 Redes: plan, creativos y respuestas | 1 | nuevo (antes «otras tareas a explorar») |
| 2 | VN-1 Ventas, márgenes y nuevas vías | 2 | nuevo (en la versión de 10 h: 1 h) |
| | **Total** | **12** (etapa 1: 5 · etapa 2: 7) | 8 |

Dónde quedó cada uno de los 23 puntos (5 en «Hacer», 4 en «Delegar», 14 en «Programar»; «Eliminar» llegó vacío):

| Cuadrante | Punto de la matriz | Entregable |
|---|---|---|
| Hacer | Mercasist: responder preguntas de MercadoLibre | RE-2 |
| Hacer | Preparar MEnvíos (MEnvío, Mercasist, MLibre, validar pagos en bancos) | EN-1 |
| Hacer | Responder Kommo (pedidos, nuevos contactos, reclamos o solicitudes, presupuestos) | RE-2 |
| Hacer | Calificar ventas MLibre | RE-2 |
| Hacer | Responder el correo de la tienda (MLibre, calificaciones, preguntas, otros) | RE-2 |
| Delegar | Revisar reputación ML | EN-1 |
| Delegar | Seguimiento checklist (MEnvíos, Kommo, preguntas, correos pendientes, redes IG) | EN-1 |
| Delegar | Gestión multimoneda | EN-1 |
| Delegar | Análisis de envíos con Zoom y Yummy | EN-1 |
| Programar | Compras de inventario (China, USA, Colombia) | IN-2 |
| Programar | Revisar productos pausados y sin stock en MLibre | IN-1 |
| Programar | Recepción de inventario (validar cantidades, publicar nuevos productos, creativos para redes, activar re-stock) | IN-1 (creativos en RC-1) |
| Programar | Medición mensual de reputación de MLibre (sobre 85 %) | VN-1 |
| Programar | Adelantar conciliación bancaria vs facturación | CO-1 |
| Programar | Preparar contabilidad (libro de ventas, documentación, información bancaria, estados de cuenta, nómina y pagos) | CO-1 |
| Programar | Responder redes sociales | RC-1 |
| Programar | Aplicar retenciones a clientes | CO-1 |
| Programar | Facturación | CO-1 |
| Programar | Redes sociales (plan macro y micro, programación, creativos, presupuesto, responder redes, validar la atención) | RC-1 |
| Programar | Kommo: seguimiento a ventas potenciales | VN-1 |
| Programar | Incorporar MiPag a GSC Moda de MLibre | VN-1 |
| Programar | Incorporar nuevas vías de venta (Humaniz, Yummy Marketplace, Cashea) | VN-1 |
| Programar | Acciones NO presentes (ventas, inventario, márgenes, análisis de productos) | VN-1 |

Riesgos de la estimación: con 12 h, EN-1 y VN-1 (5 puntos en 2 h cada uno) ya tienen tiempo para probarse con casos reales. En cambio, la cotización sube +50 % frente a las 8 h iniciales, más de lo que pidió Verónica («que no varíe significativamente»). Inventario y compras siguen en 2 h entre las dos (antes 4 h). Alternativas: 10 h (EN-1 y VN-1 a 1 h, más densos; versión del commit `20cf6ec`) o, si el valor tiene que quedar en 8 h exactas, sacar un entregable de la etapa 2 (lo natural es VN-1 o RC-1) o pasar EN-1 a la etapa 2.

## Decisiones y supuestos (confirmar con el usuario)

- Versión inicial. Pedido de Ivana (16/11/2026): Cerebro Digital para la dueña de GSC Moda, aparte de la CAI-098, con Verónica Rubio como asesora. Respuestas de Ivana: Educación y sin alianza; impacto con enfoque operación; herramienta Claude; hoja sin partes; 8 h; nombrar en el cerebro los 4 procesos de la ficha; mencionar lo que se propuso (procura con histórico, inventario, contenido de Instagram y Google, finanzas en Excel) y el arranque en enero, y solo eso.
- Los 4 procesos de la ficha siguen nombrados: 1 atención y respuesta a clientes (RE-1 y RE-2), 2 control de inventario (IN-1), 3 procura y compras a proveedores (IN-2) y 4 paperwork contable y control financiero (CO-1). El proceso 1 se solapa con la CAI-098 (AT-1 a AT-4), que lo trabaja con el equipo: aquí solo se escribe el criterio con el que la dueña responde y supervisa, y se arma su Skill de respuestas.
- Instagram y las redes ya están en el alcance (RC-1) porque están en la matriz. Creativos para Google, despachos nacionales y las conexiones con Como y Mercasist siguen en «Otras tareas que se pueden explorar al empezar», sin horas ni compromiso (esa lista no se muestra en el modo por fases, pero queda en `datos.json`). En la matriz el nombre es «Mercasist»; en la ficha y la transcripción figuraba «Mercasys».
- «Delegar» (urgente pero no importante) se puso en la etapa 1 junto a «Hacer» por ser urgente: por confirmar con Verónica.
- Hoja de inversión única, sin partes: el pedido es una sola cotización que la dueña apruebe de una vez. Si Ventas quiere un valor por etapa, `inversion.partes` lo permite (5 h y 7 h).
- Sin agente de IA (se le aclaró a la cliente en la reunión y lo recibió bien) y sin las palabras «agente» ni «bot» más que en el límite de alcance. Responder en MercadoLibre, Kommo, el correo y las redes es redactar el borrador cuando la dueña lo pide: no hay conexión automática. Preparar nómina y pagos es ordenar y revisar: el cerebro no paga. Sin referencias a precios internos del Cerebro Digital («a partir de 2.300»): son para la asesora, no para el deck.
- Titular de la portada: pasa de «…en inventario, compras y finanzas» a «…en la operación diaria», porque el alcance ya incluye atención, envíos, redes y ventas. El PDF anterior quedó en `_pdf-anteriores/`.
- El dato «23 tareas» de la portada sale de la matriz de la dueña (5 + 4 + 14 entradas principales; las sub-viñetas no se cuentan). El 85 % de reputación de MercadoLibre es la meta que ella misma anotó en la matriz; en el retorno no se cita la cifra (modo método).
- Contexto interno que no va en el deck: Carmen es contadora pública y consultora; rechaza los bots genéricos; sabe qué debería hacer y no lo hace por carga operativa («el único argumento que le mueve la aguja es ejecución acompañada»); su ancho de banda es el riesgo principal, porque cada entregable depende de su presencia. Se le mostró el Cerebro Digital en vivo (cotización y video) y reaccionó con «suena todo soñado». Su proveedor externo de IT (El Linker) podría ser el gancho de expansión: no se menciona.
- Arranque: la etapa 1 «con opción de empezar este año» (Verónica dijo «evaluaríamos») y la etapa 2 «en enero». Es una marca de etapa, no un calendario: sin semanas, sesiones ni fechas (§4.23; el generador avisa de «enero» con un ⚠, que se acepta). El 10 de enero, el posible adelanto en diciembre y la disponibilidad después de las 6 p.m. o en sábados quedan en el brief.
- Claude no está soportado oficialmente en Venezuela: el deck no promete acceso ni VPN. Licencias: valor de lista de Claude Team verificado el 28/10/2026 (CAI-070), no reverificado el 16/11/2026. Mínimo 2 puestos: para un cerebro personal, el segundo puesto puede ser de alguien de confianza; confirmar con Ivana.
- Sin facilidad de pago (omitida), como en las últimas propuestas; hoja de inversión única con campos vacíos para ventas, sin partes. Seguimiento 30-60-90 estándar.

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

- Confirmar con Ivana las 12 h y su reparto (etapa 1: 5 h; etapa 2: 7 h), y cómo se solapa el proceso 1 (atención) con la CAI-098.
- Confirmar con Verónica que «Delegar» va en la etapa 1 con «Hacer», y si la etapa 1 puede empezar este año (el deck dice «con opción de empezar este año», no lo promete).
- Confirmar que «Mercasist» (matriz) es el mismo sistema que «Mercasys» (ficha), y que el 85 % es la meta de reputación en MercadoLibre.
- Reverificar el valor de lista de Claude Team (USD 25 o USD 20 anual, mínimo 2 puestos; verificado el 28/10/2026) y quién ocupa el segundo puesto.
- Confirmar la modalidad (presencial o virtual); Carmen no definió horario ni duración, y su disponibilidad real empieza en enero.
- Transcripción incompleta: llega al minuto 49. Revisar la parte final por si trae algo que cambie el alcance.
- Decidir si se agrega la hoja de facilidad de pago; valor, descuento y total: campos vacíos para ventas (un solo total por las 12 h).
- Verónica quedó en enviar por WhatsApp ejemplos de videos hechos con IA; la propuesta llega por correo antes de agendar la reunión de presentación.

## Flujo de generación

```bash
python3 scripts/generar-habilidades-compacto.py gsc-moda-cai099      # datos.json -> index.html, acroforms.json, programa.md
bash scripts/pdf-habilidades-compacto.sh gsc-moda-cai099             # verifica, genera el PDF y ajusta los campos
```
