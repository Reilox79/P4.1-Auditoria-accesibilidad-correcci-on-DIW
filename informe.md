# Auditoría de accesibilidad: Viajes Sol

## 1. Datos y alcance

- **Autor:** Rafael Lora (trabajo individual)
- **Qué he auditado:** la página de reservas de Viajes Sol (`original/index.html`)
- **Estándar:** WCAG 2.2, nivel AA
- **Navegador:** Microsoft Edge 159
- **Lector de pantalla:** NVDA 2026.3
- **Uso de IA:** he usado Claude (Anthropic) como ayuda para revisar el código, medir en el navegador, redactar el informe y corregir la web. [PENDIENTE: qué incidencias he comprobado yo]

### Primeras impresiones

La paleta de colores es muy irregular: los títulos grises casi no se ven y el naranja no combina bien con el blanco. Los botones son muy pequeños, la página está desorganizada, con todo pegado a la izquierda, y no es responsive.

### Fase 1. Revisión visual

| Comprobación | Qué pasa |
| ------------ | -------- |
| Zoom al 200 % | No hay desplazamiento horizontal ni texto solapado en lo visible. El aviso de cookies, de altura fija, ocupa cerca de un cuarto de la ventana. Ver `evidencias/zoom-200.png` |
| Zoom al 400 % | No hay desplazamiento horizontal en mi pantalla y el texto se lee. El fallo de ancho aparece a 320 px (INC-17). Ver `evidencias/zoom-400.png` |
| Ventana a 320 px | El menú se parte en dos líneas, el vídeo se sale y el aviso de cookies ocupa 122 de 640 px de alto |
| Colores | Varios textos se leen mal (ver apartado 7) |
| Información solo por color | El estado de la tabla es un punto verde o rojo |
| Movimiento o sonido | El vídeo arranca solo, en bucle y sin controles. No tiene sonido |

## 2. Resumen ejecutivo

La web de Viajes Sol tiene fallos que impiden a algunas personas reservar. Con el teclado no se puede enviar la reserva ni usar el menú, el buscador o el aviso de cookies, y no se ve dónde está el foco. El formulario no tiene etiquetas, apenas avisa de los errores y dice "Reserva enviada" aunque falten datos. Además, muchos textos tienen poco contraste. Lo más urgente es arreglar el teclado y el formulario. Casi todo se soluciona usando las etiquetas HTML correctas, sin cambiar el diseño.

## 3. Metodología y herramientas

1. Revisión visual con zoom y ventana estrecha.
2. Navegación solo con teclado (apartado 3.1).
3. Lector de pantalla NVDA (apartado 3.2).
4. Lighthouse, WAVE y axe.
5. Inspección del código con DevTools y cálculo de contrastes.

### 3.1. Pruebas con teclado

[PENDIENTE: repetirlas yo y confirmar. La primera pasada se hizo con ayuda de la IA]

| N.º | Tarea | ¿Se consigue? | Observaciones |
| --- | ----- | ------------- | ------------- |
| T1 | Llegar a "Contacto" y activarlo | No | El menú no recibe el foco |
| T2 | Usar el buscador | No | La lupa no recibe el foco |
| T3 | Abrir "Ruta del Quijote" | Con dificultad | Se llega al enlace, pero no se ve el foco |
| T4 | Rellenar el formulario | Con dificultad | Sin etiquetas ni marca de foco |
| T5 | Enviar la reserva | No | "Reservar" no responde a Enter ni a Espacio |
| T6 | Cerrar el aviso de cookies | No | "Aceptar" no recibe el foco |
| T7 | Llegar al enlace del pie | Con dificultad | El aviso de cookies lo tapa |

| Comprobación | Resultado |
| ------------ | --------- |
| ¿Se ve siempre el foco? | No |
| ¿El orden es lógico? | No, empieza en "Reservar" |
| ¿Hay elementos a los que no se llega? | Sí: menú, lupa y "Aceptar" |
| ¿Hay botones que no responden a Enter o Espacio? | Sí: "Reservar" |
| ¿Se puede saltar el menú? | No |
| ¿Algo tapa el foco? | Sí: el aviso de cookies |
| ¿Hay trampa de teclado? | [PENDIENTE: comprobar, incluido Mayús + Tab] |

### 3.2. Pruebas con lector de pantalla

NVDA 2026.3 sin voz, leyendo su registro. Las listas las sacó el propio NVDA con un complemento hecho con ayuda de la IA; Tab y Enter se enviaron con un script. El registro completo está en `evidencias/nvda-original.txt` y `evidencias/nvda-corregido.txt`.

