# Novedades de BioEscaner 3D (Android)

## 1.0.0 — primera versión de prueba (diciembre de 2026)

**Escanear con el móvil (sin internet)**
- Escaneo guiado con la cámara y la profundidad de ARCore: detecta la mesa, tocas el objeto y aparece una caja que lo envuelve.
- Anillo de cobertura en la mesa, contador de fotogramas, distancia y ángulo, varias pasadas y opción de dar la vuelta al objeto (experimental).
- Aviso si quedan menos de 3 GB libres.
- Reconstrucción del modelo 3D en el propio móvil, con barra de progreso y pantalla siempre encendida. Si falla, se puede reintentar sin volver a escanear.

**Importar modelos de otras apps**
- Abre STL, OBJ, PLY y GLB, también con «Compartir → BioEscaner 3D» desde RealityScan, KIRI Engine u otras apps.
- Eliges las unidades y qué eje va hacia arriba.

**Revisar y exportar**
- Vista 3D que se gira y se amplía, con el plano de corte en rojo.
- Corte de la base, tapa plana, quitar fragmentos sueltos, girar 90° y escalar a una altura.
- Reducir triángulos con un error máximo garantizado (0,2 / 0,5 / 1 mm): STL mucho más ligero con la misma forma.
- Medidas en mm, malla estanca, aristas abiertas y avisos de escala.
- Exporta `BioEscaner_AAAAMMDD_HHMM.stl` en milímetros a Descargas/BioEscaner3D y lo puedes compartir.

**Y además**
- Tutorial al abrir la app por primera vez (se puede saltar y volver a ver en Ajustes).
- Escaneos anteriores, con tamaño y borrado.
- Tema oscuro o claro y nivel de detalle de la reconstrucción en Ajustes.
- Registro de diagnóstico y botón «Enviar registro» para informar de fallos.

**Requisitos:** Android 7.0 o superior, compatible con ARCore y con «Servicios de Google Play para RA». Para escanear, el móvil tiene que admitir la profundidad de ARCore (la mayoría de gama media-alta de los últimos años). Para importar no hace falta.

**Limitaciones conocidas**
- El escaneo propio da un detalle aproximado de 3 a 5 mm. Para piezas con detalle fino, importa un modelo hecho con una app de fotogrametría.
- Dar la vuelta al objeto es experimental.
- Todavía no rellena huecos generales de la malla (solo la base con la tapa plana).
