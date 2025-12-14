# 🎭 Cosupure - Tienda Virtual de Cosplay y Anime

Sitio web completo y responsive para una tienda virtual de cosplays y artículos de anime, desarrollado con HTML5, CSS3 y JavaScript vanilla.

## 📁 Estructura del Proyecto

```
cosupure/
├── index.html          # Página principal con slider y grid
├── nosotros.html       # Página "Sobre Nosotros" con tabs y acordeón
├── tienda.html         # Catálogo de productos con categorías
├── contacto.html       # Formulario de contacto con horarios y mapa
├── blog.html           # Blog con artículos y sidebar
├── css/
│   └── styles.css      # Estilos principales del sitio
├── js/
│   └── main.js         # JavaScript con toda la funcionalidad
├── includes/           # Archivos de referencia (header/footer)
│   ├── header.html
│   └── footer.html
└── images/             # Carpeta para tus imágenes
```

## 🚀 Características Principales

### 1. **Página Principal (index.html)**
- ✅ Slider automático con 3 slides
- ✅ Navegación con flechas e indicadores
- ✅ Sistema de grilla responsive (12/6/4 columnas)
- ✅ Animaciones suaves al cargar

### 2. **Página Nosotros (nosotros.html)**
- ✅ Sistema de tabs (Historia, Visión, Filosofía)
- ✅ Acordeón de preguntas frecuentes
- ✅ Botón "Leer más info (Collapse)"
- ✅ Contenido completamente editable

### 3. **Página Tienda (tienda.html)**
- ✅ Pestañas de categorías (Ropa, Tecnología)
- ✅ Badge "Novedad" en la pestaña
- ✅ Tarjetas de productos con imágenes
- ✅ Badges de descuento (-10%, -15%, -20%)
- ✅ Botones de acción por producto
- ✅ Grid responsive (3/2/1 columnas)

### 4. **Página Contacto (contacto.html)**
- ✅ Formulario completo con validación
- ✅ Alert informativo (dismissible)
- ✅ Selector dropdown
- ✅ Input de archivo con preview
- ✅ Range slider para calificación
- ✅ Checkbox de privacidad
- ✅ Tabla de horarios con estados (Abierto/Medio día/Cerrado)
- ✅ Sección de mapa placeholder
- ✅ Modal de éxito al enviar formulario

### 5. **Página Blog (blog.html)**
- ✅ Grid de artículos con imágenes destacadas
- ✅ Sidebar con categorías populares
- ✅ Widget "Sobre Nosotros"
- ✅ Artículos recientes
- ✅ Newsletter subscription
- ✅ Layout responsive (2 columnas / 1 columna)

## 🎨 Diseño y Estética

### Colores Principales
```css
--primary-color: #0066ff;      /* Azul principal */
--secondary-color: #00c4ff;    /* Azul secundario */
--dark-bg: #1a1a2e;            /* Fondo oscuro */
--darker-bg: #2d3436;          /* Fondo más oscuro */
--success-color: #28a745;      /* Verde éxito */
--warning-color: #ffc107;      /* Amarillo advertencia */
--danger-color: #dc3545;       /* Rojo peligro */
```

### Tipografía
- Font Family: Segoe UI, Tahoma, Geneva, Verdana, sans-serif
- Títulos: 2rem - 3.5rem (responsive)
- Texto: 1rem - 1.1rem

### Componentes UI
- Botones con efectos hover
- Cards con sombras y elevación
- Tabs horizontales y verticales
- Acordeón animado
- Modal de confirmación
- Alerts dismissibles
- Badges y etiquetas

## 🔧 Funcionalidades JavaScript

### Slider
```javascript
- Auto-play cada 5 segundos
- Navegación con botones prev/next
- Indicadores clickeables
- Pausa al hacer hover
- Navegación por teclado (flechas)
```

### Menú Móvil
```javascript
- Hamburger menu animado
- Slide-in desde la izquierda
- Cierre automático al seleccionar link
```

### Tabs
```javascript
- Cambio de contenido sin recargar página
- Animación fadeIn
- Estado activo persistente
```

### Acordeón
```javascript
- Expansión/colapso suave
- Cierre automático de otros items
- Iconos animados
```

### Formulario
```javascript
- Validación HTML5
- Preview de archivo seleccionado
- Modal de confirmación
- Reset automático después de enviar
```

## 📱 Responsive Design

### Breakpoints
- **Desktop**: > 968px (diseño completo)
- **Tablet**: 768px - 968px (2 columnas)
- **Mobile**: < 768px (1 columna)
- **Small Mobile**: < 480px (ajustes finos)

### Comportamiento Responsive

**Navigation**
- Desktop: Menú horizontal
- Mobile: Hamburger menu

**Grid**
- Desktop: 3 columnas (span 4)
- Tablet: 2 columnas (span 6)
- Mobile: 1 columna (span 12)

**Productos**
- Desktop: 3 productos por fila
- Tablet: 2 productos por fila
- Mobile: 1 producto por fila

**Blog**
- Desktop: Sidebar a la derecha
- Mobile: Sidebar debajo del contenido

## 🎯 Cómo Personalizar

### 1. Cambiar Colores
Edita las variables CSS en `css/styles.css` (líneas 2-12):
```css
:root {
    --primary-color: #TU_COLOR_AQUI;
    --secondary-color: #TU_COLOR_AQUI;
}
```

### 2. Modificar el Logo
Reemplaza el icono de la máscara con tu logo:
```html
<!-- En todas las páginas, dentro del nav -->
<a href="index.html" class="logo-text">
    <img src="images/logo.png" alt="Cosupure">
    COSUPURE
</a>
```

### 3. Agregar Imágenes de Productos
Coloca tus imágenes en `images/productos/` y actualiza los src:
```html
<img src="images/productos/producto1.jpg" alt="Producto 1">
```

