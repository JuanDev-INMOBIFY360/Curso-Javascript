# 🔧 SESIÓN 2: CONCEPTOS BÁSICOS

> Aprenderás qué son las variables, los tipos de datos y cómo JavaScript convierte tipos automáticamente.

---

## Capítulo 3: Variables 📦

### 💡 ¿Qué es una variable?

Una variable es como una **caja donde guardas información** para usarla después.

### 🏠 Ejemplo del mundo real:

```javascript
// Una caja llamada "nombre" que guarda "Ana"
let nombre = "Ana"

// Una caja llamada "edad" que guarda 25
let edad = 25
```

### 🎭 Analogía: Piensa en un cajón de la cocina

- El cajón puede tener una **etiqueta** (nombre de la variable)
- Dentro guardas **algo** (el valor)
- Puedes **cambiar** lo que guardas (reasignar)

---

### 🔨 Cómo declarar variables

En JavaScript hay 3 formas de crear variables:

```javascript
// Forma 1: var (antigua, NO la uses) ❌
var viejo = "no usar"

// Forma 2: let (para valores que cambian) ✅
let edad = 25
edad = 26 // ✅ se puede cambiar

// Forma 3: const (para valores fijos) ✅✅
const nombre = "Ana"
nombre = "Luis" // ❌ Error: no se puede cambiar
```

### 🎯 Regla de oro:

1. Usa `const` **SIEMPRE** (porque es más segura)
2. Usa `let` **SOLO** si sabes que el valor va a cambiar
3. **NUNCA** uses `var`

---

### ✍️ Nombres de variables (reglas importantes)

#### ✅ Nombres válidos:

```javascript
let nombre              // solo letras
let nombreUsuario       // camelCase (primero minúscula, luego mayúscula)
let nombre123           // puede tener números (pero no al principio)
let _privado            // puede empezar con _
let $dolar              // puede empezar con $
```

#### ❌ Nombres inválidos:

```javascript
let 123nombre           // ❌ no puede empezar con número
let nombre-usuario      // ❌ no puede tener guiones
let class               // ❌ es una palabra reservada
let mi nombre           // ❌ no puede tener espacios
```

### 💡 Consejos profesionales:

- Usa nombres en **inglés** (es estándar mundial)
- Usa nombres **descriptivos**: `precioTotal` en lugar de `p`
- Usa **camelCase**: `miVariable` (no `mivariable` ni `MiVariable`)

---

## Capítulo 4: Tipos de Datos 🎨

### 🤔 ¿Qué es un tipo de dato?

Es la **categoría de información** que guardas en una variable. JavaScript entiende diferentes tipos.

---

### 📝 Tipo 1: String (texto)

Guarda palabras, frases o cualquier texto. Se escribe entre comillas.

```javascript
let nombre = "Ana"              // comillas dobles
let apellido = 'López'          // comillas simples
let mensaje = `Hola ${nombre}`  // Template literal (backticks)
```

#### 🔧 Operaciones con strings:

```javascript
// Unir textos (concatenar)
let saludo = "Hola " + "mundo"              // "Hola mundo"
let nombreCompleto = "Ana" + " " + "López"  // "Ana López"

// Longitud del texto
let texto = "JavaScript"
console.log(texto.length)  // 10 (tiene 10 caracteres)

// Obtener un carácter
console.log(texto[0])      // "J" (el primer carácter)
console.log(texto[4])      // "S" (el quinto carácter)
```

---

### 🔢 Tipo 2: Number (número)

Guarda números enteros o decimales.

```javascript
let edad = 25             // entero
let precio = 99.99        // decimal
let temperatura = -5      // negativo
let infinito = Infinity   // infinito
```

#### ➕ Operaciones matemáticas:

```javascript
let suma = 5 + 3                      // 8
let resta = 10 - 4                    // 6
let multiplicacion = 3 * 4            // 12
let division = 15 / 3                 // 5
let modulo = 7 % 2                    // 1 (resto de 7 ÷ 2)
let potencia = 2 ** 3                 // 8 (2 elevado a 3)
```

#### 🌍 Ejemplos del mundo real:

```javascript
let totalCompra = 150000
let iva = totalCompra * 0.19          // 28500
let cuotas = totalCompra / 12         // 12500
```

---

### ✔️ Tipo 3: Boolean (verdadero/falso)

Solo tiene dos valores: `true` (verdadero) o `false` (falso).

```javascript
let esMayorDeEdad = true
let tieneDescuento = false
let estaLogueado = true
```

