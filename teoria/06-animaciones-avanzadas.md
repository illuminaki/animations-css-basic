# Animaciones Avanzadas - Guía Completa

## Técnicas Sofisticadas

### 1. Float (Flotación)
```css
@keyframes float {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-20px);
  }
}

.elemento {
  animation: float 3s ease-in-out infinite;
}
```

### 2. Glow (Brillo)
```css
@keyframes glow {
  0%, 100% {
    box-shadow: 0 0 5px #667eea, 0 0 10px #667eea;
  }
  50% {
    box-shadow: 0 0 20px #667eea, 0 0 30px #667eea, 0 0 40px #667eea;
  }
}

.elemento {
  animation: glow 2s infinite;
}
```

### 3. Gradient Animation
```css
@keyframes gradient {
  0% {
    background-position: 0% 50%;
  }
  50% {
    background-position: 100% 50%;
  }
  100% {
    background-position: 0% 50%;
  }
}

.elemento {
  background: linear-gradient(270deg, #667eea, #764ba2, #f093fb);
  background-size: 600% 600%;
  animation: gradient 4s ease infinite;
}
```

### 4. Typing Effect
```css
@keyframes typing {
  from {
    width: 0;
  }
  to {
    width: 100%;
  }
}

@keyframes blink {
  50% {
    border-color: transparent;
  }
}

.texto {
  overflow: hidden;
  white-space: nowrap;
  border-right: 3px solid;
  animation: 
    typing 3.5s steps(40, end),
    blink 0.75s step-end infinite;
}
```

### 5. Morphing (Formas Orgánicas)
```css
@keyframes morphing {
  0%, 100% {
    border-radius: 30% 70% 70% 30% / 30% 30% 70% 70%;
  }
  25% {
    border-radius: 58% 42% 75% 25% / 76% 46% 54% 24%;
  }
  50% {
    border-radius: 50% 50% 33% 67% / 55% 27% 73% 45%;
  }
  75% {
    border-radius: 33% 67% 58% 42% / 63% 68% 32% 37%;
  }
}

.blob {
  animation: morphing 8s ease-in-out infinite;
}
```

### 6. Neon Text
```css
@keyframes neon {
  0%, 100% {
    text-shadow: 
      0 0 10px #fff,
      0 0 20px #fff,
      0 0 30px #667eea,
      0 0 40px #667eea;
  }
  50% {
    text-shadow: 
      0 0 5px #fff,
      0 0 10px #fff,
      0 0 15px #667eea,
      0 0 20px #667eea;
  }
}

.neon {
  color: #fff;
  animation: neon 1.5s ease-in-out infinite;
}
```

## Propiedades Avanzadas

### Filter
```css
.elemento {
  filter: blur(0px) brightness(1) contrast(1);
  transition: filter 0.3s;
}

.elemento:hover {
  filter: blur(2px) brightness(1.2) contrast(1.1);
}
```

### Clip-path
```css
@keyframes wave {
  0%, 100% {
    clip-path: polygon(
      0% 45%, 15% 44%, 33% 50%, 54% 60%,
      70% 61%, 84% 59%, 100% 52%,
      100% 100%, 0% 100%
    );
  }
  50% {
    clip-path: polygon(
      0% 60%, 16% 65%, 34% 66%, 51% 62%,
      67% 50%, 84% 45%, 100% 46%,
      100% 100%, 0% 100%
    );
  }
}
```

### Backdrop Filter (Glassmorphism)
```css
.glass {
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px) saturate(180%);
  border: 1px solid rgba(255, 255, 255, 0.2);
}
```

## Animaciones con Variables CSS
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

## Optimización de Rendimiento

### Will-change
```css
.elemento {
  will-change: transform, opacity;
}

/* Remueve después */
.elemento.animado {
  will-change: auto;
}
```

### Transform: translateZ(0)
```css
.elemento {
  transform: translateZ(0); /* Fuerza aceleración GPU */
}
```

## Mejores Prácticas

1. **Anima solo transform y opacity** para mejor rendimiento
2. **Usa will-change con moderación**
3. **Evita animar width, height, top, left**
4. **Limita elementos animados simultáneamente**
5. **Respeta prefers-reduced-motion**

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
  }
}
```

## Recursos

- [Animista](https://animista.net) - Generador de animaciones
- [CSS Animation Rocks](https://cssanimation.rocks)
- [Keyframes.app](https://keyframes.app) - Editor visual
