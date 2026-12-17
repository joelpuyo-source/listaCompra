# Lista de la compra

Aplicación Android para preparar la compra, controlar el gasto y compartir listas. Este proyecto se ha desarrollado como trabajo escolar.

## Demostración

<video src="assets/app-lista-compra.mp4" controls width="360"></video>

[Ver o descargar el vídeo](assets/app-lista-compra.mp4)

## Funcionalidades

- **Inicio de sesión y registro:** acceso con correo y contraseña o con una cuenta de Google.
- **Listas de la compra:** crear varias listas, buscar productos por nombre o categoría y añadirlos a cada lista.
- **Control del gasto:** cambiar cantidades, marcar productos y consultar el total estimado mientras se prepara la compra.
- **Historial:** archivar compras anteriores y consultar sus productos, fecha e importe.
- **Estadísticas y gráficas:** comparar el gasto semanal o mensual, ver las categorías con mayor y menor gasto, la media semanal y el día de mayor gasto.
- **Comunidad:** publicar listas, consultar las de otras personas, indicar que gustan, comentar y guardar una copia en las listas propias.
- **Perfil:** editar el nombre público, el nombre de usuario y la foto de perfil.
- **Anuncios recompensados:** integración de anuncios al acceder al historial.

## Tecnologías utilizadas

- **Kotlin** como lenguaje de programación.
- **Jetpack Compose y Material 3** para construir la interfaz Android.
- **Firebase Authentication** para el acceso con correo y Google.
- **Cloud Firestore** para el catálogo de productos, los perfiles y las listas de la comunidad.
- **Google Mobile Ads SDK** para los anuncios recompensados.
- **Coil** para cargar imágenes en la pantalla de perfil.
- **Coroutines y `kotlinx-coroutines-play-services`** para trabajar con operaciones asíncronas de Firebase.
- **SharedPreferences y JSON** para guardar listas e historial en el dispositivo.
- **Gradle Kotlin DSL** para configurar la compilación.

## Notas

Los precios de los productos son aproximados y pueden cambiar. Las listas activas se guardan en el dispositivo y se archivan en el historial al caducar.