| N.º | Tarea | Original | ¿Se entiende? | Corregida | ¿Se entiende? |
| --- | ----- | -------- | ------------- | --------- | ------------- |
| L1 | Título | "Document" | No | "Reserva tu excursión - Viajes Sol" | Sí |
| L2 | Encabezados | 7, sin un título principal | A medias | 7, con un nivel 1 | Sí |
| L3 | Regiones | Solo el formulario | No | Cookies, cabecera, navegación, principal, formulario y pie | Sí |
| L4 | Enlaces | "Haz clic aquí", "Leer más", "Leer más"; el menú no aparece | No | "Ver la Ruta del Quijote", "Inicio", "Contacto"... | Sí |
| L5 | Imágenes | "imagen1.jpg", "foto", "Gráfico sin descripción" | No | Cada foto se describe | Sí |
| L6 | Tabla | La columna Estado solo dice "●" | No | "Hay plazas" o "Completo", con título | Sí |
| L7 | Campos | Usa el texto de ayuda como nombre | A medias | "Nombre (obligatorio), edición, requerido" | Sí |
| L8 | Enviar vacío | No se oye nada | No | "Entrada inválida, Error: Escribe tu nombre" | Sí |
| L9 | Enviar bien | Con Enter no pasa nada; con clic de ratón no se anuncia | No | "Reserva enviada" | Sí |

**¿Se puede reservar sin mirar?** En la original no, porque "Reservar" no responde al teclado. En la corregida sí.

## 4. Tabla resumen de incidencias

| ID | Problema | Criterio WCAG | Gravedad | Detectado con | Estado final |
| -- | -------- | ------------- | -------- | ------------- | ------------ |
| INC-01 | El menú no funciona con teclado | 2.1.1 | Crítica | Teclado | Corregido |
| INC-02 | "Reservar", el buscador y "Aceptar" no funcionan con teclado | 2.1.1 | Crítica | Teclado | Corregido |
| INC-03 | No se ve el foco | 2.4.7 | Crítica | Teclado | Corregido |
| INC-04 | El orden del foco empieza en "Reservar" | 2.4.3 | Alta | Teclado | Corregido |
| INC-05 | El aviso de cookies tapa el foco | 2.4.11 | Alta | Teclado | Corregido |
| INC-06 | Los campos no tienen etiqueta | 3.3.2 | Crítica | Revisión visual (DevTools) | Corregido |
| INC-07 | Errores sin texto y envío con datos vacíos | 3.3.1 | Crítica | Prueba manual | Corregido |
| INC-08 | El mensaje de éxito no se anuncia | 4.1.3 | Alta | Revisión visual (DevTools) | Corregido |
| INC-09 | Imágenes sin alternativa correcta | 1.1.1 | Alta | Revisión visual (DevTools) | Corregido |
| INC-10 | La tabla solo usa color | 1.4.1 | Alta | Revisión visual | Corregido |
| INC-11 | La tabla no tiene cabeceras ni título | 1.3.1 | Media | Revisión visual (DevTools) | Corregido |
| INC-12 | Poco contraste en los textos | 1.4.3 | Alta | Revisión visual | Corregido |
| INC-13 | No hay regiones, enlace de salto ni h1 | 1.3.1 y 2.4.1 | Media | Revisión visual (DevTools) | Corregido |
| INC-14 | Falta el idioma y el título no dice nada | 3.1.1 y 2.4.2 | Media | Revisión visual (DevTools) | Corregido |
| INC-15 | Enlaces que no se entienden solos | 2.4.4 | Media | Revisión visual | Corregido |
| INC-16 | El vídeo se mueve solo y no tiene alternativa | 2.2.2 y 1.2.1 | Media | Revisión visual | Corregido |
| INC-17 | No se adapta a 320 px y se bloquea el zoom | 1.4.10 y 1.4.4 | Alta | Revisión visual | Corregido |
| INC-18 | Iconos demasiado pequeños | 2.5.8 | Baja | Revisión visual | Corregido |

**Por principios:** Perceptible (09, 10, 11, 12, 17), Operable (01 a 05, 13, 15, 16, 18), Comprensible (06, 07, 14) y Robusto (08).

## 5. Fichas de incidencias

Los nombres de los criterios están traducidos; los números y niveles son los de WCAG 2.2. Las capturas `inc-XX.png` se generaron con un script, que marca en rojo cada fallo sobre la web original.

### INC-01. El menú no funciona con teclado

