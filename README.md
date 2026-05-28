# Texto con Partículas

Una experiencia visual interactiva que transforma texto en partículas animadas utilizando HTML5 Canvas. Las partículas forman palabras y frases que puedes interactuar con el cursor.

## 🎯 Características

- **Esfera de partículas interactiva**: 10,000 partículas que forman una esfera 3D en rotación constante
- **Texto dinámico**: Escribe cualquier texto y las partículas se reorganizan para formar las letras
- **Interacción con cursor**: Mueve el cursor sobre el texto para repeler las partículas
- **Renderizado de alta resolución**: Muestreo ultra-fino para máxima claridad en el texto
- **Sin dependencias**: Solo HTML, CSS y JavaScript puro en un solo archivo
- **Responsive**: Se adapta automáticamente al tamaño de la pantalla

## 🎮 Cómo usar

1. Abre el archivo `index.html` en tu navegador
2. Verás una esfera de partículas girando
3. Escribe cualquier texto en el campo de entrada
4. Las partículas se transformarán para formar tu texto
5. Mueve el cursor sobre el texto para interactuar con las partículas
6. Haz doble clic en cualquier lugar para reiniciar a la esfera

## 🚀 Demo

Puedes ver una demostración en vivo aquí:
https://tu-sitio-web.com/demo

## 📦 Instalación

Este proyecto no requiere instalación compleja ya que es un solo archivo HTML.

### Opción 1: Uso local
1. Descarga el archivo `index.html`
2. Abre el archivo directamente en tu navegador (doble clic)
3. ¡Listo para usar!

### Opción 2: Servidor local (recomendado)
Si prefieres usar un servidor local:

```bash
# Usando Python 3
python -m http.server 8000

# Usando Node.js (con http-server)
npx http-server
```

Luego abre `http://localhost:8000` en tu navegador.

### Opción 3: Despliegue web
Sube el archivo `index.html` a cualquier servicio de hosting estático como:
- GitHub Pages
- Netlify
- Vercel
- Cualquier hosting tradicional

## 🔧 Tecnologías

- HTML5 Canvas
- JavaScript puro (ES6+)
- CSS3
- Sin frameworks ni librerías externas

## 📝 Notas técnicas

- Utiliza 10,000 partículas con Float32Arrays para máximo rendimiento
- Implementa física de partículas con atracción y repulsión
- Distribución de esfera Fibonacci para distribución uniforme 3D
- Muestreo de píxeles de texto renderizado para formación de letras
- Optimizado para evitar garbage collection

## 📄 Licencia

Este proyecto es de código abierto. Siéntete libre de usarlo, modificarlo y distribuirlo.
