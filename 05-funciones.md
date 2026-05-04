# 🔨 SESIÓN 5: FUNCIONES

> Aprenderás a crear código reutilizable usando funciones, parámetros y valores de retorno.

---

## Capítulo 10: Introducción a Funciones

### 💡 ¿Qué es una función?

Una función es un **bloque de código reutilizable** que realiza una tarea específica.

### 📖 Analogía:

Es como una **receta de cocina**. Una vez que la tienes escrita, puedes usarla muchas veces.

### ❌ Sin funciones (código repetido):

```javascript
console.log("Hola Ana")
console.log("Hola Luis")
console.log("Hola Carlos")
// ❌ repetir el mismo código 3 veces
```

### ✅ Con funciones (código limpio):

```javascript
function saludar(nombre) {
  console.log("Hola " + nombre)
}

saludar("Ana")
saludar("Luis")
saludar("Carlos")
// ✅ escribir una sola vez, usar 3 veces
```

---

### 🔧 Crear y usar funciones

#### Paso 1: Declarar

```javascript
function saludar() {
  console.log("Hola mundo")
}
```

#### Paso 2: Llamar (ejecutar)

```javascript
saludar()  // "Hola mundo" se imprime
```

---

### 📝 Funciones con parámetros

Los parámetros son como **"ingredientes"** que la función necesita:

```javascript
function saludarPersona(nombre) {
  console.log("Hola " + nombre)
}

saludarPersona("Ana")   // "Hola Ana"
saludarPersona("Luis")  // "Hola Luis"
```

#### Múltiples parámetros:

```javascript
function sumar(a, b) {
  const resultado = a + b
  console.log(resultado)
}

sumar(5, 3)    // 8
sumar(10, 7)   // 17
```

#### 🎯 Estructura:

```javascript
function nombreFuncion(parámetro1, parámetro2) {
  // código aquí
}

nombreFuncion(valor1, valor2)
```

---

### 🎁 return (devolver valores)

La función **devuelve un valor** que puedes usar después:

```javascript
function sumar(a, b) {
  return a + b
}

let resultado = sumar(5, 3)
console.log(resultado)  // 8

// Puedo usar directamente
console.log(sumar(10, 7))  // 17
```

#### 🌍 Ejemplo del mundo real: Calcular precio con IVA

```javascript
function calcularPrecioConIva(precio) {
  const iva = precio * 0.19
  return precio + iva
}

let precioFinal = calcularPrecioConIva(100000)
console.log(precioFinal)  // 119000

// Otra forma
console.log(calcularPrecioConIva(50000))  // 59500
```

#### ⚠️ Importante:

- Cuando hay `return`, la función **se detiene inmediatamente**
- Todo código después del `return` **NO se ejecuta**

```javascript
function ejemplo() {
  return 5
  console.log("Esto no se ejecuta")  // ❌ NUNCA se ejecuta
}
```

---

### 🎭 Los 3 tipos de funciones

#### 1️⃣ Declaración de función (tradicional)

```javascript
function saludar() {
  console.log("Hola")
}
saludar()

// ✅ Puede usarse ANTES de declarar (hoisting)
saludar()
function saludar() {
  console.log("Hola")
}
```

#### 2️⃣ Expresión de función

```javascript
const despedir = function() {
  console.log("Chao")
}
despedir()

// ❌ NO puede usarse antes (no tiene hoisting)
```

#### 3️⃣ Arrow function (moderna, recomendada) ⭐

```javascript
// Forma simple: parámetro y una línea
const duplicar = n => n * 2
console.log(duplicar(5))  // 10

// Forma con más líneas
const dividir = (a, b) => {
  if (b === 0) return "Error"
  return a / b
}

// Sin parámetros
const saludar = () => console.log("Hola")
saludar()
```

---

### ⚡ Valores por defecto en parámetros

Si no pasas un valor, usa el valor por defecto:

```javascript
function saludar(nombre = "invitado") {
  console.log(`Hola ${nombre}`)
}

saludar("Ana")      // "Hola Ana"
saludar()           // "Hola invitado"
```

#### Ejemplo práctico:

```javascript
function comprar(cantidad = 1, artículo = "cosas") {
  console.log(`Compré ${cantidad} ${artículo}`)
}

comprar(5, "manzanas")  // "Compré 5 manzanas"
comprar(3)              // "Compré 3 cosas"
comprar()               // "Compré 1 cosas"
```

---

### 📌 Arrow functions - Formas diferentes

```javascript
// CON un parámetro: paréntesis opcionali
const doble = n => n * 2
const doble = (n) => n * 2  // ambas son iguales

// SIN parámetros: paréntesis obligatorios
const hola = () => "Hola"

// MÚLTIPLES parámetros
const sumar = (a, b) => a + b

// MÚLTIPLES líneas: llaves y return
const calcular = (a, b) => {
  const suma = a + b
  return suma * 2
}
```

---

### 🚨 Diferencia clave: `this` en funciones

#### Función normal: `this` = el objeto

```javascript
const persona = {
  nombre: "Ana",
  saludarNormal: function() {
    console.log(this.nombre)  // "Ana" ✅
  }
}
persona.saludarNormal()
```

#### Arrow function: `this` = global (NO funciona aquí)

```javascript
const persona = {
  nombre: "Ana",
  saludarArrow: () => {
    console.log(this.nombre)  // undefined ❌
  }
}
persona.saludarArrow()
```

### 🎯 Regla práctica:

- **Usa `function` normal** para métodos en objetos
- **Usa arrow function `=>`** para todo lo demás

```javascript
// ✅ Correcto
const usuario = {
  nombre: "Luis",
  cambiarNombre: function(nuevoNombre) {
    this.nombre = nuevoNombre
  }
}

// ✅ Correcto (array methods)
const numeros = [1, 2, 3]
const duplicados = numeros.map(n => n * 2)
```

---

## 🎓 Lo que aprendiste en esta sesión

✅ Qué es una función y por qué usarlas  
✅ Parámetros y valores de retorno  
✅ Los 3 tipos de funciones  
✅ Arrow functions  
✅ Valores por defecto  
✅ Cuándo usar `this` correctamente  

---

## 🚀 Próximo paso

[➡️ SESIÓN 6: Objetos Avanzados y Clases](./06-clases.md)

**En la próxima sesión aprenderás programación orientada a objetos con clases.**
