# 📦 SESIÓN 4: DATOS AVANZADOS

> Aprenderás a trabajar con arrays (listas) y objetos (estructuras de datos complejas).

---

## Capítulo 8: Arrays (Listas) 📋

### 💡 ¿Qué es un array?

Un array es una **lista ordenada de elementos**. Puedes guardar múltiples valores en una sola variable.

### 🏠 Analogía:

Es como una **lista de supermercado** donde cada elemento tiene una posición.

```
Posición 0: Manzanas
Posición 1: Bananas
Posición 2: Naranjas
```

---

### 🔧 Crear y acceder a arrays

```javascript
// Crear un array
const frutas = ["manzana", "banana", "naranja"]

// Acceder a un elemento (empieza en 0) ⚠️
console.log(frutas[0])   // "manzana"
console.log(frutas[1])   // "banana"
console.log(frutas[2])   // "naranja"

// Saber cuántos elementos tiene
console.log(frutas.length)  // 3

// Acceder al último elemento
console.log(frutas[frutas.length - 1])  // "naranja"
```

#### 🚨 Recuerda:

- Los arrays **comienzan en 0**, no en 1
- El primer elemento está en `[0]`
- El último está en `[array.length - 1]`

---

### ✏️ Operaciones básicas con arrays

```javascript
const numeros = [10, 20, 30]

// Agregar al FINAL
numeros.push(40)          // [10, 20, 30, 40]

// Eliminar el ÚLTIMO
numeros.pop()             // [10, 20, 30]

// Agregar al INICIO
numeros.unshift(5)        // [5, 10, 20, 30]

// Eliminar el PRIMERO
numeros.shift()           // [10, 20, 30]

// Modificar un elemento específico
numeros[0] = 99           // [99, 20, 30]

// Encontrar el índice de un elemento
console.log(numeros.indexOf(20))  // 1

// Verificar si existe un elemento
console.log(numeros.includes(30))  // true
```

#### 📊 Visualización:

```javascript
const array = ["a", "b", "c"]

// Cambios:
array.push("d")           // ["a", "b", "c", "d"]
array.pop()               // ["a", "b", "c"]
array.shift()             // ["b", "c"]
array.unshift("x")        // ["x", "b", "c"]
```

---

### 🔁 Recorrer arrays

#### Forma 1: for (tradicional)

```javascript
const colores = ["rojo", "verde", "azul"]

for (let i = 0; i < colores.length; i++) {
  console.log(`${i}: ${colores[i]}`)
}
// Resultado:
// 0: rojo
// 1: verde
// 2: azul
```

#### Forma 2: for...of (moderno) ✅

```javascript
for (let color of colores) {
  console.log(color)
}
// Resultado: rojo, verde, azul
```

#### Forma 3: forEach (funcional)

```javascript
colores.forEach((color, indice) => {
  console.log(`${indice}: ${color}`)
})
```

---

### 🛠️ Métodos poderosos de arrays

#### map() - Transformar cada elemento

```javascript
const numeros = [1, 2, 3]

// Duplicar cada número
const duplicados = numeros.map(n => n * 2)
console.log(duplicados)  // [2, 4, 6]

// Original NO cambia
console.log(numeros)     // [1, 2, 3]

// Convertir nombres a mayúsculas
const nombres = ["ana", "luis", "carlos"]
const mayusculas = nombres.map(n => n.toUpperCase())
console.log(mayusculas)  // ["ANA", "LUIS", "CARLOS"]
```

#### filter() - Filtrar elementos

```javascript
const numeros = [1, 2, 3, 4, 5]

// Solo los mayores que 2
const mayores = numeros.filter(n => n > 2)
console.log(mayores)     // [3, 4, 5]

// Solo los pares
const pares = numeros.filter(n => n % 2 === 0)
console.log(pares)       // [2, 4]

// Filtrar objetos
const personas = [
  { nombre: "Ana", edad: 25 },
  { nombre: "Luis", edad: 15 },
  { nombre: "Carlos", edad: 30 }
]
const mayoresDeEdad = personas.filter(p => p.edad >= 18)
```

#### reduce() - Reducir a un valor

```javascript
const numeros = [1, 2, 3, 4]

// Sumar todos
const suma = numeros.reduce((acumulador, numero) => {
  return acumulador + numero
}, 0)  // 0 es el valor inicial
console.log(suma)  // 10

// Multiplicar todos
const producto = numeros.reduce((acc, n) => acc * n, 1)
console.log(producto)  // 24
```

#### find() - Encontrar un elemento

```javascript
const numeros = [10, 20, 30, 40]

// Encontrar el primero mayor que 25
const encontrado = numeros.find(n => n > 25)
console.log(encontrado)  // 30

// Encontrar persona por nombre
const personas = [
  { id: 1, nombre: "Ana" },
  { id: 2, nombre: "Luis" }
]
const luis = personas.find(p => p.nombre === "Luis")
console.log(luis.id)  // 2
```

