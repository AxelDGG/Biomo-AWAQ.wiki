Propósito general: Desarrollar y mejorar la app móvil Android BIOMO, enfocada en el monitoreo de variables ambientales para la recuperación de flora y fauna, dirigida a comunidades con bajo conocimiento tecnológico pero alto interés en mejorar su entorno. 

## Funcionalidades clave: 

* **Autenticación**: El backend será el único encargado de registrar, autenticar y gestionar usuarios (altas, bajas, modificaciones, recuperación de contraseña). La app móvil solo enviará credenciales y recibirá tokens o respuestas de sesión. 

* **Captura de datos**: Permitir la recolección de datos ambientales mediante formularios adaptados a usuarios no técnicos. 

* **Almacenamiento local**: Continuar con el almacenamiento local de los datos recolectados. 

* **Envío de datos**: Implementar la comunicación con el backend para enviar los datos almacenados localmente. 

* **Gestión de imágenes y ubicación**: Habilitar la captura de imágenes y la geolocalización en los formularios. 

* **Mejoras de usabilidad**: Asegurar que la interfaz sea intuitiva, con ayuda visual y textual clara para usuarios con baja alfabetización digital. 

* **Módulos pendientes**: Completar los elementos faltantes en la app original, priorizando la integridad funcional y la experiencia de usuario. 

## Requerimientos no funcionales: 

* **Rendimiento**: La app debe funcionar correctamente en dispositivos de gama media-baja. 

* **Seguridad**: Proteger los datos del usuario, especialmente imágenes y ubicaciones. 

* **Offline-first**: Mantener funcionalidad básica sin conexión, con sincronización posterior. 

## Consideraciones Transversales 

* **Integración**: Todos los componentes (apps, backend, robot) deben comunicarse bajo un protocolo común y documentado. 

* **Privacidad y ética**: Especial cuidado con el manejo de imágenes y datos de ubicación, cumpliendo normativas locales e internacionales. 

* **Documentación**: Cada equipo debe generar documentación técnica y de usuario, facilitando el mantenimiento y la escalabilidad. 

**Pruebas**: Implementar estrategias de testing que incluyan casos de uso realistas, especialmente en la interacción entre apps, backend y robot.