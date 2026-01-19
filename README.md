# MybackMusic 🎵

**Asignatura:** Frameworks para Desarrollo Web
**Nombre del Proyecto:** MybackMusic (React)

## Contexto y Justificación (El "Por qué")

* **Problemática:** Las plataformas de música estáticas interrumpen la experiencia del usuario al recargar la página completa para cada búsqueda o cambio de sección, lo que impide una navegación fluida y una gestión ágil de las listas de reproducción.
* **Valor Agregado del Framework:** Usaremos **React** porque su capacidad de actualización inmediata de la interfaz (**reactividad**) permite que el usuario filtre canciones y marque favoritos en tiempo real. Además, el manejo de **estado** asegura que la información de la canción seleccionada se mantenga visible y actualizada en el reproductor sin necesidad de recargar el sitio.

## Requerimientos Funcionales (El "Qué hace")

1. **RF1: Visualizar** una galería dinámica de canciones y álbumes cargados desde un estado inicial.
2. **RF2: Filtrar** el catálogo de música mediante una barra de búsqueda que actualiza los resultados instantáneamente.
3. **RF3: Seleccionar** una pista específica para mostrar sus detalles detallados en la sección de control.
4. **RF4: Editar** la lista de favoritos agregando o quitando canciones mediante una interacción visual directa.
5. **RF5: Filtrar** el contenido por categorías de género musical (Pop, Rock, etc.) para una navegación organizada.

## Requerimentos No Funcionales (El "Cómo funciona")

1. **RNF1: Rendimiento:** Carga inicial de datos en menos de 2 segundos.
2. **RNF2: Responsividad:** Interfaz compatible con dispositivos móviles y escritorio.
3. **RNF3: Usabilidad:** Navegación intuitiva con un máximo de 2 clics por acción.
4. **RNF4: Disponibilidad:** Persistencia del reproductor durante la navegación (SPA).
5. **RNF5: Mantenibilidad:** Arquitectura basada en componentes independientes.