#### 🎯 ¿Para qué sirven?

Para **tomar decisiones** en el código.

```javascript
let edad = 18
let puedeVotar = edad >= 18
console.log(puedeVotar) // true
```

---

### Tipo 4 & 5: Undefined y Null

#### `undefined` - Variable sin valor asignado

```javascript
let sinValor
console.log(sinValor) // undefined
```

#### `null` - Ausencia intencional de valor

```javascript
let vacio = null
console.log(vacio) // null
```

#### 📌 Diferencia importante:

- `undefined`: "no sé qué hay aquí" (no se asignó)
- `null`: "sé que no hay nada" (se asignó vacío intencionalmente)

---

### 🏢 Tipo 6: Object (objeto)

Agrupa múltiples valores relacionados.

```javascript
let persona = {
  nombre: "Ana",
  edad: 25,
  ciudad: "Bogotá"
}
```

---

### 🔨 Tipo 7: Function (función)

Guarda un bloque de código reutilizable.

```javascript
function saludar() {
  console.log("Hola")
}
```

---

### 🔍 Cómo saber el tipo: `typeof`

```javascript
console.log(typeof "hola")      // "string"
console.log(typeof 42)           // "number"
console.log(typeof true)         // "boolean"
console.log(typeof undefined)    // "undefined"
console.log(typeof null)         // "object" (BUG de JavaScript)
console.log(typeof {})           // "object"
console.log(typeof [])           // "object" (arrays son objetos)
console.log(typeof function(){}) // "function"
```

---

## Capítulo 5: Conversión de Tipos (Coerción) ⚡

### ⚠️ ¿Qué es coerción?

JavaScript a veces **convierte automáticamente** un tipo de dato a otro. ¡Cuidado! Puede causar errores.

---

### ➕ Coerción con + (suma/concatenación)

```javascript
// Si hay un string, CONCATENA (une textos)
console.log("5" + 3)        // "53" (string)
console.log(5 + "3")        // "53" (string)
console.log("Hola" + 5)     // "Hola5"

// Si no hay string, SUMA
console.log(5 + 3)          // 8 (número)
```

#### 🚨 Ejemplo confuso del mundo real:

```javascript
let total = "10" + 5
console.log(total)          // "105" (¡cuidado, es texto!)
```

---

### Coerción con `-`, `*`, `/`

Estos operadores **siempre** convierten a número.

```javascript
console.log("10" - 5)       // 5 (número)
console.log("10" * 2)       // 20 (número)
console.log("10" / 2)       // 5 (número)
console.log("hola" - 1)     // NaN (Not a Number)
```

---

### 🎭 Valores Truthy y Falsy

En JavaScript, algunos valores se consideran **falsy** (falsos) y otros **truthy** (verdaderos).

#### ❌ Valores Falsy (solo estos 8):

```javascript
false
0
-0
0n            // BigInt cero
""            // string vacío
null
undefined
NaN           // Not a Number
```

#### ✅ Todo lo demás es Truthy, incluso:

```javascript
" "             // string con espacio
[]              // array vacío
{}              // objeto vacío
"false"         // el texto "false" (no el booleano)
1               // cualquier número que no sea 0
```

#### 💡 Ejemplo práctico:

```javascript
let nombre = ""
if (nombre) {
  console.log("Nombre existe") // ❌ No se ejecuta (es falsy)
}

let apellido = "López"
if (apellido) {
  console.log("Apellido existe") // ✅ Se ejecuta (es truthy)
}
```

---

### ! (NOT) - Invertir booleanos

```javascript
!true         // false
!false        // true
!"hola"       // false (hola es truthy, lo niega)
!0            // true (0 es falsy, lo niega)
!!"hola"      // true (convierte a booleano)
!!""          // false (convierte a booleano)
```

#### 🎯 Para qué sirve `!!` (doble negación):

Convierte **CUALQUIER** valor a booleano.

```javascript
let tieneValor = !!null     // false
let tieneValor2 = !!"hola"  // true
```

---

## 🎓 Lo que aprendiste en esta sesión

✅ Qué son variables  
✅ Los 7 tipos de datos principales  
✅ Cómo JavaScript convierte tipos automáticamente  
✅ Valores truthy y falsy  

---

## 🚀 Próximo paso

[➡️ SESIÓN 3: Estructuras de Control](./03-estructuras-control.md)

**En la próxima sesión aprenderás a tomar decisiones con if/else y a repetir código con bucles.**
