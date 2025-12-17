# Transformaciones 2D - Guía Completa

## Índice
1. [Introducción](#introducción)
2. [Funciones de Transformación](#funciones-de-transformación)
3. [transform-origin](#transform-origin)
4. [Ejemplos Prácticos](#ejemplos-prácticos)
5. [Mejores Prácticas](#mejores-prácticas)

---

## Introducción

Las **transformaciones 2D** permiten modificar la posición, tamaño, rotación e inclinación de elementos en el plano bidimensional sin afectar el flujo del documento.

### Ventajas Clave
- ✅ **Alto rendimiento**: No causan reflow del navegador
- ✅ **Aceleración GPU**: Renderizado eficiente
- ✅ **Combinables**: Múltiples transformaciones en una sola declaración
- ✅ **Reversibles**: Fácil de animar con transiciones

---

## Funciones de Transformación

### 1. `translate()` - Mover Elementos

Mueve un elemento desde su posición original.

```css
/* Sintaxis */
transform: translate(x, y);
transform: translateX(valor);
transform: translateY(valor);

/* Ejemplos */
transform: translate(50px, 100px);  /* 50px derecha, 100px abajo */
transform: translate(-30px, 0);     /* 30px izquierda */
transform: translateX(100px);       /* Solo horizontal */
transform: translateY(-50px);       /* Solo vertical (arriba) */

/* Con porcentajes (relativo al tamaño del elemento) */
transform: translate(50%, 50%);     /* Mitad del ancho y alto */
transform: translate(-50%, -50%);   /* Centrar absolutamente */
```

**Casos de uso:**
- Centrar elementos con position absolute
- Crear efectos de desplazamiento
- Animaciones de entrada/salida
- Menús deslizantes

**Ejemplo de centrado:**
```css
.centrado {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}
```

### 2. `rotate()` - Rotar Elementos

Rota un elemento alrededor de su punto de origen.

```css
/* Sintaxis */
transform: rotate(ángulo);

/* Unidades de ángulo */
transform: rotate(45deg);     /* Grados (0-360) */
transform: rotate(-90deg);    /* Negativo = antihorario */
transform: rotate(0.5turn);   /* Vueltas (1turn = 360deg) */
transform: rotate(3.14rad);   /* Radianes */
transform: rotate(100grad);   /* Gradianes */

/* Ejemplos prácticos */
transform: rotate(15deg);     /* Rotación sutil */
transform: rotate(180deg);    /* Media vuelta */
transform: rotate(360deg);    /* Vuelta completa */
```

**Casos de uso:**
- Iconos de menú (hamburguesa → X)
- Flechas de acordeones
- Efectos de carga (spinners)
- Elementos decorativos

### 3. `scale()` - Escalar Elementos

Cambia el tamaño de un elemento.

```css
/* Sintaxis */
transform: scale(x, y);
transform: scaleX(valor);
transform: scaleY(valor);

/* Ejemplos */
transform: scale(1.5);        /* 150% del tamaño (ambos ejes) */
transform: scale(2, 0.5);     /* Doble ancho, mitad alto */
transform: scaleX(0.8);       /* 80% del ancho */
transform: scaleY(1.2);       /* 120% del alto */
transform: scale(0);          /* Invisible (tamaño 0) */
transform: scale(-1, 1);      /* Espejo horizontal */
```

**Valores importantes:**
- `scale(1)` = Tamaño original (100%)
- `scale(0.5)` = Mitad del tamaño (50%)
- `scale(2)` = Doble tamaño (200%)
- `scale(0)` = Invisible
- `scale(-1)` = Invertido

**Casos de uso:**
- Efectos hover en botones
- Zoom en imágenes
- Animaciones de aparición
- Efectos de pulso

### 4. `skew()` - Inclinar Elementos

Inclina un elemento en el eje X y/o Y.

```css
/* Sintaxis */
transform: skew(x-angle, y-angle);
transform: skewX(ángulo);
transform: skewY(ángulo);

/* Ejemplos */
transform: skew(20deg, 10deg);  /* Inclina en X e Y */
transform: skewX(15deg);        /* Solo eje X */
transform: skewY(-10deg);       /* Solo eje Y */
transform: skew(30deg);         /* Solo X (Y es 0) */
```

**Casos de uso:**
- Efectos de perspectiva
- Diseños creativos
- Elementos decorativos
- Efectos de movimiento

---

## transform-origin

Define el punto de origen para las transformaciones. Por defecto es el centro del elemento (`50% 50%`).

### Sintaxis

```css
/* Palabras clave */
transform-origin: center;           /* 50% 50% */
transform-origin: top left;         /* 0% 0% */
transform-origin: top right;        /* 100% 0% */
transform-origin: bottom left;      /* 0% 100% */
transform-origin: bottom right;     /* 100% 100% */
transform-origin: top center;       /* 50% 0% */

/* Valores específicos */
transform-origin: 50px 50px;        /* Píxeles desde esquina superior izquierda */
transform-origin: 0 0;              /* Esquina superior izquierda */
transform-origin: 100% 100%;        /* Esquina inferior derecha */

/* Tres valores (incluye eje Z para 3D) */
transform-origin: 50% 50% 0;
```

### Ejemplos Visuales

```css
/* Rotar desde esquina superior izquierda */
.elemento {
  transform-origin: top left;
  transform: rotate(45deg);
}

/* Escalar desde el centro (por defecto) */
.elemento {
  transform-origin: center;
  transform: scale(1.5);
}

/* Rotar desde el borde derecho */
.elemento {
  transform-origin: right center;
  transform: rotate(90deg);
}
```

---

## Transformaciones Múltiples

Puedes combinar múltiples transformaciones en una sola declaración.

### Sintaxis

```css
/* El ORDEN importa */
transform: translate(50px, 50px) rotate(45deg) scale(1.2);
```

### ⚠️ El Orden Importa

```css
/* Ejemplo 1: Translate → Rotate */
transform: translate(100px, 0) rotate(45deg);
/* Mueve 100px a la derecha, LUEGO rota */

/* Ejemplo 2: Rotate → Translate */
transform: rotate(45deg) translate(100px, 0);
/* Rota primero, LUEGO mueve en la dirección rotada */
```

### Orden Recomendado

```css
/* Orden típico: translate → rotate → scale → skew */
transform: 
  translate(50px, 50px)
  rotate(45deg)
  scale(1.2)
  skew(10deg);
```

---

## Ejemplos Prácticos

### Ejemplo 1: Botón con Hover

```css
.boton {
  transition: transform 0.3s ease;
}

.boton:hover {
  transform: translateY(-3px) scale(1.05);
}

.boton:active {
  transform: translateY(0) scale(0.98);
}
```

### Ejemplo 2: Card Flip Horizontal

```css
.tarjeta {
  transition: transform 0.6s ease;
}

.tarjeta:hover {
  transform: rotateY(180deg);
}
```

### Ejemplo 3: Menú Hamburguesa → X

```css
.hamburguesa .linea1 {
  transition: transform 0.3s ease;
}

.hamburguesa.activo .linea1 {
  transform: rotate(45deg) translateY(8px);
}

.hamburguesa.activo .linea2 {
  transform: scaleX(0);
}

.hamburguesa.activo .linea3 {
  transform: rotate(-45deg) translateY(-8px);
}
```

### Ejemplo 4: Efecto de Zoom en Imagen

```css
.contenedor-imagen {
  overflow: hidden;
}

.contenedor-imagen img {
  transition: transform 0.5s ease;
}

.contenedor-imagen:hover img {
  transform: scale(1.2);
}
```

### Ejemplo 5: Rotación Continua (Loader)

```css
@keyframes girar {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

.spinner {
  animation: girar 1s linear infinite;
}
```

### Ejemplo 6: Efecto Parallax Simple

```css
.capa-fondo {
  transform: translateY(calc(var(--scroll) * 0.5px));
}

.capa-frente {
  transform: translateY(calc(var(--scroll) * 0.2px));
}
```

---

## Mejores Prácticas

### 1. Rendimiento

**✅ BUENO - Usa transform:**
```css
.elemento {
  transform: translateX(100px);
}
```

**❌ MALO - No uses top/left:**
```css
.elemento {
  left: 100px; /* Causa reflow */
}
```

### 2. Centrado Absoluto

```css
.centrado {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}
```

### 3. Combinar con Transiciones

```css
.elemento {
  transition: transform 0.3s ease;
}

.elemento:hover {
  transform: scale(1.1) rotate(5deg);
}
```

### 4. Usar Variables CSS

```css
:root {
  --escala: 1.2;
  --rotacion: 45deg;
}

.elemento:hover {
  transform: scale(var(--escala)) rotate(var(--rotacion));
}
```

### 5. Accesibilidad

```css
@media (prefers-reduced-motion: reduce) {
  .elemento {
    transform: none !important;
  }
}
```

---

## Propiedades Relacionadas

### will-change

Optimiza animaciones complejas:

```css
.elemento {
  will-change: transform;
}

/* Remueve después de la animación */
.elemento.animado {
  will-change: auto;
}
```

### backface-visibility

Controla la visibilidad durante rotaciones:

```css
.elemento {
  backface-visibility: hidden; /* Oculta la parte trasera */
}
```

---

## Compatibilidad

Las transformaciones 2D tienen excelente soporte en todos los navegadores modernos. Para navegadores antiguos:

```css
.elemento {
  -webkit-transform: rotate(45deg); /* Safari antiguo */
  -moz-transform: rotate(45deg);    /* Firefox antiguo */
  -ms-transform: rotate(45deg);     /* IE9 */
  transform: rotate(45deg);         /* Estándar */
}
```

---

## Resumen de Funciones

| Función | Descripción | Ejemplo |
|---------|-------------|---------|
| `translate(x, y)` | Mueve el elemento | `translate(50px, 100px)` |
| `translateX(x)` | Mueve horizontalmente | `translateX(50px)` |
| `translateY(y)` | Mueve verticalmente | `translateY(100px)` |
| `rotate(angle)` | Rota el elemento | `rotate(45deg)` |
| `scale(x, y)` | Escala el elemento | `scale(1.5)` |
| `scaleX(x)` | Escala horizontalmente | `scaleX(2)` |
| `scaleY(y)` | Escala verticalmente | `scaleY(0.5)` |
| `skew(x, y)` | Inclina el elemento | `skew(20deg, 10deg)` |
| `skewX(x)` | Inclina horizontalmente | `skewX(15deg)` |
| `skewY(y)` | Inclina verticalmente | `skewY(10deg)` |

---

## Recursos Adicionales

- **MDN:** [CSS Transforms](https://developer.mozilla.org/es/docs/Web/CSS/transform)
- **Can I Use:** [Transform 2D](https://caniuse.com/transforms2d)
- **CSS Tricks:** [Transform Guide](https://css-tricks.com/almanac/properties/t/transform/)
