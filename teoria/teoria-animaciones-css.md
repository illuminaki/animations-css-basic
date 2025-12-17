# Teoría Completa de Animaciones CSS

## Tabla de Contenidos
1. [Introducción a las Animaciones CSS](#introducción)
2. [Transiciones CSS](#transiciones-css)
3. [Transformaciones 2D](#transformaciones-2d)
4. [Transformaciones 3D](#transformaciones-3d)
5. [Keyframes y Animaciones](#keyframes-y-animaciones)
6. [Propiedades de Animación](#propiedades-de-animación)
7. [Timing Functions](#timing-functions)
8. [Técnicas Avanzadas](#técnicas-avanzadas)
9. [Mejores Prácticas](#mejores-prácticas)

---

## Introducción

Las animaciones CSS permiten crear efectos visuales dinámicos sin necesidad de JavaScript. Existen dos formas principales de animar elementos en CSS:

- **Transiciones**: Cambios suaves entre estados (hover, focus, etc.)
- **Animaciones con Keyframes**: Secuencias de animación más complejas y controladas

---

## Transiciones CSS

### ¿Qué son las Transiciones?

Las transiciones permiten cambiar los valores de las propiedades CSS de forma gradual durante un período de tiempo específico.

### Sintaxis Básica

```css
.elemento {
  transition: propiedad duración timing-function delay;
}
```

### Propiedades de Transición

#### `transition-property`
Especifica qué propiedades CSS se animarán.

```css
/* Una sola propiedad */
transition-property: background-color;

/* Múltiples propiedades */
transition-property: background-color, transform, opacity;

/* Todas las propiedades */
transition-property: all;
```

#### `transition-duration`
Define cuánto tiempo durará la transición.

```css
transition-duration: 0.3s;    /* 300 milisegundos */
transition-duration: 2s;      /* 2 segundos */
transition-duration: 500ms;   /* 500 milisegundos */
```

#### `transition-timing-function`
Controla la aceleración de la transición.

```css
transition-timing-function: ease;        /* Por defecto */
transition-timing-function: linear;      /* Velocidad constante */
transition-timing-function: ease-in;     /* Acelera al inicio */
transition-timing-function: ease-out;    /* Desacelera al final */
transition-timing-function: ease-in-out; /* Acelera y desacelera */
```

#### `transition-delay`
Tiempo de espera antes de iniciar la transición.

```css
transition-delay: 0s;      /* Sin delay */
transition-delay: 0.5s;    /* Espera 500ms */
transition-delay: 1s;      /* Espera 1 segundo */
```

### Forma Abreviada (Shorthand)

```css
.elemento {
  /* propiedad | duración | timing-function | delay */
  transition: all 0.3s ease-in-out 0s;
  
  /* Múltiples transiciones */
  transition: 
    background-color 0.3s ease,
    transform 0.5s cubic-bezier(0.68, -0.55, 0.265, 1.55);
}
```

### Ejemplo Práctico

```css
.boton {
  background-color: #3498db;
  color: white;
  padding: 10px 20px;
  border: none;
  transition: all 0.3s ease;
}

.boton:hover {
  background-color: #2980b9;
  transform: scale(1.05);
  box-shadow: 0 5px 15px rgba(0,0,0,0.3);
}
```

---

## Transformaciones 2D

Las transformaciones permiten modificar la posición, tamaño, rotación e inclinación de elementos.

### `transform: translate()`

Mueve un elemento desde su posición original.

```css
/* Sintaxis */
transform: translate(x, y);
transform: translateX(valor);
transform: translateY(valor);

/* Ejemplos */
transform: translate(50px, 100px);  /* Mueve 50px derecha, 100px abajo */
transform: translateX(30px);        /* Solo horizontal */
transform: translateY(-20px);       /* Solo vertical (arriba) */
```

### `transform: rotate()`

Rota un elemento alrededor de su punto de origen.

```css
/* Sintaxis */
transform: rotate(ángulo);

/* Ejemplos */
transform: rotate(45deg);     /* 45 grados horario */
transform: rotate(-90deg);    /* 90 grados antihorario */
transform: rotate(0.5turn);   /* Media vuelta */
transform: rotate(3.14rad);   /* En radianes */
```

### `transform: scale()`

Cambia el tamaño de un elemento.

```css
/* Sintaxis */
transform: scale(x, y);
transform: scaleX(valor);
transform: scaleY(valor);

/* Ejemplos */
transform: scale(1.5);        /* 150% del tamaño original */
transform: scale(2, 0.5);     /* Doble ancho, mitad alto */
transform: scaleX(0.8);       /* 80% del ancho */
transform: scale(0);          /* Invisible */
```

### `transform: skew()`

Inclina un elemento en el eje X y/o Y.

```css
/* Sintaxis */
transform: skew(x-angle, y-angle);
transform: skewX(ángulo);
transform: skewY(ángulo);

/* Ejemplos */
transform: skew(20deg, 10deg);
transform: skewX(15deg);
transform: skewY(-10deg);
```

### Transformaciones Múltiples

Puedes combinar múltiples transformaciones en una sola declaración:

```css
.elemento {
  /* El orden importa! */
  transform: translate(50px, 50px) rotate(45deg) scale(1.2);
}
```

> **Importante**: El orden de las transformaciones afecta el resultado final.

### `transform-origin`

Define el punto de origen para las transformaciones.

```css
/* Valores por defecto */
transform-origin: center center; /* 50% 50% */

/* Palabras clave */
transform-origin: top left;
transform-origin: bottom right;
transform-origin: center;

/* Valores específicos */
transform-origin: 50px 50px;
transform-origin: 0 0;
transform-origin: 100% 100%;
```

---

## Transformaciones 3D

Las transformaciones 3D añaden profundidad y perspectiva a los elementos.

### `perspective`

Define la distancia entre el usuario y el plano z=0.

```css
/* En el contenedor padre */
.contenedor {
  perspective: 1000px;
}

/* O en el elemento */
.elemento {
  transform: perspective(1000px) rotateY(45deg);
}
```

### `transform-style`

Determina si los elementos hijos se renderizan en 3D.

```css
.contenedor {
  transform-style: preserve-3d; /* Mantiene 3D */
  transform-style: flat;        /* Aplana a 2D */
}
```

### `backface-visibility`

Controla si la cara posterior de un elemento es visible.

```css
.carta {
  backface-visibility: hidden;  /* Oculta la parte trasera */
  backface-visibility: visible; /* Muestra la parte trasera */
}
```

### Transformaciones 3D Específicas

#### `translate3d()`
```css
transform: translate3d(x, y, z);
transform: translateZ(100px);
```

#### `rotate3d()`
```css
transform: rotateX(45deg);    /* Rota sobre eje X */
transform: rotateY(90deg);    /* Rota sobre eje Y */
transform: rotateZ(180deg);   /* Rota sobre eje Z */
transform: rotate3d(1, 1, 0, 45deg); /* Vector personalizado */
```

#### `scale3d()`
```css
transform: scale3d(x, y, z);
transform: scaleZ(2);
```

### Ejemplo: Tarjeta con Flip 3D

```css
.tarjeta-contenedor {
  perspective: 1000px;
}

.tarjeta {
  transform-style: preserve-3d;
  transition: transform 0.6s;
}

.tarjeta:hover {
  transform: rotateY(180deg);
}

.tarjeta-frente,
.tarjeta-atras {
  backface-visibility: hidden;
}

.tarjeta-atras {
  transform: rotateY(180deg);
}
```

---

## Keyframes y Animaciones

Los `@keyframes` permiten crear animaciones complejas definiendo estados intermedios.

### Sintaxis de @keyframes

```css
/* Con porcentajes */
@keyframes nombreAnimacion {
  0% {
    /* Estado inicial */
    opacity: 0;
    transform: translateY(-50px);
  }
  
  50% {
    /* Estado intermedio */
    opacity: 0.5;
  }
  
  100% {
    /* Estado final */
    opacity: 1;
    transform: translateY(0);
  }
}

/* Con from/to */
@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}
```

### Aplicar Animaciones

```css
.elemento {
  animation-name: nombreAnimacion;
  animation-duration: 2s;
}

/* Forma abreviada */
.elemento {
  animation: nombreAnimacion 2s;
}
```

---

## Propiedades de Animación

### `animation-name`
Nombre del @keyframes a utilizar.

```css
animation-name: fadeIn;
animation-name: slideIn, rotate;
```

### `animation-duration`
Duración de la animación.

```css
animation-duration: 2s;
animation-duration: 500ms;
```

### `animation-timing-function`
Curva de aceleración de la animación.

```css
animation-timing-function: ease;
animation-timing-function: linear;
animation-timing-function: ease-in-out;
animation-timing-function: cubic-bezier(0.42, 0, 0.58, 1);
animation-timing-function: steps(4, end);
```

### `animation-delay`
Tiempo de espera antes de iniciar.

```css
animation-delay: 0s;
animation-delay: 1s;
animation-delay: -0.5s; /* Inicia a mitad de la animación */
```

### `animation-iteration-count`
Número de veces que se repite la animación.

```css
animation-iteration-count: 1;        /* Una vez */
animation-iteration-count: 3;        /* Tres veces */
animation-iteration-count: infinite; /* Infinito */
```

### `animation-direction`
Dirección de la animación.

```css
animation-direction: normal;            /* 0% → 100% */
animation-direction: reverse;           /* 100% → 0% */
animation-direction: alternate;         /* 0% → 100% → 0% */
animation-direction: alternate-reverse; /* 100% → 0% → 100% */
```

### `animation-fill-mode`
Estilos aplicados antes/después de la animación.

```css
animation-fill-mode: none;      /* No aplica estilos */
animation-fill-mode: forwards;  /* Mantiene estado final */
animation-fill-mode: backwards; /* Aplica estado inicial durante delay */
animation-fill-mode: both;      /* Combina forwards y backwards */
```

### `animation-play-state`
Controla si la animación está en ejecución o pausada.

```css
animation-play-state: running; /* Ejecutándose */
animation-play-state: paused;  /* Pausada */

/* Ejemplo de uso */
.elemento:hover {
  animation-play-state: paused;
}
```

### Forma Abreviada (Shorthand)

```css
.elemento {
  animation: nombre duración timing-function delay iteration-count direction fill-mode;
  
  /* Ejemplo completo */
  animation: slideIn 2s ease-in-out 0.5s infinite alternate both;
  
  /* Múltiples animaciones */
  animation: 
    fadeIn 1s ease-out,
    slideUp 1s ease-out 0.5s;
}
```

---

## Timing Functions

Las timing functions controlan la aceleración de animaciones y transiciones.

### Funciones Predefinidas

```css
/* Ease (por defecto) - Lento, rápido, lento */
timing-function: ease;

/* Linear - Velocidad constante */
timing-function: linear;

/* Ease-in - Acelera al inicio */
timing-function: ease-in;

/* Ease-out - Desacelera al final */
timing-function: ease-out;

/* Ease-in-out - Acelera y desacelera */
timing-function: ease-in-out;
```

### Cubic Bezier Personalizado

Permite crear curvas de aceleración personalizadas.

```css
/* Sintaxis */
timing-function: cubic-bezier(x1, y1, x2, y2);

/* Ejemplos */
timing-function: cubic-bezier(0.42, 0, 0.58, 1);      /* ease-in-out */
timing-function: cubic-bezier(0.68, -0.55, 0.265, 1.55); /* bounce */
timing-function: cubic-bezier(0.175, 0.885, 0.32, 1.275); /* back */
```

> **Herramienta útil**: [cubic-bezier.com](https://cubic-bezier.com) para crear curvas personalizadas.

### Steps

Crea animaciones por pasos discretos en lugar de suaves.

```css
/* Sintaxis */
timing-function: steps(número, posición);

/* Ejemplos */
timing-function: steps(4, end);        /* 4 pasos, cambio al final */
timing-function: steps(10, start);     /* 10 pasos, cambio al inicio */
timing-function: step-start;           /* Equivale a steps(1, start) */
timing-function: step-end;             /* Equivale a steps(1, end) */
```

**Uso común**: Animaciones de sprites, efectos de máquina de escribir.

```css
/* Ejemplo: Animación de sprite */
@keyframes caminar {
  to {
    background-position: -800px 0;
  }
}

.personaje {
  animation: caminar 1s steps(8) infinite;
}
```

---

## Técnicas Avanzadas

### 1. Animaciones Encadenadas

```css
@keyframes secuencia {
  0%, 25% {
    transform: translateX(0);
  }
  25%, 50% {
    transform: translateX(100px);
  }
  50%, 75% {
    transform: translateX(100px) translateY(100px);
  }
  75%, 100% {
    transform: translateX(0) translateY(0);
  }
}
```

### 2. Animaciones con Delay Escalonado

```css
.item:nth-child(1) { animation-delay: 0s; }
.item:nth-child(2) { animation-delay: 0.1s; }
.item:nth-child(3) { animation-delay: 0.2s; }
.item:nth-child(4) { animation-delay: 0.3s; }

/* O con cálculo */
.item {
  animation: fadeIn 0.5s ease-out;
  animation-delay: calc(var(--index) * 0.1s);
}
```

### 3. Animaciones Infinitas Suaves

```css
@keyframes flotar {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-20px);
  }
}

.elemento {
  animation: flotar 3s ease-in-out infinite;
}
```

### 4. Animaciones con Variables CSS

```css
:root {
  --duracion: 2s;
  --color-inicio: #3498db;
  --color-fin: #e74c3c;
}

@keyframes cambioColor {
  from {
    background-color: var(--color-inicio);
  }
  to {
    background-color: var(--color-fin);
  }
}

.elemento {
  animation: cambioColor var(--duracion) infinite alternate;
}
```

### 5. Animaciones con Múltiples Elementos (Orquestación)

```css
.escena .elemento1 {
  animation: fadeIn 1s ease-out;
}

.escena .elemento2 {
  animation: slideIn 1s ease-out 0.5s both;
}

.escena .elemento3 {
  animation: rotate 1s ease-out 1s both;
}
```

### 6. Animaciones Basadas en Scroll (con CSS puro)

```css
/* Usando animation-timeline (experimental) */
@keyframes revelar {
  from {
    opacity: 0;
    transform: translateY(50px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.elemento {
  animation: revelar linear;
  animation-timeline: view();
  animation-range: entry 0% cover 30%;
}
```

### 7. Efectos de Partículas

```css
@keyframes particula {
  0% {
    transform: translate(0, 0) scale(1);
    opacity: 1;
  }
  100% {
    transform: translate(
      calc(var(--x) * 100px),
      calc(var(--y) * 100px)
    ) scale(0);
    opacity: 0;
  }
}

.particula {
  animation: particula 1s ease-out forwards;
}
```

### 8. Animaciones de Texto

```css
/* Efecto máquina de escribir */
@keyframes escribir {
  from {
    width: 0;
  }
  to {
    width: 100%;
  }
}

.texto-escribir {
  overflow: hidden;
  white-space: nowrap;
  border-right: 2px solid;
  animation: 
    escribir 4s steps(40) 1s both,
    parpadeo 0.5s step-end infinite;
}

@keyframes parpadeo {
  50% {
    border-color: transparent;
  }
}
```

---

## Mejores Prácticas

### 1. Rendimiento

#### ✅ Propiedades Eficientes
Anima solo propiedades que no causan reflow/repaint:
- `transform` (translate, rotate, scale)
- `opacity`

```css
/* ✅ BUENO - Usa transform */
.elemento {
  transform: translateX(100px);
}

/* ❌ MALO - Causa reflow */
.elemento {
  left: 100px;
}
```

#### ✅ Will-change
Optimiza animaciones complejas:

```css
.elemento {
  will-change: transform, opacity;
}

/* Remueve después de la animación */
.elemento.animado {
  will-change: auto;
}
```

#### ⚠️ No abuses de will-change
Solo úsalo cuando sea necesario, ya que consume memoria.

### 2. Accesibilidad

Respeta las preferencias de movimiento reducido:

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}

/* O desactiva animaciones específicas */
@media (prefers-reduced-motion: reduce) {
  .animacion-decorativa {
    animation: none;
  }
}
```

### 3. Compatibilidad

Usa prefijos cuando sea necesario:

```css
.elemento {
  -webkit-animation: slideIn 1s;
  animation: slideIn 1s;
  
  -webkit-transform: translateX(100px);
  transform: translateX(100px);
}
```

### 4. Organización

```css
/* Agrupa animaciones relacionadas */
@keyframes fadeIn { /* ... */ }
@keyframes fadeOut { /* ... */ }
@keyframes slideIn { /* ... */ }

/* Usa nombres descriptivos */
@keyframes boton-hover-efecto { /* ... */ }
@keyframes modal-aparecer { /* ... */ }
```

### 5. Debugging

```css
/* Ralentiza animaciones para debugging */
* {
  animation-duration: 10s !important;
  transition-duration: 2s !important;
}
```

### 6. Evita Animaciones Excesivas

```css
/* ❌ MALO - Demasiadas animaciones */
.elemento {
  animation: 
    fadeIn 1s,
    slideIn 1s,
    rotate 1s,
    scale 1s,
    colorChange 1s;
}

/* ✅ BUENO - Animación enfocada */
.elemento {
  animation: entradaElemento 1s ease-out;
}

@keyframes entradaElemento {
  from {
    opacity: 0;
    transform: translateY(20px) scale(0.95);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}
```

---

## Recursos Adicionales

### Herramientas Útiles
- **[Animista](https://animista.net)**: Generador de animaciones CSS
- **[Cubic-bezier.com](https://cubic-bezier.com)**: Editor de curvas de Bézier
- **[Keyframes.app](https://keyframes.app)**: Editor visual de keyframes
- **[CSS Animation Rocks](https://cssanimation.rocks)**: Tutoriales y ejemplos

### Propiedades Animables
No todas las propiedades CSS pueden ser animadas. Las más comunes son:
- `opacity`
- `transform` (translate, rotate, scale, skew)
- `color`, `background-color`
- `width`, `height`
- `margin`, `padding`
- `border-width`, `border-color`
- `box-shadow`
- `filter`

### Navegadores y Soporte
- Verifica compatibilidad en [Can I Use](https://caniuse.com)
- Usa autoprefixer para compatibilidad automática
- Considera fallbacks para navegadores antiguos

---

## Conclusión

Las animaciones CSS son una herramienta poderosa para mejorar la experiencia del usuario. Recuerda:

1. **Usa transiciones** para cambios simples de estado
2. **Usa keyframes** para animaciones complejas
3. **Optimiza el rendimiento** usando `transform` y `opacity`
4. **Respeta la accesibilidad** con `prefers-reduced-motion`
5. **Mantén las animaciones sutiles** y con propósito
6. **Prueba en diferentes dispositivos** y navegadores

Con práctica y experimentación, podrás crear experiencias web fluidas y atractivas que deleiten a tus usuarios.
