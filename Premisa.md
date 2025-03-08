
### Interacción con Mascota Virtual y Manejo de Conectividad

#### Objetivo

Desarrollar una aplicación web interactiva que permita a los usuarios interactuar con una mascota virtual. La solución debe centrarse en ofrecer una experiencia de usuario fluida, gestionar adecuadamente el estado de conectividad (online/offline) y proporcionar retroalimentación visual coherente durante todo el proceso.

#### Funcionalidades Clave

1. **Interfaz e Interacciones**
	- **Propiedades de la mascota:** la mascota debe tener la siguiente informacion minima para interactuar con las api: 
		-health,mood,hunger y physical aptitude, todos siendo valores integer asi como name el cual sera un string con el nombre de la mascota
    - **Visualización de la mascota:** Mostrar una mascota  virtual (puede ser una imagen, animación o sprite) que reaccione a las interacciones del usuario.
    - **Botones de acción:** Incluir controles para las siguientes acciones:
	    - **Crear**
        - **Alimentar**
        - **Acariciar**
        - **Regañar**
        - **Enviar a Descansar**
        - **Jugar**
        - **Entrenar**
    - Cada acción deberá tener una representación visual (por ejemplo, cambios en la imagen o animaciones) que indique la respuesta del animal.
    - En caso de la muerte de la mascota se debe mostrar esto y dar la opción de crear de nuevo
    - El enviar a descansar retornara un tiempo de inactividad aleatorio para la mascota, debe aparecer un contador para esto con la opción de detener, si se detiene no se ganara nada del descanso
2. **Manejo del Estado de Conectividad**
    
    - **Modo Online:**
        - Todas las acciones están habilitadas.
        - La aplicación debe comunicarse con una API externa mediante peticiones GET/POST al endpoint suministrado para actualizar el estado del animal.
    - **Modo Offline:**
        - Deshabilitar las acciones de **Jugar** y **Entrenar**.
        - Las acciones de **Alimentar**, **Acariciar**, **Regañar** y **Enviar a Descansar** deben poder realizarse y registrarse en una cola local para su posterior sincronización.
    - La aplicación debe detectar automáticamente los cambios en la conectividad
3. **Proceso de Reconexión y Sincronización**
    
    - Al pasar de estado offline a online:
        - **Bloqueo de UI:** La interfaz debe bloquearse y mostrar un mensaje (por ejemplo, “Reconectando...”) durante la sincronización.
        - **Sincronización:** Se deben enviar, en orden cronológico, todas las acciones acumuladas mientras se estuvo offline. La sincronización puede simularse (por ejemplo, mediante promesas o setTimeout) para reflejar el procesamiento secuencial.
        - Durante este proceso, la aplicación no debe aceptar nuevos inputs hasta finalizar la sincronización.
4. **Retroalimentación y Comunicación Visual**
    
    - Proporcionar notificaciones o mensajes visuales que indiquen el estado actual de la aplicación (por ejemplo, “Conectado”, “Sin conexión”, “Sincronizando”).
    - Reflejar los cambios en el estado del animal en la interfaz (por ejemplo, cambios en la imagen, animaciones o mensajes que indiquen la reacción a la acción realizada).
---