| Campo | Contenido |
| ----- | --------- |
| Ubicación | Líneas 133-137 de `original/index.html`. Cabecera, `.menu span` |
| Principio y criterio WCAG | Operable, 2.1.1 Teclado (A). También afecta a 4.1.2 Nombre, función, valor (A) |
| Detectado con | Teclado |
| Pasos para reproducirlo | 1. Abrir la web. 2. Pulsar Tab varias veces. |
| Resultado esperado | El foco pasa por Inicio, Excursiones y Contacto |
| Resultado obtenido | El foco se salta todo el menú |
| A quién afecta | Usuarios de teclado y de lector de pantalla |
| Gravedad y justificación | Crítica: no se puede navegar por la web |
| Propuesta de solución | Usar `<nav>` con enlaces: `<a href="contacto.html">Contacto</a>` |
| Evidencia | ![INC-01](evidencias/inc-01.png) |

### INC-02. "Reservar", el buscador y "Aceptar" no funcionan con teclado

| Campo | Contenido |
| ----- | --------- |
| Ubicación | Líneas 139, 212 y 226-228 de `original/index.html`. `div.boton` "Reservar", lupa de la cabecera y `span.boton` de las cookies |
| Principio y criterio WCAG | Operable, 2.1.1 Teclado (A) |
| Detectado con | Teclado |
| Pasos para reproducirlo | 1. Recargar y pulsar Tab: se llega a "Reservar". 2. Pulsar Enter y Espacio. 3. Intentar llegar a la lupa y a "Aceptar". |
| Resultado esperado | Se puede llegar y activar con Enter o Espacio |
| Resultado obtenido | "Reservar" no hace nada. La lupa y "Aceptar" no reciben el foco |
| A quién afecta | Usuarios de teclado y de lector de pantalla |
| Gravedad y justificación | Crítica: es imposible reservar solo con teclado |
| Propuesta de solución | `<button type="submit">Reservar</button>` y `<button type="button"><img src="img/lupa.svg" alt="Buscar"></button>` |
| Evidencia | ![INC-02](evidencias/inc-02.png) |

### INC-03. No se ve el foco

| Campo | Contenido |
| ----- | --------- |
| Ubicación | Líneas 18-20 de `original/index.html`. CSS, `*:focus { outline: none; }` |
| Principio y criterio WCAG | Operable, 2.4.7 Foco visible (AA) |
| Detectado con | Teclado |
| Pasos para reproducirlo | 1. Pulsar Tab varias veces. 2. Buscar qué elemento está seleccionado. |
| Resultado esperado | Se ve un borde en el elemento con foco |
| Resultado obtenido | No se ve ninguna marca, ni siquiera en los campos |
| A quién afecta | Usuarios de teclado con visión |
| Gravedad y justificación | Crítica: no se sabe qué se va a activar |
| Propuesta de solución | `:focus-visible { outline: 3px solid #1d5fa8; outline-offset: 2px; }` |
| Evidencia | ![INC-03](evidencias/inc-03.png) |

### INC-04. El orden del foco empieza en "Reservar"

| Campo | Contenido |
| ----- | --------- |
| Ubicación | Líneas 212 de `original/index.html`. Formulario, `<div class="boton" tabindex="5">` |
| Principio y criterio WCAG | Operable, 2.4.3 Orden del foco (A) |
| Detectado con | Teclado |
| Pasos para reproducirlo | 1. Recargar la página. 2. Pulsar Tab una vez. |
| Resultado esperado | El foco empieza arriba |
| Resultado obtenido | El primer Tab salta a "Reservar", al final del formulario |
| A quién afecta | Usuarios de teclado y de lector de pantalla |
| Gravedad y justificación | Alta: el recorrido no tiene sentido |
| Propuesta de solución | `<button type="submit">Reservar</button>`, sin `tabindex` |
| Evidencia | ![INC-04](evidencias/inc-04.png) |

### INC-05. El aviso de cookies tapa el foco

| Campo | Contenido |
| ----- | --------- |
| Ubicación | Líneas 118-127 y 224-229 de `original/index.html`. `.cookies`, con `position: fixed` |
| Principio y criterio WCAG | Operable, 2.4.11 Foco no oscurecido (mínimo) (AA) |
| Detectado con | Teclado |
| Pasos para reproducirlo | 1. Sin aceptar las cookies, llegar con Tab a "Aviso legal". |
| Resultado esperado | El enlace con foco se ve, al menos en parte |
| Resultado obtenido | El aviso lo tapa por completo |
| A quién afecta | Usuarios de teclado y personas que usan zoom |
| Gravedad y justificación | Alta: se navega a ciegas y el aviso no se puede cerrar con teclado |
| Propuesta de solución | Quitar la altura fija y no dejar el aviso encima del contenido |
| Evidencia | ![INC-05](evidencias/inc-05.png) |

### INC-06. Los campos del formulario no tienen etiqueta

