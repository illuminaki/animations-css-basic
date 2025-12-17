# Transiciones CSS - Guía Completa

## Índice
1. [¿Qué son las Transiciones?](#qué-son-las-transiciones)
2. [Propiedades de Transición](#propiedades-de-transición)
3. [Sintaxis y Uso](#sintaxis-y-uso)
4. [Ejemplos Prácticos](#ejemplos-prácticos)
5. [Mejores Prácticas](#mejores-prácticas)

---

## ¿Qué son las Transiciones?

Las **transiciones CSS** permiten cambiar los valores de las propiedades CSS de forma gradual durante un período de tiempo específico, en lugar de que el cambio ocurra instantáneamente.

### Características Clave
- ✅ Simples de implementar
- ✅ Requieren un evento disparador (hover, focus, click con JavaScript)
- ✅ Solo van de un estado A a un estado B
- ✅ Ideales para interacciones del usuario

### Cuándo Usar Transiciones
- Efectos hover en botones y enlaces
- Cambios de estado en formularios (focus, valid, invalid)
- Mostrar/ocultar elementos
- Cambios de color, tamaño o posición

---

## Propiedades de Transición

### 1. `transition-property`

Especifica qué propiedades CSS se animarán.

```css
/* Una sola propiedad */
transition-property: background-color;

/* Múltiples propiedades */
transition-property: background-color, transform, opacity;

/* Todas las propiedades que cambien */
transition-property: all;

/* Ninguna propiedad */
transition-property: none;
```

**Propiedades comúnmente animadas:**
- `opacity`
- `transform` (translate, rotate, scale)
- `background-color`, `color`
- `width`, `height`
- `margin`, `padding`
- `border-width`, `border-color`
- `box-shadow`
- `filter`

### 2. `transition-duration`

Define cuánto tiempo durará la transición.

```css
transition-duration: 0.3s;    /* 300 milisegundos */
transition-duration: 2s;      /* 2 segundos */
transition-duration: 500ms;   /* 500 milisegundos */
transition-duration: 0s;      /* Sin transición */
```

**Recomendaciones:**
- **0.1s - 0.2s**: Muy rápido, para cambios sutiles
- **0.2s - 0.4s**: Velocidad estándar, se siente natural
- **0.5s - 1s**: Lento, para efectos dramáticos
- **> 1s**: Muy lento, usar con precaución

### 3. `transition-timing-function`

Controla la aceleración de la transición (curva de velocidad).

```css
transition-timing-function: ease;        /* Por defecto - lento, rápido, lento */
transition-timing-function: linear;      /* Velocidad constante */
transition-timing-function: ease-in;     /* Acelera al inicio */
transition-timing-function: ease-out;    /* Desacelera al final */
transition-timing-function: ease-in-out; /* Acelera y desacelera */
transition-timing-function: cubic-bezier(0.68, -0.55, 0.265, 1.55); /* Personalizado */
```

**Cuándo usar cada una:**
- `ease`: Uso general, se siente natural
- `linear`: Rotaciones continuas, loaders
- `ease-in`: Elementos que desaparecen
- `ease-out`: Elementos que aparecen (recomendado)
- `ease-in-out`: Movimientos que empiezan y terminan en reposo
- `cubic-bezier`: Efectos personalizados (bounce, elastic)

### 4. `transition-delay`

Tiempo de espera antes de iniciar la transición.

```css
transition-delay: 0s;      /* Sin delay, inicia inmediatamente */
transition-delay: 0.5s;    /* Espera 500ms antes de iniciar */
transition-delay: 1s;      /* Espera 1 segundo */
transition-delay: -0.5s;   /* Inicia a mitad de la transición */
```

**Usos comunes:**
- Crear efectos escalonados
- Secuenciar múltiples transiciones
- Añadir pausa antes de un cambio

---

## Sintaxis y Uso

### Forma Completa (Longhand)

```css
.elemento {
  transition-property: background-color;
  transition-duration: 0.3s;
  transition-timing-function: ease-in-out;
  transition-delay: 0s;
}
```

### Forma Abreviada (Shorthand)

```css
.elemento {
  /* propiedad | duración | timing-function | delay */
  transition: background-color 0.3s ease-in-out 0s;
  
  /* Forma más común (sin delay) */
  transition: background-color 0.3s ease-in-out;
  
  /* Forma más simple */
  transition: all 0.3s;
}
```

### Múltiples Transiciones

```css
.elemento {
  transition: 
    background-color 0.3s ease,
    transform 0.5s cubic-bezier(0.68, -0.55, 0.265, 1.55),
    opacity 0.2s linear;
}
```

---

## Ejemplos Prácticos

### Ejemplo 1: Botón con Hover Simple

```css
.boton {
  background-color: #3498db;
  color: white;
  padding: 10px 20px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.boton:hover {
  background-color: #2980b9;
}
```

### Ejemplo 2: Escala con Sombra

```css
.tarjeta {
  background: white;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 2px 5px rgba(0,0,0,0.1);
  transition: all 0.3s ease;
}

.tarjeta:hover {
  transform: scale(1.05);
  box-shadow: 0 10px 30px rgba(0,0,0,0.2);
}
```

### Ejemplo 3: Fade In/Out

```css
.modal {
  opacity: 0;
  visibility: hidden;
  transition: opacity 0.3s ease, visibility 0.3s;
}

.modal.activo {
  opacity: 1;
  visibility: visible;
}
```

### Ejemplo 4: Menú Deslizante

```css
.menu {
  transform: translateX(-100%);
  transition: transform 0.4s cubic-bezier(0.68, -0.55, 0.265, 1.55);
}

.menu.abierto {
  transform: translateX(0);
}
```

### Ejemplo 5: Cambio de Color con Rotación

```css
.icono {
  color: #333;
  transition: 
    color 0.3s ease,
    transform 0.3s ease;
}

.icono:hover {
  color: #3498db;
  transform: rotate(180deg);
}
```

### Ejemplo 6: Efecto de Subrayado Animado

```css
.enlace {
  position: relative;
  text-decoration: none;
  color: #333;
}

.enlace::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 2px;
  background-color: #3498db;
  transition: width 0.3s ease;
}

.enlace:hover::after {
  width: 100%;
}
```

---

## Mejores Prácticas

### 1. Rendimiento

**✅ Propiedades Eficientes (no causan reflow/repaint):**
```css
/* BUENO - Usa GPU */
.elemento {
  transition: transform 0.3s, opacity 0.3s;
}
```

**❌ Propiedades Costosas (causan reflow):**
```css
/* MALO - Causa reflow */
.elemento {
  transition: width 0.3s, height 0.3s, top 0.3s, left 0.3s;
}
```

**Alternativa optimizada:**
```css
/* Usa transform en lugar de top/left */
.elemento {
  transition: transform 0.3s;
}

.elemento:hover {
  transform: translate(10px, 10px); /* En lugar de top: 10px; left: 10px; */
}
```

### 2. Accesibilidad

Respeta las preferencias de movimiento reducido:

```css
/* Transiciones normales */
.elemento {
  transition: all 0.3s ease;
}

/* Desactiva para usuarios con preferencia de movimiento reducido */
@media (prefers-reduced-motion: reduce) {
  .elemento {
    transition-duration: 0.01ms !important;
  }
}
```

### 3. Especificidad

```css
/* ✅ BUENO - Específico */
.boton {
  transition: background-color 0.3s ease, transform 0.3s ease;
}

/* ⚠️ ACEPTABLE - Conveniente pero menos eficiente */
.boton {
  transition: all 0.3s ease;
}
```

### 4. Estados Múltiples

```css
.boton {
  background-color: #3498db;
  transition: all 0.3s ease;
}

.boton:hover {
  background-color: #2980b9;
  transform: translateY(-2px);
}

.boton:active {
  transform: translateY(0);
  box-shadow: 0 2px 5px rgba(0,0,0,0.2);
}

.boton:focus {
  outline: 2px solid #3498db;
  outline-offset: 2px;
}
```

### 5. Transiciones Bidireccionales

Las transiciones funcionan en ambas direcciones automáticamente:

```css
.elemento {
  opacity: 0;
  transform: scale(0.8);
  transition: all 0.3s ease;
}

.elemento.visible {
  opacity: 1;
  transform: scale(1);
}

/* Al agregar/quitar la clase .visible, la transición ocurre en ambas direcciones */
```

---

## Propiedades No Animables

Algunas propiedades CSS **no pueden** ser animadas con transiciones:

❌ No animables:
- `display`
- `position`
- `font-family`
- `visibility` (pero puede usarse con opacity)

**Solución para `display`:**
```css
/* Combina visibility y opacity */
.elemento {
  opacity: 0;
  visibility: hidden;
  transition: opacity 0.3s, visibility 0.3s;
}

.elemento.visible {
  opacity: 1;
  visibility: visible;
}
```

---

## Debugging y Herramientas

### DevTools del Navegador

1. **Chrome/Edge DevTools:**
   - Inspecciona el elemento
   - Pestaña "Computed" → Busca "transition"
   - Usa el panel "Animations" para visualizar

2. **Firefox DevTools:**
   - Inspector → Pestaña "Animations"
   - Visualiza y controla la velocidad de reproducción

### Ralentizar Transiciones para Debug

```css
/* Temporalmente para debugging */
* {
  transition-duration: 2s !important;
}
```

---

## Recursos Adicionales

- **MDN Web Docs:** [CSS Transitions](https://developer.mozilla.org/es/docs/Web/CSS/CSS_Transitions)
- **Can I Use:** [Compatibilidad de Transitions](https://caniuse.com/css-transitions)
- **Cubic-bezier.com:** [Editor de curvas de Bézier](https://cubic-bezier.com)

---

## Resumen

| Propiedad | Descripción | Valor Típico |
|-----------|-------------|--------------|
| `transition-property` | Qué animar | `all`, `transform`, `opacity` |
| `transition-duration` | Cuánto dura | `0.3s`, `300ms` |
| `transition-timing-function` | Curva de velocidad | `ease`, `ease-out`, `cubic-bezier()` |
| `transition-delay` | Tiempo de espera | `0s`, `0.2s` |

**Forma abreviada:**
```css
transition: property duration timing-function delay;
```

**Ejemplo completo:**
```css
.elemento {
  transition: transform 0.3s ease-out 0s;
}
```
