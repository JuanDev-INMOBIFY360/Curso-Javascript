# 🎛️ SESIÓN 3: ESTRUCTURAS DE CONTROL

> Aprenderás a tomar decisiones con condicionales y a repetir código con bucles.

---

## Capítulo 6: Condicionales (if/else) 🚦

### 💡 ¿Qué es un condicional?

Un condicional **toma una decisión** basada en una condición. "Si pasa esto, haz aquello."

### 🌍 Ejemplo cotidiano:

```
Si está lloviendo
  → Lleva paraguas
Si no, está soleado
  → Lleva gafas de sol
```

---

### 🔧 if (si)

```javascript
if (condicion) {
  // código que se ejecuta SI la condición es true
}
```

#### Ejemplo:

```javascript
let edad = 18
if (edad >= 18) {
  console.log("Puedes entrar al cine de mayores")
}

let dinero = 5
if (dinero > 10) {
  console.log("Puedes comprar algo")  // ❌ No se ejecuta
}
```

---

### 🔄 if/else (si/si no)

```javascript
if (condicion) {
  // Se ejecuta si es true
} else {
  // Se ejecuta si es false
}
```

#### Ejemplo:

```javascript
let edad = 15
if (edad >= 18) {
  console.log("Eres mayor de edad")
} else {
  console.log("Aún no eres mayor de edad")  // ✅ Se imprime
}
```

---

### 🎭 else if (si no, pero si otra cosa)

Para **múltiples condiciones**:

```javascript
if (condicion1) {
  // Si condición 1 es true
} else if (condicion2) {
  // Si condición 1 es false PERO condición 2 es true
} else if (condicion3) {
  // Si ambas son false PERO condición 3 es true
} else {
  // Si todas son false
}
```

#### Ejemplo del mundo real:

```javascript
let edad = 25

if (edad < 13) {
  console.log("Eres un niño")
} else if (edad < 18) {
  console.log("Eres un adolescente")
} else if (edad < 65) {
  console.log("Eres un adulto")
} else {
  console.log("Eres un adulto mayor")  // ✅ Se imprime
}
```

---

### 📊 Operadores de comparación

| Operador | Significado | Ejemplo |
|----------|--|--|
| `===` | Igual (SIEMPRE usa este) | `5 === 5` → true |
| `!==` | No igual | `5 !== 3` → true |
| `>` | Mayor que | `10 > 5` → true |
| `<` | Menor que | `3 < 8` → true |
| `>=` | Mayor o igual | `5 >= 5` → true |
| `<=` | Menor o igual | `3 <= 10` → true |

#### ⚠️ IMPORTANTE:

```javascript
// ❌ NUNCA hagas esto:
if (edad == 18) { }  // Puede causar errores de coerción

// ✅ SIEMPRE haz esto:
if (edad === 18) { }  // Seguro y predecible
```

---

### 🔗 Operadores lógicos (&&, ||, !)

#### &&  (AND - Y)

Se ejecuta solo si **AMBAS** condiciones son true:

```javascript
let edad = 20
let tieneLicencia = true

if (edad >= 18 && tieneLicencia) {
  console.log("Puedes conducir")  // ✅ Se ejecuta
}

if (edad >= 18 && false) {
  console.log("Esto NO se ejecuta")  // ❌ Falta licencia
}
```

#### || (OR - O)

Se ejecuta si **CUALQUIERA** de las condiciones es true:

```javascript
let esFinDeSemana = true
let esVacaciones = false

if (esFinDeSemana || esVacaciones) {
  console.log("¡No hay que trabajar!")  // ✅ Se ejecuta
}
```

#### ! (NOT - NO)

Niega (invierte) una condición:

```javascript
let lluvia = false

if (!lluvia) {
  console.log("No llueve, es un buen día")  // ✅ Se ejecuta
}
```

---

### 🔄 Combinando condiciones:

```javascript
let edad = 25
let tieneLicencia = true
let tieneCoche = true

if (edad >= 18 && tieneLicencia && tieneCoche) {
  console.log("Puedes conducir")  // ✅ Se ejecuta
}

if (edad < 18 || !tieneLicencia || !tieneCoche) {
  console.log("Algo falta")  // ❌ No se ejecuta
}
```

---

### 🎮 Operador ternario (una línea)

Resuelve una condición en UNA línea:

```javascript
// Forma normal:
let resultado
if (edad >= 18) {
  resultado = "Adulto"
} else {
  resultado = "Menor"
}

// Forma ternaria (más corta):
let resultado = edad >= 18 ? "Adulto" : "Menor"
console.log(resultado)
```

#### Estructura:

```javascript
condicion ? valorSiTrue : valorSiFalse
```

#### Ejemplos:

```javascript
let edad = 20
let acceso = edad >= 18 ? "permitido" : "denegado"

let numero = 5
let parOImpar = numero % 2 === 0 ? "par" : "impar"

let dinero = 50
let puedeComprar = dinero >= 100 ? "sí" : "no"
```

---

## Capítulo 7: Bucles (Loops) 🔁

### 💡 ¿Qué es un bucle?

Un bucle **repite código** varias veces.

### 🌍 Ejemplo cotidiano:

```
Mientras haya platos:
  → Lava un plato
  → Guarda el plato
```

---

### 🔧 for (bucle tradicional)

Repite un código un **número específico de veces**:

```javascript
for (let i = 0; i < 3; i++) {
  console.log(i)
}
// Resultado: 0, 1, 2
```

#### Estructura:

```javascript
for (inicialización; condición; incremento) {
  // código que se repite
}
```

- **inicialización**: `let i = 0` (variable de contador)
- **condición**: `i < 3` (mientras sea true, continúa)
- **incremento**: `i++` (aumenta el contador)

#### Ejemplos:

```javascript
// Contar de 1 a 5
for (let i = 1; i <= 5; i++) {
  console.log(i)
}

// Contar de 10 a 1
for (let i = 10; i >= 1; i--) {
  console.log(i)
}

// Tabla de multiplicar del 5
for (let i = 1; i <= 10; i++) {
  console.log(`5 × ${i} = ${5 * i}`)
}
```

---

### 🔄 while (mientras)

Repite mientras la **condición sea verdadera**:

```javascript
let contador = 0
while (contador < 3) {
  console.log(contador)  // 0, 1, 2
  contador++
}
```

#### Ejemplo del mundo real:

```javascript
let intentos = 0
let contraseñaCorrecta = "1234"
let contraseña = ""

while (contraseña !== contraseñaCorrecta && intentos < 3) {
  contraseña = prompt("Ingresa la contraseña:")
  intentos++
}

if (contraseña === contraseñaCorrecta) {
  console.log("Acceso permitido")
} else {
  console.log("Intentos agotados")
}
```

---

### ⚡ do...while (repite al menos una vez)

La diferencia es que **siempre se ejecuta al menos una vez**, aunque la condición sea falsa:

```javascript
let numero = 0

do {
  console.log(numero)
  numero++
} while (numero < 3)
```

```javascript
// Ejemplo: menú de usuarios
let opcion = ""
do {
  opcion = prompt("Elige: 1, 2 o 3")
} while (opcion !== "1" && opcion !== "2" && opcion !== "3")
```

---

### 🚫 break (salir del bucle)

Sale del bucle **inmediatamente**:

```javascript
for (let i = 1; i <= 10; i++) {
  if (i === 5) {
    break  // Sale del bucle cuando i es 5
  }
  console.log(i)  // Imprime: 1, 2, 3, 4
}
```

---

### ⏭️ continue (ir al siguiente)

**Salta** la iteración actual y va a la siguiente:

```javascript
for (let i = 1; i <= 5; i++) {
  if (i === 3) {
    continue  // Salta cuando i es 3
  }
  console.log(i)  // Imprime: 1, 2, 4, 5
}
```

---

### 🎓 Comparación de bucles

| Tipo | Cuándo usar | Ejemplo |
|------|---|---|
| `for` | Sabes cuántas veces repetir | Contar de 1 a 100 |
| `while` | No sabes cuándo parar | Hasta que el usuario ingrese lo correcto |
| `do...while` | Debe ejecutarse al menos una vez | Menú interactivo |

---

## 🎓 Lo que aprendiste en esta sesión

✅ Condicionales (if/else/else if)  
✅ Operadores de comparación  
✅ Operadores lógicos (&&, ||, !)  
✅ Bucles (for, while, do...while)  
✅ break y continue  

---

## 🚀 Próximo paso

[➡️ SESIÓN 4: Datos Avanzados](./04-datos-avanzados.md)

**En la próxima sesión aprenderás sobre arrays y objetos.**