#### includes() - ¿Existe?

```javascript
const numeros = [1, 2, 3]

console.log(numeros.includes(2))   // true
console.log(numeros.includes(99))  // false

const frutas = ["manzana", "banana"]
console.log(frutas.includes("manzana"))  // true
```

---

## Capítulo 9: Objetos 🏢

### 💡 ¿Qué es un objeto?

Un objeto agrupa **propiedades relacionadas** en una estructura.

### 📋 Analogía:

Es como una **ficha de datos** de una persona.

```
Nombre: Ana
Edad: 25
Ciudad: Bogotá
```

---

### 🔧 Crear y acceder a objetos

```javascript
// Crear un objeto
const persona = {
  nombre: "Ana",
  edad: 25,
  ciudad: "Bogotá"
}

// Acceder a propiedades (dos formas)
console.log(persona.nombre)       // "Ana" (punto)
console.log(persona["edad"])      // 25 (corchetes)

// Modificar propiedades
persona.edad = 26

// Agregar nueva propiedad
persona.profesion = "Ingeniera"

// Eliminar propiedad
delete persona.ciudad
```

---

### 🔨 Métodos en objetos (funciones)

Un método es una **función dentro de un objeto**.

```javascript
const calculadora = {
  valor: 0,
  sumar: function(cantidad) {
    this.valor += cantidad
  },
  restar(cantidad) {  // forma abreviada
    this.valor -= cantidad
  }
}

calculadora.sumar(10)
console.log(calculadora.valor)    // 10

calculadora.restar(3)
console.log(calculadora.valor)    // 7
```

#### 🎯 `this` significa:

"la propiedad del **objeto actual**"

```javascript
const perro = {
  nombre: "Rex",
  sonido: "guau",
  hacer_sonido() {
    console.log(`${this.nombre} dice ${this.sonido}`)
  }
}

perro.hacer_sonido()  // "Rex dice guau"
```

---

### 📂 Destructuración de objetos

Extraer propiedades **más fácilmente**:

```javascript
const usuario = {
  nombre: "Luis",
  edad: 30,
  ciudad: "Medellín"
}

// ❌ Forma antigua (mucho código)
let nombre = usuario.nombre
let edad = usuario.edad

// ✅ Forma moderna (destructuración)
const { nombre, edad } = usuario
console.log(nombre)    // "Luis"
console.log(edad)      // 30

// Renombrar variables
const { nombre: userName, ciudad: city } = usuario
console.log(userName)  // "Luis"

// Valores por defecto
const { telefono = "No tiene", email = "Sin email" } = usuario
console.log(telefono)  // "No tiene"
```

---

### 📌 Spread operator (...) - Copiar y combinar

```javascript
// Copiar un objeto (no modifica el original)
const original = { a: 1, b: 2 }
const copia = { ...original }
copia.a = 99
console.log(original.a)  // 1 (no cambió ✅)

// Combinar objetos
const objeto1 = { a: 1, b: 2 }
const objeto2 = { c: 3, d: 4 }
const combinado = { ...objeto1, ...objeto2 }
console.log(combinado)   // { a:1, b:2, c:3, d:4 }

// También funciona con arrays
const array1 = [1, 2]
const array2 = [3, 4]
const arrayCombinado = [...array1, ...array2]
console.log(arrayCombinado)  // [1, 2, 3, 4]
```

---

### 🔍 Recorrer objetos

```javascript
const persona = {
  nombre: "Ana",
  edad: 25,
  ciudad: "Bogotá"
}

// Opción 1: for...in
for (let propiedad in persona) {
  console.log(`${propiedad}: ${persona[propiedad]}`)
}

// Opción 2: Object.keys()
Object.keys(persona).forEach(key => {
  console.log(`${key}: ${persona[key]}`)
})

// Opción 3: Object.entries()
Object.entries(persona).forEach(([key, value]) => {
  console.log(`${key}: ${value}`)
})
```

---

### 🎭 Comparación: Array vs Objeto

| Array | Objeto |
|-------|--------|
| Tiene **índices** (0, 1, 2) | Tiene **nombres** de propiedades |
| `array[0]` | `objeto.propiedad` |
| Para listas de datos | Para estructura de datos |

---

## 🎓 Lo que aprendiste en esta sesión

✅ Qué son arrays y cómo usarlos  
✅ Métodos útiles: push, pop, map, filter, reduce, find  
✅ Qué son objetos y cómo crearlos  
✅ Métodos dentro de objetos  
✅ Destructuración y spread operator  

---

## 🚀 Próximo paso

[➡️ SESIÓN 5: Funciones](./05-funciones.md)

**En la próxima sesión aprenderás a crear funciones reutilizables.**
