# 🔄 SESIÓN 9: EVENT LOOP Y MODULARIZACIÓN

> Aprenderás cómo funciona JavaScript internamente y cómo dividir tu código en módulos reutilizables.

---

## Capítulo 21: Cómo funciona JavaScript por dentro 🧠

### 💡 ¿Es JavaScript verdaderamente asíncrono?

No. JavaScript es **single-threaded** (solo puede hacer una cosa a la vez).

**Pero parece que hace varias cosas gracias al Event Loop.**

---

### 🏗️ Componentes clave

| Componente | Qué hace |
|-----------|----------|
| **Call Stack** | Pila de funciones que se están ejecutando |
| **Web APIs** | El navegador maneja (setTimeout, fetch, eventos) |
| **Microtask Queue** | Cola prioritaria (Promises .then()) |
| **Task Queue** | Cola normal (setTimeout, setInterval) |
| **Event Loop** | Vigila el stack y mueve tareas |

---

### 📊 Jerarquía de ejecución (MUY IMPORTANTE)

```
1. Código SÍNCRONO (console.log, loops, if)
           ↓
2. Microtask Queue (Promise.then, .catch, .finally)
           ↓
3. Task Queue (setTimeout, setInterval, eventos)
```

---

### 🎯 Ejemplo clásico de entrevista

```javascript
console.log("1")                                    // Síncrono
setTimeout(() => console.log("2"), 0)               // Task Queue
Promise.resolve().then(() => console.log("3"))     // Microtask Queue
console.log("4")                                    // Síncrono

// ¿Cuál es el orden de salida?
// Salida: 1, 4, 3, 2
```

### 🔍 Explicación paso a paso:

```
PASO 1: Se ejecutan los síncrono
  ✅ Imprime "1"
  ✅ Imprime "4"
  (setTimeout y Promise quedan en cola)

PASO 2: Se vacía la Microtask Queue
  ✅ Imprime "3" (Promise.then)

PASO 3: Se vacía la Task Queue
  ✅ Imprime "2" (setTimeout)

RESULTADO FINAL: 1, 4, 3, 2
```

---

### 📚 Otro ejemplo más complejo

```javascript
console.log("A")

setTimeout(() => {
  console.log("B")
  Promise.resolve().then(() => console.log("C"))
}, 0)

Promise.resolve()
  .then(() => {
    console.log("D")
    setTimeout(() => console.log("E"), 0)
  })
  .then(() => console.log("F"))

console.log("G")

// ¿Cuál es el orden?
// Salida: A, G, D, F, B, C, E
```

### 🔍 Explicación:

```
1. Síncronos: A, G
2. Microtasks: D, F (promesas)
3. Tasks: B (primer setTimeout)
4. Microtasks otra vez: C (promesa dentro de setTimeout)
5. Tasks: E (segundo setTimeout)
```

---

### 💡 Regla de oro:

**Las Promises SIEMPRE se ejecutan antes que setTimeout**, incluso si setTimeout tiene retraso 0.

```javascript
setTimeout(() => console.log("1"), 0)
Promise.resolve().then(() => console.log("2"))

// Salida: 2, 1 (Promise primero)
```

---

## Capítulo 22: Módulos ES6 📦

### 💡 ¿Qué son los módulos?

Son archivos JavaScript que **exportan** código para que otros archivos lo **importen**.

### 📖 Analogía:

Es como cuando necesitas un servicio en otro país: pides el producto, se empaca, se envía y lo recibes.

### 🎯 Ventajas:

- ✅ Código **organizado**
- ✅ Reutilizable
- ✅ Fácil de mantener
- ✅ Evita conflictos de nombres

---

### 📤 Exportación: `export`

#### Forma 1: Exportar múltiples (nombradas)

```javascript
// archivo: matematica.js

export const PI = 3.1416

export function sumar(a, b) {
  return a + b
}

export function restar(a, b) {
  return a - b
}
```

#### Forma 2: Exportación por defecto (una principal)

```javascript
// archivo: multiplicar.js

export default function multiplicar(a, b) {
  return a * b
}

// O también:
// function multiplicar(a, b) { return a * b }
// export default multiplicar
```

---

### 📥 Importación: `import`

#### Importar exportaciones nombradas

```javascript
// archivo: app.js

import { sumar, restar, PI } from './matematica.js'

console.log(sumar(5, 3))     // 8
console.log(restar(10, 4))   // 6
console.log(PI)              // 3.1416
```

#### Importar exportación por defecto

```javascript
// archivo: app.js

import multiplicar from './multiplicar.js'

console.log(multiplicar(4, 5))  // 20
```

#### Importar todo (como alias)

```javascript
// archivo: app.js

import * as matematica from './matematica.js'

console.log(matematica.sumar(2, 3))      // 5
console.log(matematica.PI)               // 3.1416
```

---

### 🔀 Mezclar importaciones

```javascript
import multiplicar, { sumar, PI } from './matematica.js'

// multiplicar es la exportación por defecto
// sumar y PI son exportaciones nombradas
```

---

### 💼 Ejemplo completo: Proyecto de Calculadora

#### Archivo: operaciones.js

```javascript
export function sumar(a, b) {
  return a + b
}

export function restar(a, b) {
  return a - b
}

export function multiplicar(a, b) {
  return a * b
}

export function dividir(a, b) {
  if (b === 0) throw new Error("No se puede dividir por 0")
  return a / b
}
```

#### Archivo: validacion.js

```javascript
export function esNumero(valor) {
  return typeof valor === 'number' && !isNaN(valor)
}

export function validarOperandos(a, b) {
  if (!esNumero(a) || !esNumero(b)) {
    throw new Error("Los operandos deben ser números")
  }
}
```