| Campo | Contenido |
| ----- | --------- |
| Ubicación | Líneas 202-210 de `original/index.html`. Formulario "Reserva tu plaza" |
| Principio y criterio WCAG | Comprensible, 3.3.2 Etiquetas o instrucciones (A). También 1.3.5 Identificar el propósito de la entrada (AA) |
| Detectado con | Inspección del código; axe y Lighthouse (solo la lista) |
| Pasos para reproducirlo | 1. Escribir en "Nombre". 2. Mirar si queda algo que diga qué campo es. |
| Resultado esperado | Cada campo tiene una etiqueta siempre visible |
| Resultado obtenido | No hay ningún `<label>`: el texto de ayuda desaparece al escribir. La lista no tiene nombre |
| A quién afecta | Personas ciegas, con problemas de memoria y todas en general |
| Gravedad y justificación | Crítica: se puede rellenar mal la reserva |
| Propuesta de solución | `<label for="email">Email (obligatorio)</label> <input id="email" type="email" autocomplete="email" required>` |
| Evidencia | ![INC-06](evidencias/inc-06.png) |

### INC-07. Los errores no se explican y se envía con datos vacíos

| Campo | Contenido |
| ----- | --------- |
| Ubicación | Líneas 235-242 de `original/index.html`. Función `reservar()` |
| Principio y criterio WCAG | Comprensible, 3.3.1 Identificación de errores (A) |
| Detectado con | Prueba manual |
| Pasos para reproducirlo | 1. Pulsar "Reservar" sin escribir nada. 2. Escribir solo el nombre y pulsar otra vez. |
| Resultado esperado | Un texto dice qué falta en cada campo |
| Resultado obtenido | Primero solo se pone un borde rojo. Después dice "Reserva enviada" sin email ni excursión |
| A quién afecta | Personas ciegas, daltónicas y todas en general |
| Gravedad y justificación | Crítica: se cree que hay una reserva hecha y faltan datos |
| Propuesta de solución | Validar todos los campos y mostrar un mensaje unido con `aria-describedby` |
| Evidencia | ![INC-07](evidencias/inc-07.png) |

### INC-08. El mensaje de éxito no se anuncia

| Campo | Contenido |
| ----- | --------- |
| Ubicación | Líneas 213 de `original/index.html`. `<div id="msg">` |
| Principio y criterio WCAG | Robusto, 4.1.3 Mensajes de estado (AA) |
| Detectado con | Revisión visual (DevTools) y NVDA |
| Pasos para reproducirlo | 1. Activar NVDA. 2. Escribir el nombre y enviar. |
| Resultado esperado | El lector dice "Reserva enviada" |
| Resultado obtenido | Se envía con clic y NVDA no dice nada, porque el contenedor no tiene `role="status"` |
| A quién afecta | Personas ciegas |
| Gravedad y justificación | Alta: no saben si la reserva se ha enviado |
| Propuesta de solución | `<div id="msg" role="status"></div>` |
| Evidencia | ![INC-08](evidencias/inc-08.png) |

### INC-09. Imágenes sin alternativa correcta

| Campo | Contenido |
| ----- | --------- |
| Ubicación | Líneas 139, 144, 156, 162, 168 y 220-221 de `original/index.html`. Banner, tarjetas, lupa e iconos sociales |
| Principio y criterio WCAG | Perceptible, 1.1.1 Contenido no textual (A) |
| Detectado con | Inspección del código; axe y Lighthouse |
| Pasos para reproducirlo | 1. Inspeccionar las etiquetas `<img>` con F12. |
| Resultado esperado | Cada imagen tiene un `alt` que describe su contenido o su función |
| Resultado obtenido | El banner con la oferta no tiene `alt`. Las tarjetas tienen "imagen1.jpg", nada y "foto". Los iconos no tienen nombre |
| A quién afecta | Personas ciegas |
| Gravedad y justificación | Alta: no se enteran de la oferta del 20 % |
| Propuesta de solución | Dar `alt` a las fotos e iconos. El banner se cambia por texto real (criterio 1.4.5 Imágenes de texto, AA), porque su texto blanco no cumplía el contraste |
| Evidencia | ![INC-09](evidencias/inc-09.png) |

### INC-10. La tabla solo usa color para indicar las plazas

| Campo | Contenido |
| ----- | --------- |
| Ubicación | Líneas 186, 191 y 196 de `original/index.html`. Tabla "Disponibilidad", columna "Estado" |
| Principio y criterio WCAG | Perceptible, 1.4.1 Uso del color (A) |
| Detectado con | Revisión visual |
| Pasos para reproducirlo | 1. Mirar la columna "Estado". 2. En F12, Renderizado, activar la emulación de acromatopsia. |
| Resultado esperado | El estado se entiende sin ver los colores |
| Resultado obtenido | Todas las filas tienen el mismo punto |
| A quién afecta | Personas daltónicas, ciegas y con baja visión |
| Gravedad y justificación | Alta: no se sabe qué excursión tiene plazas |
| Propuesta de solución | Escribir "Hay plazas" o "Completo" junto al punto |
| Evidencia | ![INC-10](evidencias/inc-10.png) |

