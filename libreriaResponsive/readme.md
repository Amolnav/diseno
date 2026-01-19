# Informe de Proyecto Web: Stories & Coffee

## 1. Resumen del Proceso de Desarrollo

El objetivo de este proyecto fue trasladar fielmente un diseño de interfaz de usuario creado en Figma a un sitio web funcional, multipágina y responsivo, utilizando tecnologías web estándar (HTML5, CSS3 y JavaScript).

### Fase 1: Análisis de Identidad y Diseño

El primer paso consistió en diseccionar los archivos de diseño proporcionados para establecer las bases visuales del proyecto:

**Paleta de Colores:** Se extrajeron los códigos hexadecimales exactos de la imagen de referencia. Se identificaron dos gamas principales:

- **Tonos Primarios:** Cyan vibrante (#00c2ff) y Cyan oscuro (#00aacc) para elementos de navegación, botones y cabeceras.
- **Tonos Base:** Colores crema y amarillos suaves (#f9f9d2, #fbfbe1) para los fondos de las secciones, aportando la calidez característica de la marca.

**Jerarquía Visual:** Analizando los PDFs del diseño de escritorio, se determinó que la interfaz se basa en una estructura de "tarjetas" o bloques contenedores con bordes negros marcados y cabeceras de sección azules.

### Fase 2: Arquitectura CSS (El Motor Visual)

Para garantizar la escalabilidad y limpieza del código, se creó una hoja de estilos unificada (`style.css`):

- **Variables CSS:** Se definieron "tokens de diseño" en el `:root` con los colores extraídos.
- **Modularidad:** Se crearon clases reutilizables como `.content-box` (caja con borde negro y fondo amarillo) y `.section-header-bar` (barra de título azul). Esto permitió replicar la estética de "fichas" del diseño original en todas las páginas sin duplicar código.

### Fase 3: Construcción de las Vistas

Se desarrollaron tres páginas interconectadas:

**Inicio (`index.html`):**

- Se implementó la cabecera con el logotipo insertado en un círculo naranja y una navegación tipo "píldora".
- Se recreó la "Hero Section" compleja, donde un bloque de texto azul se superpone dentro de un contenedor amarillo, junto a la ilustración principal.
- Se integró el buscador de tiendas que combina un mapa visual a la izquierda y una lista de direcciones a la derecha.

**Tienda Online (`tienda.html`):**

- Se utilizó CSS Grid para dividir la pantalla en una barra lateral fija para filtros y un área principal flexible para la rejilla de productos.
- Se implementó una lógica de visualización que muestra los libros "Angel the Pig", "Gonzalo el karateca" y "Mario y AdamCum" con sus precios y portadas específicas.

**Detalle de Producto (`producto.html`):**

- Siguiendo una referencia visual específica, se creó una vista minimalista dentro de una gran caja amarilla.
- Se priorizó la jerarquía tipográfica, mostrando el título "Angel the Pig" en gran tamaño y centrando el contenido en dos columnas limpias (texto e imagen), eliminando elementos innecesarios para esta vista.

### Fase 4: Lógica y Funcionalidad (JavaScript)

Para cumplir con requisitos específicos de diseño en la tienda, se desarrolló un script de JavaScript a medida. Este código calcula automáticamente la altura de las tarjetas de producto y limita el contenedor a mostrar solo dos filas, activando un scroll vertical interno para el resto del contenido.

## 2. El Papel de la Inteligencia Artificial en el Proyecto ( Gemini )

La Inteligencia Artificial (IA) actuó como un **Desarrollador Full-Stack y Asistente de Diseño**, acelerando el flujo de trabajo mediante tres capacidades clave:

### A. Visión por Computadora (Interpretación Visual)

La IA no solo procesó texto, sino que "vio" y analizó los archivos gráficos subidos:

- **Extracción de Estilos:** Al analizar la imagen de la paleta de colores, la IA identificó los valores exactos para configurar el sistema de diseño.
- **Comprensión de Layouts:** Al leer los PDFs del diseño, la IA entendió la distribución espacial de los elementos (dónde va el header, la relación entre imagen y texto, la posición de los filtros), traduciendo esa información visual directamente a estructura HTML semántica.

### B. Generación y Refinamiento de Código

La IA escribió la mayoria del código base, asegurando buenas prácticas:

- **Traducción Diseño-a-Código:** Transformó componentes visuales complejos, como las cajas con bordes y sombras del diseño, en reglas CSS precisas (`box-shadow`, `border`, `background-image`).
- **Solución de Lógica:** Generó el algoritmo matemático en JavaScript necesario para el sistema de scroll de la tienda, resolviendo un problema de maquetación avanzado que CSS por sí solo no podía manejar dinámicamente.

### C. Adaptación y Depuración

La IA funcionó como un socio colaborativo en tiempo real:

- **Corrección de Errores:** Identificó y eliminó fragmentos de código erróneos que rompían la visualización.
- **Adaptabilidad:** Cuando se solicitó cambiar el diseño de la página de producto basándose en una nueva imagen de referencia, la IA fue capaz de descartar el código anterior y generar una estructura nueva totalmente distinta para ajustarse al nuevo requisito visual instantáneamente.

## Conclusión

El resultado final es un sitio web que es una réplica fiel del diseño original en Figma. Gracias a la colaboración con la IA, se logró pasar de conceptos visuales estáticos (PDFs e imágenes) a un código limpio, organizado y funcional en un tiempo reducido, manteniendo altos estándares de calidad técnica y fidelidad visual.