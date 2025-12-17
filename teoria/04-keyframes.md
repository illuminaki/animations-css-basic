# Keyframes y Animaciones - Guía Completa

## Introducción

Los `@keyframes` permiten crear animaciones complejas definiendo estados intermedios. A diferencia de las transiciones, las animaciones pueden ejecutarse automáticamente, repetirse y tener múltiples etapas.

## Sintaxis de @keyframes

```css
/* Con porcentajes */
@keyframes nombreAnimacion {
  0% {
    opacity: 0;
    transform: translateY(-50px);
  }
  50% {
    opacity: 0.5;
  }
  100% {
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

## Propiedades de Animation

### animation-name
```css
animation-name: fadeIn;
animation-name: slideIn, rotate; /* Múltiples */
```

### animation-duration
```css
animation-duration: 2s;
animation-duration: 500ms;
```

### animation-timing-function
```css
animation-timing-function: ease;
animation-timing-function: linear;
animation-timing-function: cubic-bezier(0.42, 0, 0.58, 1);
animation-timing-function: steps(4, end);
```

### animation-delay
```css
animation-delay: 0s;
animation-delay: 1s;
animation-delay: -0.5s; /* Inicia a mitad */
```

### animation-iteration-count
```css
animation-iteration-count: 1;        /* Una vez */
animation-iteration-count: 3;        /* Tres veces */
animation-iteration-count: infinite; /* Infinito */
```

### animation-direction
```css
animation-direction: normal;            /* 0% → 100% */
animation-direction: reverse;           /* 100% → 0% */
animation-direction: alternate;         /* 0% → 100% → 0% */
animation-direction: alternate-reverse; /* 100% → 0% → 100% */
```

### animation-fill-mode
```css
animation-fill-mode: none;      /* No aplica estilos */
animation-fill-mode: forwards;  /* Mantiene estado final */
animation-fill-mode: backwards; /* Aplica estado inicial durante delay */
animation-fill-mode: both;      /* Combina forwards y backwards */
```

### animation-play-state
```css
animation-play-state: running; /* Ejecutándose */
animation-play-state: paused;  /* Pausada */
```

## Forma Abreviada

```css
animation: nombre duración timing-function delay iteration-count direction fill-mode;

/* Ejemplo */
animation: slideIn 2s ease-in-out 0.5s infinite alternate both;
```

## Ejemplos Prácticos

### Bounce
```css
@keyframes bounce {
  0%, 20%, 50%, 80%, 100% {
    transform: translateY(0);
  }
  40% {
    transform: translateY(-30px);
  }
  60% {
    transform: translateY(-15px);
  }
}

.elemento {
  animation: bounce 2s infinite;
}
```

### Pulse
```css
@keyframes pulse {
  0%, 100% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.1);
  }
}

.elemento {
  animation: pulse 1.5s infinite;
}
```

### Shake
```css
@keyframes shake {
  0%, 100% {
    transform: translateX(0);
  }
  10%, 30%, 50%, 70%, 90% {
    transform: translateX(-10px);
  }
  20%, 40%, 60%, 80% {
    transform: translateX(10px);
  }
}

.elemento {
  animation: shake 0.8s;
}
```

## Mejores Prácticas

1. **Nombres descriptivos**: `fadeIn`, `slideUp`, `rotateIn`
2. **Usa forwards para mantener estado final**
3. **Combina alternate con infinite para efectos de ida y vuelta**
4. **Respeta prefers-reduced-motion**

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
  }
}
```

## Recursos

- [MDN: @keyframes](https://developer.mozilla.org/es/docs/Web/CSS/@keyframes)
- [MDN: animation](https://developer.mozilla.org/es/docs/Web/CSS/animation)
- [Animista](https://animista.net) - Generador de animaciones
