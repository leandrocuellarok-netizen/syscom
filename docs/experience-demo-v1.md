# SYScom Experience Lab — prototipo V1

## Qué se incorporó
Una página independiente en `/experience/` que demuestra un recorrido comercial inmersivo para una empresa inmobiliaria ficticia (NOVA Habitat).

## Funcionalidades
- Interfaz responsive y accesible.
- Cuatro escenas seleccionables: living, cocina, dormitorio y jardín.
- Ficha de proyecto con datos ficticios.
- Asistente de demostración con respuestas predefinidas y limitadas a los datos de ejemplo.
- Enlace de consulta por correo.
- Sin dependencias externas, sin cookies propias, sin analítica adicional y sin persistencia de consultas.

## Límites explícitos
La guía virtual no es un modelo de IA conectado. Es una simulación local para validar el recorrido y la interfaz. No se recopilan ni almacenan consultas. Los datos de NOVA Habitat son ficticios.

## Validación manual
1. Abrir `/experience/`.
2. Seleccionar los cuatro ambientes.
3. Probar las preguntas sugeridas.
4. Escribir preguntas sobre superficie, ambientes, características y precio.
5. Comprobar el diseño en móvil y escritorio.
6. Confirmar que no se produce ninguna solicitud externa desde la interacción con el asistente.

## Próxima etapa técnica
- Reemplazar el escenario CSS conceptual por imágenes panorámicas o un activo 3D optimizado.
- Conectar un agente real a una base documental autorizada mediante backend con control de origen, límites de uso y protección de secretos.
- Implementar recepción de leads solo después de definir destino, consentimiento, retención y medidas anti-spam.
- Añadir eventos de analítica sin PII y verificar su recepción antes de usar conversiones como KPI.

## Despliegue
El archivo está aislado de la página de inicio y no modifica el Worker ni las rutas actuales. GitHub Pages puede servirlo como ruta estática una vez que los cambios se integren en `main`.