#### Archivo: app.js (principal)

```javascript
import { sumar, restar, multiplicar, dividir } from './operaciones.js'
import { validarOperandos } from './validacion.js'

function calcular(a, b, operacion) {
  validarOperandos(a, b)
  return operacion(a, b)
}

console.log(calcular(10, 5, sumar))        // 15
console.log(calcular(10, 5, restar))       // 5
console.log(calcular(10, 5, multiplicar))  // 50
console.log(calcular(10, 5, dividir))      // 2
```

---

### 📊 Comparación: Export vs Export Default

| Tipo | Sintaxis | Cantidad | Cuándo usar |
|------|----------|----------|------------|
| **Nombrada** | `export const` | Varias | Funciones útiles del módulo |
| **Default** | `export default` | Una | Función/clase principal |

---

### ⚠️ Cuidado con los imports

```javascript
// ❌ INCORRECTO: olvidó las llaves
import { sumar } from './matematica.js'
import sumar from './matematica.js'  // ← busca export default

// ✅ CORRECTO: export default no necesita llaves
import multiplicar from './multiplicar.js'

// ✅ CORRECTO: export nombrada necesita llaves
import { sumar } from './matematica.js'
```

---

## 📚 GLOSARIO FINAL

| Término | Definición |
|---------|-----------|
| **Variable** | Espacio en memoria para guardar datos |
| **Array** | Lista ordenada de elementos |
| **Objeto** | Colección de propiedades relacionadas |
| **Función** | Bloque de código reutilizable |
| **Clase** | Plantilla para crear objetos |
| **Callback** | Función pasada como argumento |
| **Promise** | Representa un valor futuro |
| **Async/Await** | Forma limpia de trabajar con Promises |
| **Event Loop** | Sistema que ejecuta código asíncrono |
| **Módulo** | Archivo con código exportable |
| **Recursión** | Función que se llama a sí misma |
| **Big O** | Medida de eficiencia algorítmica |
| **API** | Servicio que devuelve datos |
| **Closure** | Función que recuerda el entorno donde fue creada |
| **Scope** | Área donde una variable es accesible |
| **Hoisting** | Elevación de declaraciones al inicio |

---

## 🏆 REGLAS DE ORO PARA PROGRAMAR

### 1️⃣ **Usa `const` por defecto, `let` si cambia, NUNCA `var`**

```javascript
const nombre = "Ana"     // ✅ no cambiarás
let edad = 25            // ✅ si cambiarás
var viejo = "no"         // ❌ NUNCA
```

### 2️⃣ **Usa nombres descriptivos** (el código es para humanos)

```javascript
const p = 100            // ❌ ¿Qué es p?
const precioTotal = 100  // ✅ Claro y obvio
```

### 3️⃣ **Siempre usa `===` y `!==`** (evita coerción)

```javascript
5 == "5"    // true  (¡engañoso!)
5 === "5"   // false (correcto)

5 != "5"    // false
5 !== "5"   // true  (lo que queremos)
```

### 4️⃣ **Mantén las funciones pequeñas** (una tarea por función)

```javascript
// ❌ Función haciendo muchas cosas
function procesarDatos(usuario) {
  // validar
  // guardar BD
  // enviar email
  // log
}

// ✅ Funciones pequeñas y enfocadas
function validarUsuario(usuario) { }
function guardarUsuario(usuario) { }
function notificarUsuario(usuario) { }
```

### 5️⃣ **Comenta el "por qué", no el "qué"** (el qué está claro en el código)

```javascript
// ❌ Mal: comenta lo obvio
const edad = 25
// Incrementar edad en 1
edad++

// ✅ Bien: comenta por qué
// Incrementar edad porque es cumpleaños del usuario
edad++
```

### 6️⃣ **Prueba tu código** (`console.log` es tu mejor amigo)

```javascript
const resultado = sumar(5, 3)
console.log(resultado)  // 8 ✅
```

### 7️⃣ **No te rindas** (todos nos equivocamos)

Incluso los mejores programadores del mundo cometen errores. ¡Es parte del proceso!

---

## 🎯 PRÓXIMOS PASOS DESPUÉS DE ESTE MANUAL

1. **Practica cada sesión** (copia y ejecuta TODOS los ejemplos)
2. **Crea pequeños proyectos** (calculadora, lista de tareas, etc.)
3. **Lee código de otros** (GitHub, StackOverflow)
4. **Resuelve problemas** (LeetCode, HackerRank)
5. **Aprende frameworks** (React, Vue, Angular)
6. **Construye proyectos reales** (web apps, APIs)

---

## 📖 RECURSOS PARA SEGUIR APRENDIENDO

- **MDN Web Docs:** https://developer.mozilla.org/es/
- **JavaScript.info:** https://javascript.info/
- **Documentación oficial:** https://tc39.es/ecma262/
- **FreeCodeCamp:** https://freecodecamp.org/
- **Ejercicios:** https://leetcode.com, https://www.codewars.com

---

## ✨ REFLEXIÓN FINAL

**La programación es como aprender un idioma:**

- Al principio es confuso 😕
- Necesitas practicar todos los días 📚
- Cometer errores es aprender 🎓
- Con el tiempo, fluye naturalmente 🚀

**¡Cada línea de código que escribes te acerca a ser programador profesional!**

---

**Felicidades por completar este manual. ¡Ahora eres capaz de entender y escribir código JavaScript como un verdadero programador! 🎉**

**¡A por tu primer trabajo como desarrollador! 💼**

---

*Manual completado: Mayo 2026*  
*Tiempo total de estudio recomendado: 24-29 horas*  
*Nivel alcanzado: JavaScript Junior*