### 4. Modificar el Slider
Edita el contenido en `index.html` (líneas 37-63):
```html
<div class="slide-content">
    <h2>Tu Título</h2>
    <p>Tu descripción.</p>
</div>
```

### 5. Añadir Más Productos
Copia y pega este código en `tienda.html`:
```html
<div class="product-card">
    <div class="product-image">
        <img src="tu-imagen.jpg" alt="Producto">
        <div class="discount-badge">Oferta -XX%</div>
    </div>
    <div class="product-info">
        <h3>Nombre del Producto</h3>
        <p>Descripción del producto.</p>
        <div class="product-actions">
            <button class="btn btn-primary">Ver detalles</button>
        </div>
    </div>
</div>
```

### 6. Modificar el Footer
Actualiza los enlaces de redes sociales en cualquier página:
```html
<a href="https://instagram.com/tu-usuario" target="_blank">
    <i class="fab fa-instagram"></i>
</a>
```

### 7. Cambiar Horarios de Atención
Edita la tabla en `contacto.html`:
```html
<tr>
    <td>1</td>
    <td>Tus días</td>
    <td>Tu horario</td>
    <td class="status-open">Estado</td>
</tr>
```

### 8. Agregar Artículos al Blog
Duplica una card de artículo en `blog.html`:
```html
<article class="blog-card">
    <div class="blog-image">TU TEXTO</div>
    <div class="blog-content">
        <h3>Título del Artículo</h3>
        <p>Descripción...</p>
    </div>
</article>
```

## 🔌 Integración con Backend

Este es un frontend estático. Para hacerlo funcional:

### Opción 1: PHP
```php
// contacto.php
<?php
if ($_POST) {
    $nombre = $_POST['nombre'];
    $email = $_POST['email'];
    // Procesar y enviar email
}
?>
```

### Opción 2: Node.js + Express
```javascript
app.post('/contacto', (req, res) => {
    const { nombre, email } = req.body;
    // Procesar datos
});
```

### Opción 3: WordPress
Convierte las páginas en templates de WordPress:
- `index.html` → `index.php`
- `nosotros.html` → `page-nosotros.php`
- etc.

## 📦 Dependencias Externas

### Font Awesome 6.4.0
```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
```

**Iconos utilizados:**
- `fa-mask` - Logo
- `fa-chevron-down` - Dropdown
- `fa-shopping-cart` - Carrito
- `fa-paper-plane` - Enviar
- `fa-instagram`, `fa-youtube`, `fa-tiktok` - Redes sociales
- Y muchos más...

## 🌟 Características Avanzadas

### 1. Animaciones CSS
```css
@keyframes slideIn {
    from { opacity: 0; transform: translateY(30px); }
    to { opacity: 1; transform: translateY(0); }
}
```

### 2. Transiciones Suaves
```css
transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
```

### 3. Efectos Hover
- Cards se elevan 10px
- Botones cambian de color
- Links suben 2px

### 4. Modal System
- Overlay oscuro
- Animación de entrada
- Cierre por click fuera
- Botón de cerrar

## 🎓 Buenas Prácticas Implementadas

✅ HTML5 semántico
✅ CSS modular con variables
✅ JavaScript sin dependencias
✅ Código comentado y organizado
✅ Responsive design mobile-first
✅ Accesibilidad (aria-labels)
✅ Performance optimizado
✅ SEO friendly
✅ Cross-browser compatible

## 🐛 Solución de Problemas

### El slider no funciona
- Verifica que `js/main.js` esté correctamente vinculado
- Abre la consola del navegador (F12) para ver errores

### El menú móvil no se abre
- Asegúrate de que Font Awesome esté cargando
- Verifica que las clases CSS coincidan con el JavaScript

### Los tabs no cambian
- Confirma que los `data-tab` coincidan con los `id` de los tab-panes
- Revisa que main.js esté cargando correctamente

### El formulario no envía
- El formulario es una simulación (no hay backend)
- Implementa un backend PHP/Node.js para funcionalidad real

## 📝 Checklist de Personalización

- [ ] Cambiar nombre "Cosupure" por tu marca
- [ ] Reemplazar colores con tu paleta
- [ ] Agregar tu logo
- [ ] Subir imágenes de productos reales
- [ ] Modificar textos del slider
- [ ] Actualizar información de "Nosotros"
- [ ] Agregar productos reales a la tienda
- [ ] Configurar formulario con backend
- [ ] Actualizar enlaces de redes sociales
- [ ] Cambiar horarios de atención
- [ ] Agregar mapa real (Google Maps)
- [ ] Escribir artículos del blog
- [ ] Optimizar imágenes para web
- [ ] Configurar dominio y hosting
- [ ] Agregar Google Analytics

## 🚀 Próximos Pasos

1. **Subir al servidor**: Usa FTP o GitHub Pages
2. **Dominio personalizado**: Compra y configura tu dominio
3. **SSL/HTTPS**: Instala certificado SSL
4. **Backend**: Implementa funcionalidad real
5. **Base de datos**: MySQL/MongoDB para productos
6. **Carrito de compras**: Agrega funcionalidad e-commerce
7. **Pasarela de pago**: Integra Stripe/PayPal
8. **Panel admin**: Crea dashboard para gestión

## 📞 Soporte

Para dudas o consultas sobre la implementación:
- Revisa este README completo
- Inspecciona el código fuente (bien comentado)
- Usa las herramientas de desarrollo del navegador

## 📄 Licencia

Este proyecto es para uso educativo (Evaluación Integral ISIL © 2025-II).

---

**Desarrollado con ❤️ para el Curso de Diseño y Desarrollo Web**

¡Éxito con tu proyecto Cosupure! 🎭✨
