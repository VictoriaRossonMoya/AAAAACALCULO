# 📚 RESUMEN COMPLETO - CÁLCULO MULTIVARIABLE

## 1. DIFERENCIABILIDAD Y CONTINUIDAD

### Continuidad:
```latex
\lim_{(x,y)\to(x_0,y_0)} f(x,y) = f(x_0,y_0)
```

### Derivadas parciales:
```latex
f_x(x_0,y_0) = \lim_{h\to 0} \frac{f(x_0+h,y_0) - f(x_0,y_0)}{h}
```

### Diferenciabilidad:
```latex
\lim_{(x,y)\to(x_0,y_0)} \frac{f(x,y) - f(x_0,y_0) - f_x\Delta x - f_y\Delta y}{\sqrt{(\Delta x)^2 + (\Delta y)^2}} = 0
```

## 2. DERIVADAS DIRECCIONALES

### Definición:
```latex
D_{\hat{u}}f(P) = \lim_{t\to 0} \frac{f(P + t\hat{u}) - f(P)}{t}
```

### Relación con gradiente:
```latex
D_{\hat{u}}f(P) = \nabla f(P) \cdot \hat{u}
```

### Gradiente:
```latex
\nabla f = \left(\frac{\partial f}{\partial x}, \frac{\partial f}{\partial y}\right)
```

## 3. PLANO TANGENTE

### Para superficie z = f(x,y):
```latex
z - z_0 = f_x(x_0,y_0)(x - x_0) + f_y(x_0,y_0)(y - y_0)
```

**Vector normal:** `(f_x, f_y, -1)`

### Para superficie implícita F(x,y,z) = 0:
```latex
F_x(x-x_0) + F_y(y-y_0) + F_z(z-z_0) = 0
```

## 4. MULTIPLICADORES DE LAGRANGE

### Sistema:
```latex
\nabla f = \lambda \nabla g
```
```latex
g(x,y) = 0
```

### Criterio de clasificación:
- Encontrar TODOS los puntos críticos
- Evaluar f en cada punto
- Comparar valores: mayor = máximo, menor = mínimo

## 5. REGLA DE LA CADENA

### Para f(x(t), y(t)):
```latex
\frac{df}{dt} = \frac{\partial f}{\partial x} \cdot \frac{dx}{dt} + \frac{\partial f}{\partial y} \cdot \frac{dy}{dt}
```

## 6. PUNTOS CRÍTICOS

### Condición:
```latex
f_x = 0 \quad \text{y} \quad f_y = 0
```

### Matriz Hessiana:
```latex
H = \begin{pmatrix}
f_{xx} & f_{xy} \\
f_{yx} & f_{yy}
\end{pmatrix}
```

### Criterio de clasificación:
- **Mínimo local:** `H > 0 y f_xx > 0`
- **Máximo local:** `H > 0 y f_xx < 0`  
- **Punto silla:** `H < 0`
- **Criterio no decide:** `H = 0`

## 7. LÍMITES - ESTRATEGIAS

### Trayectorias para analizar existencia:
```latex
y = mx
```
```latex
y = kx^2
```
```latex
x = r\cos\theta, \quad y = r\sin\theta
```

## 8. FÓRMULAS DE DERIVADAS

### Regla del cociente:
```latex
\left(\frac{u}{v}\right)' = \frac{u'v - uv'}{v^2}
```

### Regla del producto:
```latex
(uv)' = u'v + uv'
```

### Derivadas comunes:
```latex
\frac{d}{dx}(\cos u) = -u'\sin u
```
```latex
\frac{d}{dx}(\ln u) = \frac{u'}{u}
```
```latex
\frac{d}{dx}(\arctan u) = \frac{u'}{1 + u^2}
```

---

## ⚡ CRITERIOS IMPORTANTES

### ✅ Para demostrar NO diferenciabilidad:
- Mostrar que el límite de diferenciabilidad ≠ 0
- Encontrar dos trayectorias con límites diferentes

### ✅ Para clasificar extremos con Lagrange:
- Evaluar f en TODOS los puntos críticos
- El mayor valor es el máximo absoluto
- El menor valor es el mínimo absoluto

### ✅ Para derivadas direccionales:
- Si f es diferenciable: `D_ûf = ∇f • û`
- Si f NO es diferenciable: usar definición por límite

### ✅ Para puntos silla:
- Buscar curvas donde f tome valores positivos y negativos
- Ejemplo: probar `y = ax^2` para diferentes valores de a

---

## 🎯 RESUMEN EJERCICIO 1

### Análisis de diferenciabilidad:
1. Verificar continuidad
2. Calcular derivadas parciales  
3. Analizar límite de diferenciabilidad
4. Concluir según resultados

### Derivada direccional vs gradiente:
- Si `∇f(0,0) = (0,0)` y `D_ûf(0,0) = 0` para todo û
- Entonces SÍ se cumple `D_ûf = ∇f • û`

---

**✨ Creado con DeepSeek - Para Éxito en tu Evaluación ✨**