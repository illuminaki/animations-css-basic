# Transformaciones 3D - Guía Completa

## Índice
1. [Introducción](#introducción)
2. [Propiedades Fundamentales](#propiedades-fundamentales)
3. [Funciones 3D](#funciones-3d)
4. [Ejemplos Prácticos](#ejemplos-prácticos)
5. [Mejores Prácticas](#mejores-prácticas)

---

## Introducción

Las **transformaciones 3D** permiten manipular elementos en un espacio tridimensional, creando efectos de profundidad y perspectiva que van más allá del plano 2D.

### Conceptos Clave
- **Eje X**: Horizontal (izquierda-derecha)
- **Eje Y**: Vertical (arriba-abajo)
- **Eje Z**: Profundidad (cerca-lejos del observador)

---

## Propiedades Fundamentales

### 1. `perspective`

Define la distancia entre el observador y el plano z=0. Crea el efecto de profundidad.

```css
/* En el contenedor PADRE */
.contenedor {
  perspective: 1000px;
}

/* O directamente en el elemento */
.elemento {
  transform: perspective(1000px) rotateY(45deg);
}
```

**Valores recomendados:**
- `500px - 800px`: Perspectiva dramática (muy cerca)
- `1000px - 1500px`: Perspectiva natural (recomendado)
- `2000px+`: Perspectiva sutil (muy lejos)

**Ejemplo comparativo:**
```css
/* Perspectiva cercana - efecto dramático */
.cerca {
  perspective: 500px;
}

/* Perspectiva lejana - efecto sutil */
.lejos {
  perspective: 2000px;
}
```

### 2. `perspective-origin`

Define desde dónde el observador mira el elemento.

```css
.contenedor {
  perspective: 1000px;
  perspective-origin: center center; /* Por defecto */
  perspective-origin: top left;
  perspective-origin: 50% 0%;
}
```

### 3. `transform-style`

Determina si los elementos hijos se renderizan en 3D o se aplanan a 2D.

```css
.contenedor {
  transform-style: preserve-3d; /* Mantiene contexto 3D en hijos */
  transform-style: flat;        /* Aplana a 2D (por defecto) */
}
```

**Cuándo usar `preserve-3d`:**
- Cubos 3D
- Carruseles 3D
- Efectos de capas con profundidad
- Cualquier escena con múltiples elementos en 3D

### 4. `backface-visibility`

Controla si la cara posterior de un elemento es visible cuando está rotado.

```css
.tarjeta {
  backface-visibility: visible; /* Por defecto - se ve la parte trasera */
  backface-visibility: hidden;  /* Oculta la parte trasera */
}
```

**Uso principal:** Card flips y efectos de volteo.

---

## Funciones 3D

### 1. `rotateX()` - Rotación sobre Eje X

Rota el elemento sobre el eje horizontal.

```css
transform: rotateX(45deg);   /* Rota hacia adelante/atrás */
transform: rotateX(90deg);   /* Perpendicular al observador */
transform: rotateX(180deg);  /* Boca abajo */
```

### 2. `rotateY()` - Rotación sobre Eje Y

Rota el elemento sobre el eje vertical.

```css
transform: rotateY(45deg);   /* Rota izquierda/derecha */
transform: rotateY(90deg);   /* De perfil */
transform: rotateY(180deg);  /* Volteo horizontal */
```

### 3. `rotateZ()` - Rotación sobre Eje Z

Rota el elemento sobre el eje de profundidad (igual que `rotate()` en 2D).

```css
transform: rotateZ(45deg);   /* Igual a rotate(45deg) */
```

### 4. `rotate3d()` - Rotación en Vector Personalizado

```css
/* rotate3d(x, y, z, ángulo) */
transform: rotate3d(1, 1, 0, 45deg); /* Rota en diagonal */
transform: rotate3d(0, 1, 0, 90deg); /* Equivale a rotateY(90deg) */
```

### 5. `translate3d()` - Movimiento en 3D

```css
transform: translate3d(x, y, z);
transform: translate3d(50px, 100px, 200px);

/* Funciones individuales */
transform: translateZ(100px);  /* Acerca al observador */
transform: translateZ(-100px); /* Aleja del observador */
```

### 6. `scale3d()` - Escala en 3D

```css
transform: scale3d(x, y, z);
transform: scale3d(1.5, 1.5, 2);

/* Función individual */
transform: scaleZ(2); /* Escala en profundidad */
```

---

## Ejemplos Prácticos

### Ejemplo 1: Card Flip Básico

```css
.tarjeta-contenedor {
  perspective: 1000px;
  width: 300px;
  height: 200px;
}

.tarjeta {
  width: 100%;
  height: 100%;
  position: relative;
  transform-style: preserve-3d;
  transition: transform 0.6s;
}

.tarjeta:hover {
  transform: rotateY(180deg);
}

.tarjeta-frente,
.tarjeta-atras {
  position: absolute;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;
}

.tarjeta-atras {
  transform: rotateY(180deg);
}
```

### Ejemplo 2: Cubo 3D

```css
.cubo-contenedor {
  perspective: 1000px;
  width: 200px;
  height: 200px;
}

.cubo {
  width: 100%;
  height: 100%;
  position: relative;
  transform-style: preserve-3d;
  animation: rotar-cubo 10s infinite linear;
}

.cara {
  position: absolute;
  width: 200px;
  height: 200px;
  border: 2px solid #333;
}

.cara-frente  { transform: translateZ(100px); }
.cara-atras   { transform: rotateY(180deg) translateZ(100px); }
.cara-derecha { transform: rotateY(90deg) translateZ(100px); }
.cara-izquierda { transform: rotateY(-90deg) translateZ(100px); }
.cara-arriba  { transform: rotateX(90deg) translateZ(100px); }
.cara-abajo   { transform: rotateX(-90deg) translateZ(100px); }

@keyframes rotar-cubo {
  from {
    transform: rotateX(0deg) rotateY(0deg);
  }
  to {
    transform: rotateX(360deg) rotateY(360deg);
  }
}
```

### Ejemplo 3: Carrusel 3D

```css
.carrusel {
  perspective: 1000px;
  width: 300px;
  height: 200px;
}

.carrusel-contenedor {
  width: 100%;
  height: 100%;
  position: relative;
  transform-style: preserve-3d;
  transition: transform 1s;
}

.item {
  position: absolute;
  width: 250px;
  height: 180px;
}

/* 8 items en círculo */
.item:nth-child(1) { transform: rotateY(0deg) translateZ(400px); }
.item:nth-child(2) { transform: rotateY(45deg) translateZ(400px); }
.item:nth-child(3) { transform: rotateY(90deg) translateZ(400px); }
.item:nth-child(4) { transform: rotateY(135deg) translateZ(400px); }
.item:nth-child(5) { transform: rotateY(180deg) translateZ(400px); }
.item:nth-child(6) { transform: rotateY(225deg) translateZ(400px); }
.item:nth-child(7) { transform: rotateY(270deg) translateZ(400px); }
.item:nth-child(8) { transform: rotateY(315deg) translateZ(400px); }

/* Rotar el carrusel */
.carrusel-contenedor.rotado {
  transform: rotateY(45deg);
}
```

### Ejemplo 4: Efecto de Libro Abierto

```css
.libro {
  perspective: 2000px;
}

.pagina-izquierda {
  transform-origin: right center;
  transition: transform 1s;
}

.libro.abierto .pagina-izquierda {
  transform: rotateY(-160deg);
}

.pagina-derecha {
  transform-origin: left center;
  transition: transform 1s;
}

.libro.abierto .pagina-derecha {
  transform: rotateY(160deg);
}
```

### Ejemplo 5: Efecto Parallax 3D

```css
.escena {
  perspective: 1000px;
}

.capa {
  transition: transform 0.3s;
}

/* Al mover el mouse */
.capa-fondo {
  transform: translateZ(-100px) translate(var(--x), var(--y));
}

.capa-media {
  transform: translateZ(0px) translate(calc(var(--x) * 0.5), calc(var(--y) * 0.5));
}

.capa-frente {
  transform: translateZ(100px) translate(calc(var(--x) * 0.2), calc(var(--y) * 0.2));
}
```

---

## Mejores Prácticas

### 1. Siempre Define Perspective en el Padre

```css
/* ✅ CORRECTO */
.contenedor {
  perspective: 1000px;
}

.hijo {
  transform: rotateY(45deg);
}

/* ❌ INCORRECTO - Menos eficiente */
.hijo {
  transform: perspective(1000px) rotateY(45deg);
}
```

### 2. Usa preserve-3d para Escenas Complejas

```css
.escena-3d {
  transform-style: preserve-3d;
}
```

### 3. Oculta Backface para Card Flips

```css
.tarjeta-frente,
.tarjeta-atras {
  backface-visibility: hidden;
}
```

### 4. Optimiza con will-change

```css
.elemento-3d {
  will-change: transform;
}

/* Remueve después */
.elemento-3d.animado {
  will-change: auto;
}
```

### 5. Accesibilidad

```css
@media (prefers-reduced-motion: reduce) {
  .elemento-3d {
    transform: none !important;
    perspective: none !important;
  }
}
```

---

## Debugging 3D

### Visualizar Ejes

```css
/* Añade bordes de colores para debug */
.debug-x { border-left: 3px solid red; }
.debug-y { border-top: 3px solid green; }
.debug-z { border: 3px solid blue; }
```

### Rotar la Escena para Ver

```css
.escena {
  transform: rotateX(30deg) rotateY(30deg);
}
```

---

## Compatibilidad

Las transformaciones 3D tienen buen soporte, pero considera prefijos para navegadores antiguos:

```css
.elemento {
  -webkit-perspective: 1000px;
  perspective: 1000px;
  
  -webkit-transform: rotateY(45deg);
  transform: rotateY(45deg);
  
  -webkit-transform-style: preserve-3d;
  transform-style: preserve-3d;
}
```

---

## Resumen de Propiedades

| Propiedad | Descripción | Valor Típico |
|-----------|-------------|--------------|
| `perspective` | Distancia del observador | `1000px` |
| `perspective-origin` | Punto de vista | `center center` |
| `transform-style` | Contexto 3D | `preserve-3d` |
| `backface-visibility` | Visibilidad trasera | `hidden` |

## Resumen de Funciones

| Función | Descripción | Ejemplo |
|---------|-------------|---------|
| `rotateX(angle)` | Rota sobre eje X | `rotateX(45deg)` |
| `rotateY(angle)` | Rota sobre eje Y | `rotateY(90deg)` |
| `rotateZ(angle)` | Rota sobre eje Z | `rotateZ(180deg)` |
| `rotate3d(x,y,z,a)` | Rota en vector | `rotate3d(1,1,0,45deg)` |
| `translateZ(z)` | Mueve en profundidad | `translateZ(100px)` |
| `translate3d(x,y,z)` | Mueve en 3D | `translate3d(10px,20px,30px)` |
| `scaleZ(z)` | Escala en profundidad | `scaleZ(2)` |
| `scale3d(x,y,z)` | Escala en 3D | `scale3d(1.5,1.5,2)` |

---

## Recursos Adicionales

- **MDN:** [CSS 3D Transforms](https://developer.mozilla.org/es/docs/Web/CSS/CSS_Transforms/Using_CSS_transforms#3D_specific_CSS_properties)
- **Can I Use:** [3D Transforms](https://caniuse.com/transforms3d)
- **Desmos:** [3D Transform Visualizer](https://www.desmos.com/calculator)
