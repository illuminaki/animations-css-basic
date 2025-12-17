# Botones Animados - Guía Completa

## Principios de Diseño

Los botones animados deben:
- ✅ Ser rápidos (0.2s - 0.4s)
- ✅ Indicar claramente interactividad
- ✅ No distraer del contenido
- ✅ Proporcionar retroalimentación visual

## Efectos Populares

### 1. Elevate (Elevación)
```css
.btn-elevate {
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.btn-elevate:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 20px rgba(0,0,0,0.2);
}

.btn-elevate:active {
  transform: translateY(-1px);
  box-shadow: 0 5px 10px rgba(0,0,0,0.2);
}
```

### 2. Scale
```css
.btn-scale {
  transition: transform 0.3s ease;
}

.btn-scale:hover {
  transform: scale(1.05);
}

.btn-scale:active {
  transform: scale(0.98);
}
```

### 3. Ripple Effect
```css
.btn-ripple {
  position: relative;
  overflow: hidden;
}

.btn-ripple::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  width: 0;
  height: 0;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.3);
  transform: translate(-50%, -50%);
  transition: width 0.6s, height 0.6s;
}

.btn-ripple:hover::before {
  width: 300px;
  height: 300px;
}
```

### 4. Gradient Slide
```css
.btn-gradient {
  background: linear-gradient(90deg, #f093fb 0%, #f5576c 100%);
  background-size: 200% 100%;
  transition: background-position 0.5s ease;
}

.btn-gradient:hover {
  background-position: 100% 0;
}
```

### 5. Border Grow
```css
.btn-border {
  position: relative;
  background: transparent;
  border: 3px solid #667eea;
}

.btn-border::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 0;
  height: 100%;
  background: #667eea;
  transition: width 0.3s ease;
  z-index: -1;
}

.btn-border:hover::before {
  width: 100%;
}
```

### 6. Shine Effect
```css
.btn-shine {
  position: relative;
  overflow: hidden;
}

.btn-shine::after {
  content: '';
  position: absolute;
  top: -50%;
  left: -100%;
  width: 50%;
  height: 200%;
  background: linear-gradient(
    90deg,
    transparent,
    rgba(255,255,255,0.3),
    transparent
  );
  transform: rotate(30deg);
  transition: left 0.5s ease;
}

.btn-shine:hover::after {
  left: 200%;
}
```

### 7. Bounce
```css
@keyframes btnBounce {
  0%, 100% {
    transform: translateY(0);
  }
  25% {
    transform: translateY(-10px);
  }
  50% {
    transform: translateY(0);
  }
  75% {
    transform: translateY(-5px);
  }
}

.btn-bounce:hover {
  animation: btnBounce 0.6s ease;
}
```

### 8. Neon Glow
```css
.btn-neon {
  background: #1a1a1a;
  color: #00ff88;
  border: 2px solid #00ff88;
  box-shadow: 0 0 5px #00ff88;
  transition: box-shadow 0.3s ease;
}

.btn-neon:hover {
  box-shadow: 
    0 0 10px #00ff88,
    0 0 20px #00ff88,
    0 0 30px #00ff88,
    inset 0 0 10px #00ff88;
}
```

## Técnicas Comunes

### Pseudo-elementos
```css
.btn::before,
.btn::after {
  content: '';
  position: absolute;
  /* Estilos */
}
```

### Overflow Hidden
```css
.btn {
  position: relative;
  overflow: hidden; /* Contiene efectos */
}
```

### Z-index para Capas
```css
.btn::before {
  z-index: -1; /* Detrás del texto */
}
```

## Estados Importantes

```css
.btn {
  /* Estado normal */
  transition: all 0.3s ease;
}

.btn:hover {
  /* Hover */
}

.btn:active {
  /* Click */
}

.btn:focus {
  /* Foco (accesibilidad) */
  outline: 2px solid #667eea;
  outline-offset: 2px;
}

.btn:disabled {
  /* Deshabilitado */
  opacity: 0.5;
  cursor: not-allowed;
}
```

## Mejores Prácticas

1. **Duración**: 0.2s - 0.4s
2. **Cursor**: Siempre `cursor: pointer`
3. **Estados**: Incluir :hover, :active, :focus
4. **Contraste**: Mantener legibilidad
5. **Móvil**: Considerar que no hay hover
6. **Accesibilidad**: Estados de foco visibles

## Accesibilidad

```css
/* Foco visible */
.btn:focus {
  outline: 2px solid #667eea;
  outline-offset: 2px;
}

/* Respeta preferencias de movimiento */
@media (prefers-reduced-motion: reduce) {
  .btn {
    transition: none !important;
    animation: none !important;
  }
}
```

## Recursos

- [Button Hover Effects](https://freefrontend.com/css-button-hover-effects/)
- [Hover.css](https://ianlunn.github.io/Hover/)
- [CSS Buttons](https://cssbuttons.io/)
