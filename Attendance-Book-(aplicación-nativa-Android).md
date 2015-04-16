# Introducción

En estos momentos estamos desarrollando nuestra aplicación nativa para Android v21 con compatibilidad para v19. Esta aplicación consumirá datos unicamente de la API Registro de Asistencias a través de las URIs destinadas para ello, recibiendo la información en forma de JSONs.

Como punto de partida se tomó un proyecto basado en la clase RecyclerView que se puede encontrar en el sitio de Android Developers, [aquí](https://developer.android.com/reference/android/support/v7/widget/RecyclerView.html).
Se tomó la estructura del proyecto y se le dividió en paquetes, uno por cada item (Student, Teacher, Course) dentro de los cuales se están desarrollando las actividades, adapters y styles en xml relacionados con cada uno.