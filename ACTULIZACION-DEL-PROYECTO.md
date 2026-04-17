Con la incorporación de nuevas funcionalidades al sistema, se realizaron actualizaciones en distintos componentes del proyecto con el objetivo de mantener coherencia entre el diseño y la implementación, además de mejorar la calidad del servicio entregado al usuario.

Estos cambios surgen de la necesidad de optimizar el proceso de solicitud de crédito, haciéndolo más automatizado, informativo y eficiente, reduciendo la incertidumbre del usuario y mejorando la toma de decisiones.

### Criterios de Éxito
Se actualizaron los criterios de éxito incorporando nuevas capacidades del sistema, tales como:
- Generación de **recomendaciones personalizadas** de monto y número de cuotas, con el fin de guiar al usuario hacia opciones más adecuadas a su perfil financiero.
- Entrega de una **mayor certeza en la probabilidad de aprobación del crédito**, permitiendo al usuario evaluar previamente sus posibilidades y evitar solicitudes innecesarias.

Estas mejoras buscan aumentar la transparencia del sistema y mejorar la experiencia del usuario durante la simulación.

### Diagrama de Contexto
Se realizan cambios en el diagrama de contexto, agregando un nuevo actor correspondiente al **sistema OCR**, el cual se encarga de la extracción automática de datos desde documentos.

Esta incorporación se justifica en la necesidad de reducir el ingreso manual de información, disminuir errores y agilizar el proceso de solicitud de crédito, mejorando la eficiencia tanto para el usuario como para el sistema.

### Modelo de Dominio
Se actualiza el modelo de dominio agregando nuevos campos a los nodos ya existentes, con el fin de soportar las nuevas funcionalidades como la probabilidad de aprobación y las recomendaciones personalizadas.

Esto permite representar de forma más precisa la lógica del negocio actual, asegurando que el modelo refleje correctamente los nuevos procesos implementados.

### Diagramas de Secuencia
Se modifica el diagrama de secuencia del módulo de simulación, incorporando un nuevo proceso que permite identificar si existe una probabilidad de que el crédito sea aprobado en base a los datos ingresados por el usuario.

Este cambio se justifica en la necesidad de mostrar de manera explícita el nuevo flujo del sistema, donde no solo se simula un crédito, sino que también se entrega información predictiva relevante para el usuario.