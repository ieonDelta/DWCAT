# Manual de uso de DWCAT

- [Descargar](#descargar)
- [Convertir](#convertir)
- [Editor](#editor)
- [Ajustes](#ajustes)
- [Si algo falla](#si-algo-falla)

Al dejar el ratón quieto sobre un botón, la aplicación explica para qué sirve.

## Descargar

1. Pega uno o varios enlaces en **Enlaces**. Puedes pegar un texto con notas: la aplicación saca los enlaces sola.
2. Elige el **Formato**: Video, Audio MP3, Fotos o GIF. Se mantiene al cambiar de enlace.
3. Elige la **Calidad** y la carpeta en **Guardar en**.
4. Pulsa **Descargar**.

Si una publicación tiene varias fotos, puedes marcar cuáles quieres. Algunos sitios piden una sesión: mira [Cookies](#cookies).

## Convertir

1. Elige el formato en **Convertir a**, por ejemplo MP3.
2. Arrastra los archivos o carpetas a la ventana.

Con **Convertir al soltar** encendido, empieza solo. Los archivos originales no se tocan.

## Editor

### Tu primer video

1. Arrastra un video desde **Archivos** o desde Windows a la línea de tiempo.
2. Lleva la línea blanca al punto donde quieres cortar y pulsa **Dividir**.
3. Haz clic en la parte que sobra y pulsa **Eliminar**.
4. Abre la pestaña **Exportar**, elige las opciones y crea el video.

**Guardar proyecto** guarda la edición para seguir otro día. El video final se crea en **Exportar**.

### Línea de tiempo

- **Mover:** arrastra un clip. Los clips chocan entre sí y no se pisan.
- **Acortar:** tira de sus bordes.
- **Más opciones:** clic derecho sobre el clip.
- **Orden de las pistas:** lo que está más arriba se ve encima. Arrastra una pista por su nombre para cambiarla de lugar.

### Sobre el reproductor

- Haz clic en un texto o una imagen para elegirlo, arrástralo para moverlo y tira de las esquinas para cambiar su tamaño.
- Para recortar, pulsa **Recortar en el reproductor**, mueve los bordes y confirma con **Enter**.
- Puedes verlo en pantalla completa o en una ventana aparte para una segunda pantalla.

### Pestaña Clip

Cambia lo que tengas elegido. Si no eliges nada, los cambios se aplican a todo el video principal y su sonido.

| Sección | Para qué sirve |
|---|---|
| Color | Brillo, contraste, saturación, calidez y filtros listos |
| Fondo | Quita un color de fondo, como el verde de un estudio |
| Sonido | Volumen, quitar ruido, igualar volumen y bajar la música cuando alguien habla |
| Efectos de sonido | Voces listas, tono, graves, medios, agudos, compresor y eco |
| Autotune | Afina una voz cantada |
| Animación | Cómo entra, se mueve y sale |
| Fundidos y transición | Suaviza el comienzo, el final y el paso entre clips |

### Quitar el fondo verde

1. Pon la imagen o el video con fondo verde en una pista **más arriba** que el otro video.
2. Elígelo y activa **Quitar un color de fondo** en la sección Fondo.
3. Si quedan restos, sube la **Tolerancia**. Si se borra parte de la persona, bájala.

Sirve para cualquier color parejo. Las imágenes PNG sin fondo ya se ven transparentes.

### Autotune

1. Elige un clip con **una sola voz, sin música debajo**.
2. Pulsa **Detectar la escala**, o elige la nota base y la escala.
3. Elige el estilo: Natural, Marcado o Robot.

La voz tarda unos segundos en prepararse. Mientras tanto se oye la original.

### Tus tipografías

Con un texto elegido, pulsa **Agregar tipografía** en la pestaña Clip. Acepta `.ttf`, `.otf`, `.ttc` y `.zip`.

### Mover las secciones

Abre el **candado** y arrastra cada sección por su barra. Al cerrarlo no se mueven sin querer. **Restablecer** las devuelve a su lugar.

### Atajos de teclado

| Tecla | Acción |
|---|---|
| Espacio | Reproducir o pausar |
| S | Dividir |
| Supr | Eliminar |
| H | Ocultar o mostrar |
| F | Pantalla completa |
| ← → | Un cuadro atrás o adelante |
| Inicio / Fin | Ir al comienzo o al final |
| Ctrl+Z / Ctrl+Y | Deshacer o rehacer |
| Ctrl+X / Ctrl+C / Ctrl+V | Cortar, copiar o pegar |
| Ctrl+D | Duplicar |
| Ctrl+A | Elegir todo |
| Ctrl+S | Guardar proyecto |

## Ajustes

### Cookies

Algunos sitios solo muestran su contenido con una sesión iniciada. Los posts de Reddit siempre la necesitan.

1. Instala la extensión **Get cookies.txt LOCALLY** en tu navegador.
2. Inicia sesión y entra a la página del sitio.
3. Abre la extensión y pulsa **Export**.
4. En DWCAT, abre **Ajustes**, pulsa **Cargar** junto al sitio y elige el archivo.

> **Importante:** ese archivo da acceso a tu cuenta. No lo compartas con nadie.

Si aparece **Sin sesión**, inicia sesión en el sitio y vuelve a exportar el archivo.

### Proxy

Úsalo solo si un sitio está bloqueado en tu país.

### Explicaciones

Puedes apagar los avisos que aparecen al pasar el ratón.

### Licencias

Muestra los proyectos de otras personas que usa DWCAT y las condiciones de cada uno. También están en [Licencias de terceros](LICENCIAS.md).

## Si algo falla

- **Una descarga da error:** abre **Detalles**, abajo, para ver el motivo.
- **El sitio pide sesión:** carga tus cookies en Ajustes.
- **Un sitio dejó de funcionar:** los sitios cambian seguido. Revisa si hay una versión nueva de DWCAT.
- **La aplicación se cerró mientras editabas:** al volver al Editor, te ofrece recuperar el proyecto.

Si sigue fallando, copia el mensaje de **Detalles** en [Issues](https://github.com/ieonDelta/DWCAT/issues), sin tus cookies.
