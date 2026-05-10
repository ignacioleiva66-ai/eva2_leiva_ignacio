# 🏛️ Rediseño Página de Inicio – Municipalidad de Cholchol

Proyecto de modernización del sitio web institucional de la Municipalidad de Cholchol, desarrollado como parte de la evaluación sumativa de la Unidad 2 de Desarrollo FrontEnd.  
El objetivo principal fue transformar una página estática y desactualizada en una **experiencia digital moderna, responsiva, accesible e interactiva**, aplicando buenas prácticas de HTML5, CSS3, JavaScript (ES6) y Bootstrap 5.

Puedes ver el sitio en vivo aquí: [https://tu-usuario.github.io/municipalidad-cholchol/](https://tu-usuario.github.io/municipalidad-cholchol/) *(actualiza el enlace cuando lo actives)*

---

## 📋 Contexto del proyecto

La Municipalidad de Cholchol requería una **actualización urgente** de su página de inicio para:

- Mejorar la imagen institucional
- Optimizar la experiencia del usuario, especialmente en dispositivos móviles
- Añadir interactividad y validaciones a sus formularios
- Garantizar la accesibilidad web según las pautas WCAG

Tras analizar el sitio original ([municholchol.cl](https://municholchol.cl)), se identificaron múltiples deficiencias: diseño no responsivo, formularios sin validación, escasa retroalimentación visual y carencia de una estructura semántica adecuada.

---

## 🚀 Mejoras implementadas

### ✅ 1. Interactividad dinámica
- **Eventos de usuario:** click, mouseenter/mouseleave, submit, input.
- Mostrar/ocultar información institucional adicional con un botón "Más información".
- Botones "Leer más" en las noticias que despliegan contenido dinámico sin recargar la página.
- Efectos visuales en tarjetas y botones para mejorar la experiencia de navegación.

### ✅ 2. Formulario de contacto inteligente
- Campos: `Nombre`, `Correo electrónico`, `Teléfono`, `País`, `Asunto`, `Mensaje`.
- Validación en **tiempo real** (feedback inmediato) y al enviar.
- Formato de correo obligatorio (usuario@dominio.cl).
- Formato de teléfono chileno validado: `+569` seguido de 8 dígitos.
- Mensajes de error claros y mensaje de éxito al completar correctamente.

### ✅ 3. Manipulación del DOM
- Agregar, eliminar y actualizar elementos HTML en respuesta a acciones del usuario.
- Creación de notas informativas temporales que aparecen y desaparecen automáticamente.
- Contenido contextual que se adapta sin recargar la página.

### ✅ 4. Diseño responsivo y accesible
- **Framework Bootstrap 5**: sistema de grillas, componentes adaptables.
- Menú de navegación colapsable en móviles.
- Etiquetas semánticas (`<nav>`, `<main>`, `<section>`, `<footer>`, `<header>`).
- Atributos ARIA (`aria-label`, `aria-describedby`) y roles (`role="alert"`, `role="status"`).
- Textos alternativos en todas las imágenes.
- Alto contraste y foco visible para navegación por teclado.
- Probado en resoluciones de escritorio, tablet y móvil.

### ✅ 5. Diseño visual profesional
- Paleta de colores institucional basada en el logo de la municipalidad (azul, verde, naranja).
- Jerarquía tipográfica clara (títulos, párrafos, botones).
- Transiciones suaves y animaciones ligeras que no sacrifican rendimiento.
- Espaciados y alineaciones consistentes en toda la interfaz.

### ✅ 6. Código limpio y mantenible
- Separación de responsabilidades: `index.html` (estructura), `css/style.css` (estilos), `js/script.js` (comportamiento).
- Variables y funciones con nombres descriptivos.
- Código comentado y organizado según los criterios de evaluación.
- Uso del evento `DOMContentLoaded` para garantizar la carga completa del DOM antes de ejecutar scripts.

---

## 🛠️ Tecnologías utilizadas

| Tecnología | Uso |
|------------|-----|
| HTML5 | Estructura semántica del sitio |
| CSS3 | Estilos personalizados, variables, animaciones |
| JavaScript (ES6) | Interactividad, validación, manipulación del DOM |
| Bootstrap 5 | Sistema de grillas, componentes responsivos, accesibilidad base |

---

## 📁 Estructura del proyecto
municipalidad-cholchol/
├── index.html
├── css/
│ └── style.css
├── js/
│ └── script.js
├── img/
│ └── (logo y recursos)
└── README.md
---

## ▶️ Cómo ejecutar el proyecto

1. Clona el repositorio:
   ```bash
   git clone https://github.com/tu-usuario/municipalidad-cholchol.git
