📚 AI-Driven Book Catalog Automation
Este proyecto es un flujo de automatización avanzado desarrollado en n8n para Luciana Ramirez Systems. El sistema extrae datos de productos, los procesa mediante lógica personalizada en JavaScript y utiliza un Agente de IA para el envío de catálogos visuales y dinámicos a través de Gmail.

🚀 Funcionalidades
Web Scraping Integrado: Extracción de datos de libros (nombre, precio, imagen, URL) mediante Firecrawl.

Procesamiento de Datos (Node Code): Limpieza y transformación de datos JSON crudos en una estructura HTML responsiva.

Lógica de Stock Dinámica: Visualización de estados "Disponible" o "No disponible" con badges de colores (verde/rojo) basados en la propiedad stock.

Agente IA Colaborativo: Uso de un Agente de IA para gestionar la herramienta de Gmail y asegurar que el contenido se envíe con el formato correcto.

🛠️ Stack Tecnológico
n8n: Orquestador principal del flujo.

JavaScript: Lógica de transformación de datos en el nodo Code.

OpenAI (GPT-4o): Modelo de lenguaje para el AI Agent.

Gmail API: Para el envío automatizado de correos electrónicos.

📋 Estructura del Nodo Code (JavaScript)
El núcleo del procesamiento reside en la conversión de un bloque de texto JSON en un diseño de tabla HTML:

Parsing: Conversión de lista_general (String) a objeto JSON real.

Data Extraction: Acceso a la ruta de datos [0].data.

Template Rendering: Bucle forEach para generar filas dinámicas con imágenes y etiquetas de stock.

📧 Resultado Final
El catálogo llega al cliente como un correo HTML profesional que incluye:

Imagen del producto con bordes redondeados.

Nombre y precio destacado.

Etiqueta de disponibilidad dinámica.

Botón de llamada a la acción ("Ver Detalle") vinculado a la URL original.
