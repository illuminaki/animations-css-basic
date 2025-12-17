# Loaders y Spinners - Guía Completa

## Importancia

Los loaders proporcionan retroalimentación visual durante procesos de carga, reduciendo la percepción del tiempo de espera.

## Tipos de Loaders

### 1. Spinners Circulares

#### Spinner Básico
```css
.spinner {
  width: 50px;
  height: 50px;
  border: 5px solid #f3f3f3;
  border-top: 5px solid #667eea;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
```

#### Dual Ring
```css
.dual-ring {
  width: 50px;
  height: 50px;
  border: 5px solid #f3f3f3;
  border-top: 5px solid #667eea;
  border-bottom: 5px solid #764ba2;
  border-radius: 50%;
  animation: spin 1.2s linear infinite;
}
```

#### Gradient Spinner
```css
.gradient-spinner {
  width: 50px;
  height: 50px;
  border-radius: 50%;
  background: conic-gradient(
    from 0deg,
    transparent,
    #667eea,
    #764ba2,
    transparent
  );
  animation: spin 1s linear infinite;
}

.gradient-spinner::before {
  content: '';
  position: absolute;
  width: 40px;
  height: 40px;
  background: white;
  border-radius: 50%;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}
```

### 2. Dots (Puntos)

#### Bouncing Dots
```css
@keyframes bounce-loader {
  0%, 80%, 100% {
    transform: scale(0);
  }
  40% {
    transform: scale(1);
  }
}

.loader-dots {
  display: flex;
  gap: 10px;
}

.loader-dots div {
  width: 15px;
  height: 15px;
  background: #667eea;
  border-radius: 50%;
  animation: bounce-loader 1.4s infinite ease-in-out both;
}

.loader-dots div:nth-child(1) {
  animation-delay: -0.32s;
}

.loader-dots div:nth-child(2) {
  animation-delay: -0.16s;
}
```

#### Pulse Ring
```css
@keyframes pulse-ring {
  0% {
    transform: scale(0.8);
    opacity: 1;
  }
  100% {
    transform: scale(1.5);
    opacity: 0;
  }
}

.pulse {
  width: 50px;
  height: 50px;
  position: relative;
}

.pulse::before,
.pulse::after {
  content: '';
  position: absolute;
  width: 100%;
  height: 100%;
  border: 3px solid #667eea;
  border-radius: 50%;
  animation: pulse-ring 1.5s ease-out infinite;
}

.pulse::after {
  animation-delay: 0.75s;
}
```

### 3. Progress Bars

#### Indeterminate Progress
```css
@keyframes bar-progress {
  0% {
    transform: translateX(-100%);
  }
  100% {
    transform: translateX(400%);
  }
}

.progress-bar {
  width: 200px;
  height: 6px;
  background: #f3f3f3;
  border-radius: 3px;
  overflow: hidden;
}

.progress-bar::after {
  content: '';
  position: absolute;
  width: 25%;
  height: 100%;
  background: linear-gradient(90deg, #667eea, #764ba2);
  animation: bar-progress 1.5s ease-in-out infinite;
}
```

#### Determinate Progress
```css
.progress {
  width: 100%;
  height: 8px;
  background: #f3f3f3;
  border-radius: 4px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, #667eea, #764ba2);
  width: var(--progress, 0%);
  transition: width 0.3s ease;
}
```

### 4. Skeleton Screens

```css
@keyframes skeleton-loading {
  0% {
    background-position: -200% 0;
  }
  100% {
    background-position: 200% 0;
  }
}

.skeleton {
  background: linear-gradient(
    90deg,
    #f0f0f0 25%,
    #e0e0e0 50%,
    #f0f0f0 75%
  );
  background-size: 200% 100%;
  animation: skeleton-loading 1.5s infinite;
  border-radius: 8px;
}

/* Variantes */
.skeleton-text {
  width: 100%;
  height: 16px;
}

.skeleton-title {
  width: 60%;
  height: 24px;
}

.skeleton-avatar {
  width: 50px;
  height: 50px;
  border-radius: 50%;
}
```

### 5. Animated Bars

```css
@keyframes barHeight {
  0%, 100% {
    height: 10px;
  }
  50% {
    height: 50px;
  }
}

.bars {
  display: flex;
  gap: 5px;
  align-items: flex-end;
  height: 50px;
}

.bars div {
  width: 8px;
  background: #667eea;
  border-radius: 4px;
  animation: barHeight 1s ease-in-out infinite;
}

.bars div:nth-child(1) {
  animation-delay: 0s;
}

.bars div:nth-child(2) {
  animation-delay: 0.1s;
}

.bars div:nth-child(3) {
  animation-delay: 0.2s;
}
```

## Cuándo Usar Cada Tipo

| Tipo | Uso | Duración Típica |
|------|-----|-----------------|
| Spinner | Carga general | Indeterminada |
| Dots | Procesos cortos | < 5 segundos |
| Progress Bar | Progreso conocido | Determinada |
| Skeleton | Carga de contenido | Indeterminada |
| Bars | Audio/datos | Indeterminada |

## Mejores Prácticas

1. **Muestra loaders solo para procesos > 1 segundo**
2. **Usa skeleton screens para mejorar percepción de velocidad**
3. **Mantén animaciones suaves (no distractivas)**
4. **Usa will-change para mejor rendimiento**
5. **Añade mensajes de texto cuando sea apropiado**
6. **Para procesos largos, muestra progreso específico**

## Código Reutilizable

```css
/* Spinner básico reutilizable */
.spinner {
  width: 40px;
  height: 40px;
  border: 4px solid rgba(0,0,0,0.1);
  border-top-color: currentColor;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

/* Uso con color personalizado */
<div class="spinner" style="color: #667eea;"></div>
```

## Accesibilidad

```css
/* Añade aria-label */
<div class="spinner" role="status" aria-label="Cargando...">
  <span class="sr-only">Cargando...</span>
</div>

/* Clase sr-only (screen reader only) */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0,0,0,0);
  white-space: nowrap;
  border-width: 0;
}
```

## Recursos

- [SpinKit](https://tobiasahlin.com/spinkit/) - Colección de spinners
- [CSS Loaders](https://cssloaders.github.io/)
- [Loading.io](https://loading.io/css/) - Generador de loaders