### INC-11. La tabla no tiene cabeceras ni título

| Campo | Contenido |
| ----- | --------- |
| Ubicación | Líneas 177-198 de `original/index.html`. `<table>` de disponibilidad |
| Principio y criterio WCAG | Perceptible, 1.3.1 Información y relaciones (A) |
| Detectado con | Inspección del código; Lighthouse |
| Pasos para reproducirlo | 1. Inspeccionar la tabla. |
| Resultado esperado | Tiene `<caption>` y celdas `<th>` |
| Resultado obtenido | Todas las celdas son `<td>` y no hay `caption` |
| A quién afecta | Personas ciegas |
| Gravedad y justificación | Media: cuesta saber a qué columna pertenece cada dato |
| Propuesta de solución | `<caption>Disponibilidad</caption>` y `<th scope="col">Fecha</th>` |
| Evidencia | ![INC-11](evidencias/inc-11.png) |

### INC-12. Poco contraste en los textos

| Campo | Contenido |
| ----- | --------- |
| Ubicación | Líneas 14, 22, 35, 97, 102 y 113 de `original/index.html`. Texto general, menú, enlaces, botones y pie |
| Principio y criterio WCAG | Perceptible, 1.4.3 Contraste (mínimo) (AA) |
| Detectado con | Revisión visual; axe y Lighthouse |
| Pasos para reproducirlo | 1. Comprobar los colores del apartado 7 en WebAIM Contrast Checker. |
| Resultado esperado | Al menos 4,5:1 en texto normal |
| Resultado obtenido | Entre 1,92:1 y 3,56:1 en varios textos |
| A quién afecta | Personas con baja visión y quien mire el móvil al sol |
| Gravedad y justificación | Alta: hay textos que casi no se leen |
| Propuesta de solución | Cambiar los colores como indica el apartado 7 |
| Evidencia | ![INC-12](evidencias/inc-12.png) |

### INC-13. No hay regiones, enlace de salto ni h1

| Campo | Contenido |
| ----- | --------- |
| Ubicación | Líneas 131-222 de `original/index.html`. Toda la estructura de la página |
| Principio y criterio WCAG | Perceptible, 1.3.1 Información y relaciones (A), y Operable, 2.4.1 Evitar bloques (A) |
| Detectado con | Inspección del código; axe |
| Pasos para reproducirlo | 1. Inspeccionar el HTML. |
| Resultado esperado | `header`, `nav`, `main`, `footer`, un `h1` y títulos en orden |
| Resultado obtenido | Todo son `div`. Los títulos son `h4`, `h3` y `h5`, sin `h1` |
| A quién afecta | Usuarios de lector de pantalla y de teclado |
| Gravedad y justificación | Media: hay que recorrer la página entera para encontrar algo |
| Propuesta de solución | `<a href="#contenido">Saltar al contenido</a>` y `<main id="contenido">` |
| Evidencia | ![INC-13](evidencias/inc-13.png) |

### INC-14. Falta el idioma y el título no dice nada

| Campo | Contenido |
| ----- | --------- |
| Ubicación | Líneas 2 y 9 de `original/index.html`. `<html>` y `<title>` |
| Principio y criterio WCAG | Comprensible, 3.1.1 Idioma de la página (A), y Operable, 2.4.2 Titulado de páginas (A) |
| Detectado con | Inspección del código; axe y Lighthouse (solo el idioma) |
| Pasos para reproducirlo | 1. Mirar la pestaña del navegador. 2. Inspeccionar `<html>`. |
| Resultado esperado | `lang="es"` y un título descriptivo |
| Resultado obtenido | No hay `lang` y la pestaña dice "Document" |
| A quién afecta | Usuarios de lector de pantalla y quien tenga muchas pestañas |
| Gravedad y justificación | Media: la voz puede leer en otro idioma |
| Propuesta de solución | `<html lang="es">` y `<title>Reserva tu excursión - Viajes Sol</title>` |
| Evidencia | ![INC-14](evidencias/inc-14.png) |

### INC-15. Enlaces que no se entienden solos

