## Actualización de Modelos y Criterios de Éxito

Con la incorporación de nuevas funcionalidades al sistema, se realizaron actualizaciones en distintos componentes del proyecto para mantener coherencia entre el diseño y la implementación.

### Criterios de Éxito
Se actualizaron los criterios de éxito incorporando nuevas capacidades del sistema, tales como:
- Generación de **recomendaciones personalizadas** de monto y número de cuotas.
- Entrega de una **mayor certeza en la probabilidad de aprobación del crédito**, permitiendo al usuario tomar decisiones informadas antes de realizar la solicitud.

### Diagrama de Contexto
Se realizan cambios en el diagrama de contexto, agregando un nuevo actor correspondiente al **sistema OCR**, el cual se encarga de la extracción automática de datos desde documentos, interactuando directamente con el sistema principal.

### Modelo de Dominio
Se actualiza el modelo de dominio agregando nuevos campos a los nodos ya existentes, con el fin de soportar las nuevas funcionalidades como la probabilidad de aprobación y las recomendaciones personalizadas.

### Diagramas de Secuencia
Se modifica el diagrama de secuencia del módulo de simulación, incorporando un nuevo proceso que permite identificar si existe una probabilidad de que el crédito sea aprobado en base a los datos ingresados por el usuario.