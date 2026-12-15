# Programa interno · G-MAX · Servicio de Habilidades (CAI-154)

> Documento interno (no se muestra al cliente). **Generado** por `scripts/generar-habilidades-compacto.py` desde `datos.json`: no editar a mano.
> Fuente del insumo: Solicitud de G-MAX y estimación de horas del consultor; sin ficha de levantamiento.

## 1. Resumen

- **5 entregables en 5 bloques**, **28 h** de trabajo.
- Herramienta **Reconstrucción del inventario en Excel, con IA**: 5 entregables, 28 h.
- Horas por fase: F1 9 h (2 sol.) · F2 11 h (2 sol.) · F3 8 h (1 sol.).

## 2. Líneas de trabajo y ruta

| Línea de trabajo | Herramienta | Áreas | Horas | Soluciones |
|---|---|---|---|---|
| Reconstrucción del inventario | Reconstrucción del inventario en Excel, con IA | Bloque 1 · Órdenes de compra, Bloque 2 · Códigos de producto, Bloque 3 · Inventario teórico, Bloque 4 · Conteo físico, Bloque 5 · Cierre del inventario | 28 | 5 |

Sin semanas ni sesiones en la propuesta: el calendario se acuerda en la reunión de arranque (Brief de Kickoff, CLAUDE.md §12).

| Línea de trabajo | Diagnóstico (órdenes y códigos) | Teórico (inventario teórico y hoja de conteo) | Cierre (después del conteo físico) |
|---|---|---|---|
| Reconstrucción del inventario | 9 h · 2 sol. | 11 h · 2 sol. | 8 h · 1 sol. |

- **Arranque**: Tecnología entrega las existencias y las órdenes de compra.
- **Diagnóstico**: Tecnología carga las órdenes faltantes y registra las recepciones.
- **Conteo físico**: La clínica cuenta el almacén central y el piso 2.
- **Cierre**: Inventario final listo para cargar en Odoo.

## 3. Soluciones y horas (C = construcción, T = pruebas, A = adopción)

### Bloque 1 · Órdenes de compra · 1 entregable · 5 h · Reconstrucción del inventario en Excel, con IA · línea A

Para qué (lo que ve el cliente): Saber qué órdenes de compra faltan en Odoo y cargarlas antes del conteo

| ID | Entregable (nombre en el deck) | Detalle de la fuente | C | T | A | Total | Fase |
|---|---|---|---|---|---|---|---|
| C1-1 | Órdenes de compra: Excel contra Odoo | Se comparan, por número y proveedor, las órdenes que lleva compras en Excel con las registradas en Odoo, y se indica a Tecnología cuáles faltan. | - | - | - | 5 | F1 |

### Bloque 2 · Códigos de producto · 1 entregable · 4 h · Reconstrucción del inventario en Excel, con IA · línea A

Para qué (lo que ve el cliente): Identificar los productos sin código o fuera del maestro de Odoo

| ID | Entregable (nombre en el deck) | Detalle de la fuente | C | T | A | Total | Fase |
|---|---|---|---|---|---|---|---|
| C2-1 | Productos sin código o fuera del maestro | Se cruzan los productos de las órdenes con el maestro de Odoo y se lista los que no tienen código o no aparecen en el maestro. | - | - | - | 4 | F1 |

### Bloque 3 · Inventario teórico · 1 entregable · 8 h · Reconstrucción del inventario en Excel, con IA · línea A

Para qué (lo que ve el cliente): Calcular cuánto debería haber de cada producto, con un solo saldo por producto

| ID | Entregable (nombre en el deck) | Detalle de la fuente | C | T | A | Total | Fase |
|---|---|---|---|---|---|---|---|
| C3-1 | Inventario teórico por producto (incluye: Verificación de qué entradas ya incluye el saldo de Odoo; Un solo saldo por producto para ambos almacenes) | A partir de las existencias que entrega Tecnología, se suma la mercancía recibida que no figura en el saldo y se descuentan las salidas del período. | - | - | - | 8 | F2 |

### Bloque 4 · Conteo físico · 1 entregable · 3 h · Reconstrucción del inventario en Excel, con IA · línea A

Para qué (lo que ve el cliente): Que el equipo cuente por separado el almacén central y el piso 2

| ID | Entregable (nombre en el deck) | Detalle de la fuente | C | T | A | Total | Fase |
|---|---|---|---|---|---|---|---|
| C4-1 | Hoja de conteo: central y piso 2 | Hoja preparada para que la clínica registre por separado el conteo de cada almacén; la suma de ambos se compara con el saldo teórico. | - | - | - | 3 | F2 |

### Bloque 5 · Cierre del inventario · 1 entregable · 8 h · Reconstrucción del inventario en Excel, con IA · línea A

Para qué (lo que ve el cliente): Conciliar lo contado con lo calculado y dejar el inventario listo para Odoo

