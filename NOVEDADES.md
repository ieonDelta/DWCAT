# Novedades de DWCAT

DWCAT avisa sola cuando hay una versión nueva. También puedes bajarla desde [Descargas](https://github.com/ieonDelta/DWCAT/releases).

## v1.7.7 · 2027-01-02

### La app descansa mientras la mueves
- **Mover la ventana:** ahora se mueve solo las veces que la pantalla puede mostrar, y menos si el equipo va justo. Antes lo intentaba con cada aviso del ratón y los pasos se acumulaban.
- **En reposo:** mientras la arrastras se detienen la vista previa, las copias ligeras y la exportación. Siguen solas al soltarla, y el sonido no se corta.
- **Congelar la imagen:** la foto que se ve al mover se toma más rápido, con menos tirón al empezar.

## v1.7.6 · 2027-01-02

### DWCAT ahora es un programa instalado
- **Instalador propio:** muestra dónde se va a instalar, cuánto ocupa y cuánto espacio libre hay. Puedes cambiar la carpeta o el disco antes de empezar.
- **Accesos directos:** eliges si los quieres en el Escritorio y en el menú Inicio. Ábrelo desde ahí: va directo a la app, sin pasar por el paquete completo.
- **Desinstalar:** DWCAT aparece en **Configuración → Aplicaciones** de Windows. Al quitarlo, tus videos, proyectos, ajustes y cookies se conservan.
- **Actualizaciones:** se instalan en la carpeta que elegiste, con el avance a la vista.
- **Menos espacio:** ya no se guarda una segunda copia del paquete en tu equipo. Si vienes de una versión anterior, se libera con la próxima actualización.
- Las actualizaciones siguen siendo automáticas y no hacen falta permisos de administrador. Después de actualizar, puedes borrar los `DWCAT.exe` que tengas en Descargas.

### Editor más liviano
- **Línea de tiempo:** al desplazarte se aprovechan las miniaturas y ondas ya dibujadas, en vez de crearlas de nuevo en cada paso.
- **Girar y estirar imágenes:** ya no se vuelve a leer el archivo del disco en cada movimiento.
- **Línea blanca:** si sigue en el mismo fotograma, no se vuelve a pedir la imagen.

## v1.7.5 · 2027-01-01

### Reproducir y mover con menos esfuerzo
- **Mover la ventana mientras reproduces:** el sonido sigue, la imagen espera y deja de gastar procesador. Al soltar, retoma donde va el sonido.
- **Sin consolas de más:** ya no aparecen los "Host de ventana de consola" junto a DWCAT en el Administrador de tareas.
- **Reproductor:** repinta menos la línea de tiempo y el reloj al reproducir.

## v1.7.4 · 2026-12-31

### Menos trabajo para el disco
- **Abrir la app:** `DWCAT.exe` ya no copia todo su contenido al disco cada vez que lo abres.
- **Actualizar:** se escribe mucho menos en el disco, porque los archivos se mueven en vez de copiarse otra vez.
- **Nada queda trabajando de fondo:** si la app se cierra de golpe o por una actualización, sus procesos de video se cierran con ella.
- **Copias ligeras:** ceden el disco a los demás programas.
- **Limpieza:** se borran solas las carpetas temporales que quedaron de cierres inesperados.

## v1.7.3 · 2026-12-31

### Más ligera en equipos modestos
- **Mover la ventana:** mientras la arrastras, la app se congela en una foto y pausa la imagen del video. Al soltarla, todo vuelve. Así no tiene que redibujar cada control en el camino.
- **Dos pantallas con distinta escala:** la app se ajusta al soltar la ventana y no en medio del movimiento.
- **Mover imágenes en el reproductor:** ya no rehace el cuadro en cada paso. La imagen se mueve como una foto y el resultado final aparece al soltarla.
- **Procesador:** la vista previa y las copias ligeras tienen un tope de núcleos, para que tu equipo siga respondiendo. Exportar usa todos.
- **Informe de rendimiento:** en Ajustes puedes copiarlo para contarnos si algo va lento.

## v1.7.2 · 2026-12-31

### Acercar y alejar el reproductor
- **Acercar:** Ctrl y la rueda del ratón, la tecla **+** o el botón de la lupa, para trabajar los detalles.
- **Alejar:** con la tecla **−** ves también lo que está fuera del video. Así puedes poner ahí una imagen y animarla para que entre.
- **Moverte por la imagen:** arrastra con el botón del medio, o mantén Espacio y arrastra. La tecla **0** vuelve a mostrar el video completo.
- Es solo la vista: el video conserva su tamaño y se exporta igual.

## v1.7.1 · 2026-12-31

### Correcciones
- **La ventana se movía pesada**, sobre todo en el Editor, y seguía moviéndose después de soltarla. Ahora sigue al ratón en cualquier pestaña.

## v1.7.0 · 2026-12-31

### Máscaras y subtítulos
- **Máscaras:** marca una zona con un óvalo o un rectángulo para mostrar solo esa parte, quitarla, desenfocarla o pixelarla. Puede seguir algo que se mueve.
- **Subtítulos:** abre archivos `.srt` y `.vtt`, cámbiales el estilo a todos juntos y guarda tus textos como `.srt`.

### Videos 2K y 4K
- **Vista ligera:** el editor prepara una copia pequeña para que no se trabe. Al exportar siempre usa el original. Se puede apagar en Ajustes.

### Al arrastrar
- **Pregunta antes de convertir:** al soltar archivos eliges el formato, o solo los agregas a la lista. Si prefieres lo de antes, enciende **Convertir sin preguntar**.
- **Enlaces:** al arrastrar un enlace del navegador, se agrega en Descargar y ya no salta al convertidor.
- **Accesos directos:** ahora se reconocen, igual que más formatos de audio y las carpetas que moviste a otro disco.

### Línea de tiempo
- **Ordena los clips:** suelta un clip sobre otro para ponerlo antes o después.
- **Dividir** corta solo lo que elegiste. Con Mayús + S corta todas las pistas.
- **Zoom** con Ctrl y la rueda del ratón, hasta ver cada cuadro, y barras para desplazarte.
- **Candado por pista**, para que no se mueva ni se corte.
- **Clic en el nombre de una pista** para elegir todo lo que tiene.
- **Varias pistas de audio:** suelta el sonido debajo de la última para crear otra.
- **Imán** que se puede apagar.

### Imagen y animación
- **Gira con el ratón** desde el círculo ámbar del reproductor.
- **Fotogramas clave:** anima posición, tamaño, giro y opacidad.
- **Duración libre:** desde un solo cuadro. Los fundidos y las transiciones también pueden durar lo que quieras.
- **Reproducir** muestra solo el clip en el que hiciste clic, o todo el video si no elegiste ninguno.

### Animador
- **Botón Animar:** elige una imagen o un texto, ve a otro momento y arrástralo. Se guarda solo.
- **Camino a la vista** sobre el reproductor: arrastra sus puntos, cúrvalo o dibújalo a mano.
- **Paso entre cuadros:** parejo, suave, arrancando lento, frenando o de un salto, y con vueltas completas.
- **Ritmo a medida:** dibuja en una gráfica cuándo va rápido y cuándo lento.
- **Dibujos en fila**, como un cuaderno animado, con la duración de cada uno y papel cebolla para ver el anterior.
- **Lista de imágenes** para elegir una o varias y moverlas juntas, y cuadros por segundo a tu gusto.
- **Punto de giro:** elige desde dónde gira la imagen, como el hombro de un brazo.
- **Piezas unidas:** une la cabeza y los brazos al cuerpo, y se mueven con él.

### Sonido, efectos y marcadores
- **Volumen en el tiempo:** pon puntos sobre el clip de sonido y arrástralos para que suba o baje donde quieras.
- **Copiar efectos:** copia un clip y pega solo sus efectos en otros. Tú eliges cuáles.
- **Marcadores** con la tecla M, también mientras suena, para cortar al ritmo de la música.

### Aspecto
- **Avisos y preguntas** con el logo y el diseño de DWCAT, igual que los menús de clic derecho y la ventana para elegir colores.

### Correcciones
- Mover un clip corto podía recortarlo sin querer.
- La flecha de la línea blanca no se podía agarrar al comienzo del video.

## v1.6.2 · 2026-12-30

### Cambios
- **Licencias:** Ajustes muestra los proyectos de otras personas que usa DWCAT y las condiciones de cada uno.
- Mejoras internas en la forma de empaquetar la aplicación.

## v1.6.1 · 2026-12-30

### Sonido
- **Efectos listos:** Voz clara, Locutor, Teléfono, Más graves, Ardilla y Monstruo.
- **A mano:** tono de voz, graves, medios, agudos y compresor.
- **Eco y lugar:** Eco, Sala y Estadio.
- **Autotune** con tres estilos (Natural, Marcado y Robot). Puede detectar sola la escala. Es para una sola voz, sin música debajo.

### Editor
- **Edita sobre el reproductor:** haz clic en un texto o una imagen para elegirlo, arrástralo, cambia su tamaño desde las esquinas y recorta moviendo los bordes.
- **Mueve las secciones:** abre el candado y ordena el editor a tu gusto.
- **Reproductor en ventana aparte** con el diseño de la app. El espacio que deja libre ahora se aprovecha.
- **Tus propias tipografías:** agrega archivos `.ttf`, `.otf`, `.ttc` o el `.zip` tal como se descarga.
- **Explicaciones** al dejar el ratón sobre cada control. Se pueden desactivar en Ajustes.

### Correcciones
- **Quitar ruido** atrasaba el sonido 25 milésimas de segundo.

## v1.6.0 · 2026-12-30

### Editor de video nuevo
- **Varias pistas** de video, audio y texto. Arrástralas para decidir qué se ve encima.
- **Clips que no se pisan:** corta, mueve, oculta o elimina partes, y agrega escenas de otros videos.
- **Vista previa en vivo**, en pantalla completa o en una ventana aparte para una segunda pantalla.
- **Explorador de carpetas** para arrastrar archivos a la línea de tiempo.
- **Textos** con cualquier fuente instalada y 8 estilos listos.
- **Fundidos, transiciones y animaciones.**
- **Color:** brillo, contraste, saturación, calidez y filtros listos.
- **Quitar el fondo** verde o de cualquier color parejo. Los PNG transparentes se reconocen solos.
- **Sonido:** volumen por pista, bajar la música cuando alguien habla, quitar ruido e igualar volumen.
- **Formatos** 16:9, 9:16, 1:1 y 4:5, y recorte de encuadre.
- **Proyectos:** guárdalos para seguir después. Si la app se cierra de golpe, te ofrece recuperar lo que hacías.

### Cambios respecto al editor anterior
- Velocidad, giro y volumen ahora están en la pestaña **Clip**. Si no eliges ningún clip, se aplican a todo.
- Ya no está la opción de copiar el audio original sin comprimir, porque ahora se mezclan varias pistas.

## v1.5.2 · 2026-12-30

### Novedades
- **Reddit y X:** ahora se descargan fotos, galerías, GIF y videos. La app lee el post y te dice qué contiene.
- **Reddit:** funcionan los enlaces de compartir y los de comentarios. Los posts necesitan tus cookies en Ajustes.
- Puedes pegar texto con numeración o notas: la app saca los enlaces sola.
- Ajustes avisa si el archivo de cookies no tiene una sesión iniciada.

### Correcciones
- Elegir Fotos ya no salta a Video.
- Los enlaces de X que terminan en /video/1 funcionan aunque el post sea un GIF.

## v1.5.1 · 2026-12-29

### Correcciones
- La ruedita del ratón ahora desplaza bien Ajustes, el Editor y las listas, también con el cursor sobre la barra lateral y con ruedas de alta precisión.
- Girar la ruedita sobre el control de Compresión (CRF) ya no cambia su valor por accidente.

## v1.5.0 · 2026-12-29

### Novedades
- **Aspecto nuevo**, con menú lateral.
- **Convertir en lote:** arrastra varios videos o una carpeta y se convierten solos.
- **Editor de video:** vista previa con sonido, línea de tiempo y varios cortes, unidos o por separado.
- **Reddit:** los enlaces `v.redd.it` funcionan directo. Los de posts necesitan cargar tus cookies en Ajustes.
- El formato elegido (por ejemplo, MP3) se mantiene al cambiar de enlace.

### Correcciones
- La app ya no se congela al cancelar o pegar un enlace durante una descarga.
- Los videos sin título se guardan como Download, Download (1), Download (2)…
- Cambiar la velocidad ya no corta mal el video.
- AV1 funciona sin tarjeta gráfica y la detección de NVIDIA es correcta.
- Cada actualización se verifica con SHA-256 antes de instalarse.

## Versiones anteriores

Están en [Descargas](https://github.com/ieonDelta/DWCAT/releases).