| Campo | Contenido |
| ----- | --------- |
| Ubicación | Líneas 159, 165 y 171 de `original/index.html`. Enlaces de las tres tarjetas |
| Principio y criterio WCAG | Operable, 2.4.4 Propósito de los enlaces (en contexto) (A) |
| Detectado con | Revisión visual y lista de enlaces de NVDA |
| Pasos para reproducirlo | 1. Leer los enlaces sin mirar el resto de la tarjeta. |
| Resultado esperado | Cada enlace dice a dónde lleva |
| Resultado obtenido | "Haz clic aquí", "Leer más" y "Leer más" |
| A quién afecta | Usuarios de lector de pantalla y con dificultades cognitivas |
| Gravedad y justificación | Media: hay que adivinar a qué excursión llevan |
| Propuesta de solución | `<a href="quijote.html">Ver la Ruta del Quijote</a>` |
| Evidencia | ![INC-15](evidencias/inc-15.png) |

### INC-16. El vídeo se mueve solo y no tiene alternativa

| Campo | Contenido |
| ----- | --------- |
| Ubicación | Líneas 147-149 de `original/index.html`. `<video autoplay muted loop>` |
| Principio y criterio WCAG | Operable, 2.2.2 Pausar, detener, ocultar (A), y Perceptible, 1.2.1 Solo audio y solo vídeo (grabado) (A) |
| Detectado con | Revisión visual |
| Pasos para reproducirlo | 1. Abrir la web. 2. Intentar parar el vídeo. |
| Resultado esperado | Se puede pausar y hay un texto que lo describe |
| Resultado obtenido | Dura 17 segundos, se repite sin fin, no tiene controles ni descripción |
| A quién afecta | Personas con déficit de atención y personas ciegas |
| Gravedad y justificación | Media: distrae, aunque no impide reservar |
| Propuesta de solución | Quitar `autoplay`, añadir `controls` y describirlo: "Una mano sostiene un cartel con la palabra TRAVEL sobre una maleta con un globo terráqueo" |
| Evidencia | ![INC-16](evidencias/inc-16.png) |

### INC-17. La web no se adapta a 320 px y bloquea el zoom

| Campo | Contenido |
| ----- | --------- |
| Ubicación | Líneas 7 y 147 de `original/index.html`. `<meta name="viewport">` y el vídeo con `width="400"` |
| Principio y criterio WCAG | Perceptible, 1.4.10 Reajuste (AA) y 1.4.4 Cambio de tamaño del texto (AA) |
| Detectado con | Revisión visual; axe y Lighthouse (solo el zoom) |
| Pasos para reproducirlo | 1. F12, vista de móvil, ancho 320. 2. Desplazarse hacia los lados. |
| Resultado esperado | Solo hay desplazamiento vertical y se puede ampliar |
| Resultado obtenido | La página mide 420 px. El código tiene `user-scalable=no` |
| A quién afecta | Personas con baja visión y usuarios de móvil |
| Gravedad y justificación | Alta: cuesta mucho leer con zoom o en móvil |
| Propuesta de solución | `video { max-width: 100%; }` y quitar `user-scalable=no` |
| Evidencia | ![INC-17](evidencias/inc-17.png) |

### INC-18. Iconos demasiado pequeños

| Campo | Contenido |
| ----- | --------- |
| Ubicación | Líneas 42-47, 139 y 220-221 de `original/index.html`. Lupa e iconos de Instagram y Facebook |
| Principio y criterio WCAG | Operable, 2.5.8 Tamaño del objetivo (mínimo) (AA) |
| Detectado con | Revisión visual y medición con F12 |
| Pasos para reproducirlo | 1. Inspeccionar cada icono y mirar su tamaño. |
| Resultado esperado | Zona pulsable de 24 × 24 px como mínimo |
| Resultado obtenido | 16 × 16 px |
| A quién afecta | Personas con temblores y usuarios de móvil cuando los objetivos están juntos |
| Gravedad y justificación | Baja: cuesta acertar, pero la norma permite excepciones si hay separación |
| Propuesta de solución | Dar 44 × 44 px al enlace o botón que contiene el icono |
| Evidencia | ![INC-18](evidencias/inc-18.png) |

## 6. Herramientas automáticas y comparación con las pruebas manuales

| Herramienta | Puntuación o n.º de problemas | Problemas más relevantes |
| ----------- | ----------------------------- | ------------------------ |
| Lighthouse 13.8.0 | 37 sobre 100 | Contraste, imágenes sin `alt`, enlaces sin nombre, lista sin etiqueta, sin idioma, zoom bloqueado, `tabindex` mayor que 0 |
| WAVE 3.3.4 | 9 errores, 34 errores de contraste y 14 alertas | Imágenes sin alternativa (5), campos sin etiqueta (3), falta el idioma |
| axe-core 4.14.1 (el motor de axe DevTools) | 12 reglas incumplidas en 52 elementos: 2 críticas, 5 graves y 5 moderadas | Críticas: imágenes sin `alt` (5) y lista sin nombre (1). Grave más repetida: contraste (32) |

Lighthouse y axe se han pasado en Edge 159 (sin ventana, a 1280 × 800) con un script. Los informes están en `evidencias/lighthouse-original.html` y `evidencias/axe-original.json`.