| ID | Entregable (nombre en el deck) | Detalle de la fuente | C | T | A | Total | Fase |
|---|---|---|---|---|---|---|---|
| C5-1 | Inventario final para cargar en Odoo (incluye: Comparación contra la suma de los dos conteos; Ajustes validados por la clínica; Archivo para cargar como inventario inicial) | Con los resultados del conteo, se actualizan entradas y salidas hasta el corte, se compara el saldo teórico con lo contado y se aplican los ajustes que valide la clínica. | - | - | - | 8 | F3 |

## 4. Fuera de alcance

- El conteo físico en ambos almacenes: lo realiza el equipo de G-MAX, que conoce la mercancía.
- La carga en Odoo (órdenes faltantes, recepciones e inventario inicial): la hace Tecnología, que administra el sistema.
- Restaurar la data perdida: se reconstruye con la información manual disponible, no se recupera el sistema.
- Los ajustes de inventario: los valida y aprueba la clínica, que responde por sus existencias.

## 5. Supuestos a confirmar (antes del método)

- Insumo: la solicitud de G-MAX (pérdida de la data de inventario en Odoo; solo queda información manual) y el resumen de David tras 2 h de levantamiento en la clínica. Sin transcripción ni ficha de levantamiento a la mano: si algo contradice la transcripción, manda la transcripción (§4.23).
- Horas: 28 h en total, según la estimación de David: etapa 1 de 20 h (5 h órdenes de compra contra Odoo, 4 h códigos y maestro, 8 h inventario teórico, 3 h hoja de conteo) y cierre de 8 h tras el conteo físico. Se mapean a las 3 fases: F1 = 9 h, F2 = 11 h, F3 = 8 h.
- Fechas fuera del deck (§6 «Ruta»): David ofreció a G-MAX un avance de la etapa 1 para el viernes 18 de diciembre de 2026 y el inventario final con corte al 31 de diciembre, para cargarlo como inventario inicial del 1 de enero de 2027. Van al kickoff y al correo de envío, no a las láminas.
- Nombres de personas del cliente (Tecnología, compras, la contacta) no se exponen en el deck: se habla de roles.
- Sin garantía 30-60-90, `seguimiento.tipo = ninguno`: es un proyecto de 28 h de reconstrucción y la estimación de David no la incluye. Confirmar con Ivana. Sin facilidad de pago (regla permanente).
- Valor único (Keiber, 14/12/2026): una sola caja de valor para las 28 h, sin dividir por etapa. Educación y sin alianza son supuestos míos: confirmar.
- Retorno en modo método y enfoque de impacto «operación» (la reconstrucción no habla de personas): confirmar con Ivana. El deck no promete tiempos recuperados ni cifras de la clínica.
- Horas de trabajo en la Duración de la inversión por pedido expreso de Keiber (14/12/2026), aunque §4.23 punto 4 las deja fuera de las láminas; confirmar con Ivana.

## 6. Cómo trabajamos (slide 4)

**Por qué en este orden:** Antes de calcular hay que saber qué órdenes y productos están en Odoo; antes de cerrar hay que contar. Cada paso entrega al siguiente información confiable.

- **Comparamos**: Órdenes de compra y códigos de producto contra Odoo.
- **Calculamos**: El inventario teórico, con un saldo por producto.
- **Contamos**: La clínica cuenta cada almacén con la hoja preparada.
- **Cerramos**: Conciliamos y entregamos el inventario final.

- En la práctica, **Sobre su Excel**: Cruces y cálculos en el Excel de existencias que la clínica ya usa, sin cambiar su forma de trabajar.
- En la práctica, **Sin sumar dos veces**: Se verifica qué entradas ya incluye el saldo de Odoo antes de sumar la mercancía recibida.
- En la práctica, **Traslados en papel**: Como los traslados entre almacenes van en papel, se calcula un solo saldo por producto y se compara con la suma de los dos conteos.
- Datos: Se trabaja con los archivos que entrega Tecnología y con los datos de existencias y órdenes; se usan solo para esta reconstrucción.
- Quién construye: Intezia hace los cruces y los cálculos con IA en el Excel de existencias; la clínica hace el conteo físico y Tecnología carga en Odoo.

**Logística:** modalidad: Trabajo de Intezia sobre el Excel de existencias; el conteo se hace en el almacén central y el piso 2. · participantes: Tecnología, compras y los equipos de ambos almacenes de G-MAX. · ritmo: Según la disponibilidad de cada área, sin frenar su operación diaria. · arranque: El plan de entregas y el conteo se acuerdan en la reunión de arranque..

## 7. Retorno esperado (slide 6)

Modo **metodo**. La slide no cita estudios ni referencias de la web ni promete retorno.

Pasos del método: Lo que se reconstruye; Tiempo a mano; Tiempo con IA; Horas recuperadas.

## 8. Impacto (cuadro de «Lo que se llevan», slide 5)

Enfoque decidido con Ivana: **operacion**. El impacto es de tiempo, calidad, servicio o ventas; no toca a las personas.

> {cliente_corto} recupera un inventario confiable, producto por producto, y vuelve a operar sobre Odoo con un punto de partida ordenado y validado por la propia clínica.

## 9. Próximos pasos (slide 8)

Asesora comercial que ve el cliente: María Iribarren, Directora comercial · miribarren@intezia.com · +58 414 0570056.

