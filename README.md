# VerdeModa - Tienda de Ropa Ecológica con Bootstrap 5 y SASS

Este proyecto implementa una tienda online de **ropa ecológica sostenible** utilizando **Bootstrap 5** como framework CSS principal y **SASS** para la modularización y personalización de estilos. La temática se centra en **VerdeModa**, una marca comprometida con la sostenibilidad y el medio ambiente.

## 🌱 Temática: VerdeModa - Ropa Ecológica

**VerdeModa** es una tienda online especializada en moda sostenible que ofrece:
- 👕 Ropa fabricada con materiales orgánicos certificados
- ♻️ Procesos de producción eco-friendly
- 🌍 Compromiso con el impacto ambiental positivo
- 🌿 Certificaciones GOTS, OEKO-TEX, Fair Trade

## 📋 Características Implementadas

### ✅ Interfaz con Bootstrap 5
- **Contenedor principal**: Ocupa 80% del ancho, centrado horizontalmente
- **Borde y espaciado**: 1px border gris claro, 20px padding, margin apropiado
- **Navbar responsiva**: Barra de navegación que se adapta a dispositivos móviles
- **Sistema de rejillas**: Distribución eficiente del contenido
- **Footer**: Diseño simple con clases de Bootstrap

### ✅ SASS para Modularización
- **Variables globales** (`_variables.scss`): Colores, tamaños, fuentes
- **Mixins reutilizables** (`_mixins.scss`): Configuraciones comunes
- **Estilos personalizados**: Personalización de componentes Bootstrap

### ✅ Responsividad Completa
- Diseño adaptable a todos los tamaños de pantalla
- Breakpoints personalizados con SASS
- Optimización para móviles, tablets y desktop

## 🏗️ Estructura del Proyecto

```
M3AE5 - ABP5/
├── assets/
│   ├── css/
│   │   ├── scss/
│   │   │   ├── _variables.scss    # Variables globales
│   │   │   ├── _mixins.scss       # Mixins reutilizables
│   │   │   └── main.scss          # Archivo principal SASS
│   │   └── main.css               # CSS compilado
│   ├── img/                       # Imágenes del proyecto
│   ├── index.html                 # Página principal
│   └── script.js                  # JavaScript personalizado
├── package.json                   # Configuración del proyecto
└── README.md                      # Este archivo
```

## 🚀 Instalación y Uso

### Prerrequisitos
- Node.js instalado en tu sistema
- Navegador web moderno

### Instalación
1. Abre PowerShell y navega al directorio del proyecto:
   ```powershell
   cd "C:\Users\Carlos Ibañez\Desktop\M3AE5 - ABP5"
   ```

2. Instala las dependencias:
   ```powershell
   npm install
   ```

3. Para compilar SASS una vez:
   ```powershell
   npm run build
   ```

4. Para compilar SASS en modo watch (observa cambios):
   ```powershell
   npm run dev
   ```

5. Para servir el proyecto con live-server:
   ```powershell
   npm start
   ```

### Uso Manual
Si no quieres usar npm, simplemente abre `assets/index.html` en tu navegador.

## 🎨 Componentes Implementados

### 1. Contenedor Principal
- Ancho: 80% de la ventana
- Centrado horizontalmente
- Border: 1px solid gris claro
- Padding: 20px
- Responsive en móviles

### 2. Navbar
- Bootstrap navbar component
- Responsive con hamburger menu
- Enlaces de navegación
- Animaciones suaves

### 3. Sección Hero
- Diseño llamativo con gradiente
- Botón de call-to-action
- Completamente responsive

### 4. Tarjetas (Cards)
- Sistema de rejillas Bootstrap
- Hover effects personalizados
- Contenido distribuido eficientemente

### 5. Footer
- Diseño simple y limpio
- Información de copyright
- Responsive design

## 🛠️ Tecnologías Utilizadas

- **HTML5**: Estructura semántica
- **Bootstrap 5.3.0**: Framework CSS
- **SASS/SCSS**: Preprocesador CSS
- **JavaScript ES6+**: Interactividad
- **CSS3**: Animaciones y efectos

## 📱 Características Responsivas

### Desktop (1200px+)
- Layout completo a 3 columnas
- Navbar horizontal
- Contenedor a 80% de ancho

### Tablet (768px - 1199px)
- Layout a 2 columnas
- Contenedor a 95% de ancho
- Navbar colapsible

### Mobile (< 768px)
- Layout a 1 columna
- Contenedor a 98% de ancho
- Navbar hamburger menu
- Botones y texto optimizados

## 🎯 Variables SASS Principales

```scss
// Colores - Paleta Verde Ecológica
$custom-green: #2d5a27;
$custom-green-light: #4a7c59;
$custom-green-dark: #1a3317;
$custom-sage: #9caf88;
$custom-mint: #a8d5ba;
$border-color: #d4e6d4;

// Contenedor
$main-container-width: 80%;
$main-container-padding: 20px;

// Espaciado
$spacing-sm: 0.5rem;
$spacing-md: 1rem;
$spacing-lg: 1.5rem;
```

## 🔧 Mixins Disponibles

```scss
@include padding($size);
@include margin($size);
@include transition($property, $duration);
@include border-radius($radius);
@include custom-button($custom-green, $text-color);
@include media-breakpoint-up($breakpoint);
```

## 📋 Lista de Verificación de Requerimientos

- ✅ Bootstrap 5 como framework CSS
- ✅ Contenedor principal (80% ancho, centrado)
- ✅ Border 1px gris claro, padding 20px
- ✅ Navbar responsiva con menú móvil
- ✅ Sistema de rejillas para contenido
- ✅ Footer con clases Bootstrap
- ✅ Variables SASS para colores, tamaños, fuentes
- ✅ Mixins para márgenes, padding, transiciones
- ✅ Personalización de componentes Bootstrap
- ✅ Responsividad completa
- ✅ SASS modularizado (_variables.scss, _mixins.scss)

## 🎨 Personalización

Para personalizar el diseño:

1. Modifica las variables en `assets/css/scss/_variables.scss`
2. Ajusta o crea nuevos mixins en `assets/css/scss/_mixins.scss`
3. Compila los cambios: `npm run build` o `npm run dev`

## 📞 Soporte

Este proyecto fue desarrollado como parte del ejercicio ABP5 del módulo M3AE5, implementando todas las características solicitadas con las mejores prácticas de desarrollo frontend.