Con la extensión axe DevTools (WCAG 2.1 AA, sin mejores prácticas) salen 43 incidencias en la original: 6 críticas, 36 graves y 1 moderada. Coincide con el script, que además incluye las mejores prácticas. Guardar la captura como `evidencias/axe-extension-original.png`.

**Comparación con las pruebas manuales**

Solo con las pruebas manuales salió lo más grave: "Reservar" no responde al teclado, el menú y "Aceptar" no reciben el foco, el foco no se ve, el aviso de cookies lo tapa, los errores no se explican y se envía la reserva con datos vacíos. Las herramientas encontraron cosas que se pasan por alto fácilmente, como contar 32 textos con poco contraste o que el enlace "Aviso legal" se distingue solo por el color. No he visto ningún falso positivo claro. Que no avisen de los campos sin `<label>` no significa que estén bien: el texto de ayuda les sirve como nombre, pero desaparece al escribir. Arreglar solo lo que marcan las herramientas subiría la nota, pero seguiría sin poderse reservar con teclado.

## 7. Tabla de contraste

Los colores son los de la web original. En la corregida ya no hay texto de ayuda dentro de los campos ni la línea "* campos obligatorios": se han cambiado por etiquetas.

| Elemento | Color del texto o borde | Fondo | Contraste | Mínimo | ¿Cumple? | Color propuesto | Nuevo contraste |
| -------- | ----------------------- | ----- | --------- | ------ | -------- | --------------- | --------------- |
| Texto general | #999999 | #FFFFFF | 2,85:1 | 4,5:1 | No | #4D4D4D | 8,45:1 |
| Enlaces | #7AA7E0 | #FFFFFF | 2,49:1 | 4,5:1 | No | #1D5FA8 | 6,45:1 |
| Menú y botones | #FFFFFF | #F4A261 | 2,06:1 | 4,5:1 | No | Texto #222222 | 7,72:1 |
| Texto de ayuda de los campos | #BBBBBB | #FFFFFF | 1,92:1 | 4,5:1 | No | #666666 | 5,74:1 |
| Borde de los campos | #CCCCCC | #FFFFFF | 1,61:1 | 3:1 (1.4.11) | No | #767676 | 4,54:1 |
| Texto del pie | #888888 | #333333 | 3,56:1 | 4,5:1 | No | #CCCCCC | 7,87:1 |
| Punto verde de la tabla | #00AA00 | #FFFFFF | 3,11:1 | 3:1 (1.4.11) | Sí, muy justo | #007A00 | 5,55:1 |
| "* campos obligatorios" | #FF0000 | #FFFFFF | 4,00:1 | 4,5:1 | No | #C00000 | 6,48:1 |

## 8. Correcciones y reauditoría

Las correcciones están en `corregido/index.html`, marcadas con comentarios `INC-xx`. El banner de la oferta era una imagen con texto blanco sobre naranja: lo he pasado a texto real para que cumpla el contraste.

### INC-01

Antes:

```
<span onclick="location.href = 'contacto.html'">Contacto</span>
```

Después:

```
<nav aria-label="Principal"><ul><li><a href="contacto.html">Contacto</a></li></ul></nav>
```

### INC-02

Antes:

```
<div class="boton" tabindex="5" onclick="reservar()">Reservar</div>
```

Después:

```
<button type="submit" class="boton">Reservar</button>
```

### INC-03

Antes:

```
*:focus { outline: none; }
```

Después:

```
:focus-visible { outline: 3px solid #1d5fa8; outline-offset: 2px; }
```

### INC-04

Antes:

```
<div class="boton" tabindex="5" onclick="reservar()">
```

Después:

```
<button type="submit" class="boton">  (sin tabindex)
```

### INC-05

Antes:

```
.cookies { position: fixed; bottom: 0; height: 90px; }
```

Después:

```
El aviso va al principio del <body>, sin position: fixed ni altura fija
```

### INC-06

Antes:

```
<input type="text" placeholder="Email *" />
```

Después:

```
<label for="email">Email (obligatorio)</label>
<input id="email" type="email" autocomplete="email" required />
```

### INC-07

Antes:

```
if (nombre.value == "") { nombre.style.border = "2px solid red"; }
```

Después:

```
hueco.textContent = texto ? "Error: " + texto : "";
campo.setAttribute("aria-invalid", "true");
campo.setAttribute("aria-describedby", hueco.id);
primeroMal.focus();
```

### INC-08

Antes:

```
<div id="msg"></div>
```

Después:

```
<div id="msg" role="status"></div>
```

### INC-09

Antes:

```
<img src="img/quijote.jpg" />
```

Después:

```
<img src="img/quijote.jpg" alt="Molinos de viento blancos y un castillo en una colina" />
```

### INC-10

Antes:

```
<td class="verde">●</td>
```

Después:

```
<td class="verde"><span aria-hidden="true">●</span> Hay plazas</td>
```

### INC-11

Antes:

```
<tr><td>Excursión</td><td>Fecha</td><td>Estado</td></tr>
```

Después:

```
<caption>Plazas disponibles por excursión y fecha</caption>
<tr><th scope="col">Excursión</th>...
```

### INC-12

Antes:

```
body { color: #999999; }  .boton { color: #ffffff; }
<img src="img/banner-oferta.jpg" />
```

Después:

```
body { color: #4d4d4d; }  .boton { color: #222222; }
<p class="oferta"><strong>OFERTA -20%</strong> en todas las excursiones de diciembre</p>
```

### INC-13

Antes:

```
<div class="top"> ... <h4>Descubre España con nosotros</h4>
```

Después:

```
<a class="saltar" href="#contenido">Saltar al contenido</a>
<header> <nav> <main id="contenido"> <h1>Descubre España con nosotros</h1> <footer>
```

### INC-14

Antes:

```
<html>  <title>Document</title>
```

Después:

```
<html lang="es">  <title>Reserva tu excursión - Viajes Sol</title>
```

### INC-15

Antes:

```
<a href="quijote.html">Leer más</a>
```

Después:

```
<a href="quijote.html">Ver la Ruta del Quijote</a>
```

### INC-16

Antes:

```
<video autoplay muted loop width="400">
```

Después:

```
<video controls muted preload="metadata" aria-describedby="desc-video">
<p id="desc-video">Descripción del vídeo...</p>
```

### INC-17

Antes:

```
content="width=device-width, initial-scale=1, user-scalable=no"
```

Después:

```
content="width=device-width, initial-scale=1"
video { width: 100%; max-width: 400px; }
```

### INC-18

Antes:

```
.icono { width: 16px; height: 16px; }
```

Después:

```
.boton-icono, .social { width: 44px; height: 44px; }
```

### Antes y después

| Prueba | Antes | Después |
| ------ | ----- | ------- |
| Lighthouse (accesibilidad) | 37 | 100 |
| WAVE (errores / contraste / alertas) | 9 / 34 / 14 | 0 / 0 / 1 |
| axe (reglas incumplidas) | 12 | 0 |
| Tareas con teclado completadas (de 7) | 0 completas, 3 con dificultad | [PENDIENTE: repetir a mano] |
| Tareas con lector de pantalla (de 9) | 0 completas, 2 a medias | 9 |
| Incidencias corregidas | - | 18 de 18 |

Sobre la oferta, axe pide revisar a mano el contraste porque hay un degradado: #222222 da 7,72:1 arriba y 5,14:1 abajo, así que cumple. En los puntos de la tabla lo pide porque son un solo carácter decorativo. El aviso de subtítulos del vídeo no aplica, porque no tiene sonido.

Los cambios visibles son que el aviso de cookies está arriba y que el texto de la oferta es oscuro. Las capturas completas están en `evidencias/pagina-original.png` y `evidencias/pagina-corregido.png`.

Comprobado con una prueba automática de teclado: el orden del foco es el natural, el formulario se envía con Enter y Espacio, los errores aparecen y no hay desplazamiento horizontal a 640 ni a 320 px.

1. **¿Queda algo sin corregir?** De las 18 incidencias, no. Las páginas enlazadas (excursiones, contacto y detalles) no vienen en la web de partida, así que no se han auditado.
2. **¿Se ha introducido algún problema nuevo?** Sí: NVDA decía "entrada inválida" en la lista de excursiones antes de enviar. Lo arreglé con `aria-invalid="false"`. Comprobado en el árbol de accesibilidad, no con una segunda pasada de NVDA.
3. **¿Qué ha tenido más impacto?** Que "Reservar" funcione con teclado: antes era imposible reservar. Lo que menos, el idioma o el orden de encabezados, aunque las herramientas sí lo premian.

### Capturas de las herramientas

| Herramienta | Antes | Después |
| --- | --- | --- |
| Lighthouse | ![Lighthouse original](evidencias/lighthouse-original.png) | ![Lighthouse corregido](evidencias/lighthouse-corregido.png) |
| WAVE | ![WAVE original](evidencias/wave-original.png) | ![WAVE corregido](evidencias/wave-corregido.png) |
| axe-core (resumen) | ![axe original](evidencias/axe-original.png) | ![axe corregido](evidencias/axe-corregido.png) |

## 9. Conclusiones y reflexión final

[PENDIENTE: lo escribo al terminar las pruebas, con mi experiencia]
