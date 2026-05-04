# 🧠 SESIÓN 8: ALGORITMOS Y ESTRUCTURAS DE DATOS

> Aprenderás recursión, complejidad algorítmica y cómo resolver problemas de manera eficiente.

---

## Capítulo 17: Recursión

### 💡 ¿Qué es recursión?

Una función que se **llama a sí misma**.

### 🎯 Partes esenciales:

1. **Caso base**: la condición que **DETIENE** la recursión
2. **Caso recursivo**: la función se llama a sí misma con datos diferentes

### 📖 Analogía:

Es como buscar una palabra en un diccionario que a su vez te remite a otra palabra.

---

### 🔢 Ejemplo 1: Factorial

```javascript
// Factorial: 5! = 5 × 4 × 3 × 2 × 1 = 120
function factorial(n) {
  // CASO BASE: cuando n es 1, detenemos
  if (n === 1) return 1

  // CASO RECURSIVO: la función se llama a sí misma
  return n * factorial(n - 1)
}

console.log(factorial(5))  // 120
```

### 🔍 Cómo funciona factorial(5):

```
factorial(5) = 5 × factorial(4)
            = 5 × (4 × factorial(3))
            = 5 × (4 × (3 × factorial(2)))
            = 5 × (4 × (3 × (2 × factorial(1))))
            = 5 × (4 × (3 × (2 × 1)))          ← Caso base aquí
            = 5 × (4 × (3 × 2))
            = 5 × (4 × 6)
            = 5 × 24
            = 120
```

---

### 📊 Ejemplo 2: Fibonacci

La **serie de Fibonacci**: cada número es la suma de los dos anteriores.

```javascript
// 0, 1, 1, 2, 3, 5, 8, 13, 21...
function fibonacci(n) {
  // CASOS BASE
  if (n === 0) return 0
  if (n === 1) return 1
  
  // CASO RECURSIVO
  return fibonacci(n - 1) + fibonacci(n - 2)
}

console.log(fibonacci(6))  // 8
// Explicación: 0, 1, 1, 2, 3, 5, 8
```

---

### ⚠️ Peligros de la recursión

#### Stack Overflow (demasiadas llamadas)

```javascript
function mal(n) {
  return mal(n - 1)  // ❌ Nunca se detiene
}

mal(5)  // Error: Maximum call stack size exceeded
```

#### Ineficiencia (hacer el mismo cálculo muchas veces)

```javascript
// ❌ LENTO: calcula fibonacci(5) muchas veces
fibonacci(50)  // ¡Tarda minutos!

// ✅ RÁPIDO: guardar resultados calculados (memoization)
const cache = {}
function fibonacciRápido(n) {
  if (n in cache) return cache[n]
  if (n === 0) return 0
  if (n === 1) return 1
  cache[n] = fibonacciRápido(n - 1) + fibonacciRápido(n - 2)
  return cache[n]
}
fibonacciRápido(50)  // ¡Casi instantáneo!
```

---

## Capítulo 18: Complejidad Algorítmica (Big O) 📊

### 💡 ¿Qué mide Big O?

Mide **cuántas operaciones** hace un algoritmo según el tamaño de los datos.

**Pregunta:** ¿Qué pasa cuando los datos **crecen 10 veces**?

---

### 📈 Tipos de complejidad (del mejor al peor)

| Notación | Nombre | Ejemplo | Gráfica |
|----------|--------|---------|---------|
| **O(1)** | Constante | Acceder a array[0] | ─────────── |
| **O(log n)** | Logarítmica | Búsqueda binaria | ⬇️ crece muy lento |
| **O(n)** | Lineal | Un bucle for | ↗️ crece proporcional |
| **O(n²)** | Cuadrática | Dos bucles anidados | ⬆️ crece rápido |
| **O(2^n)** | Exponencial | Fibonacci sin memoization | 📈 explosivo |

---

### ✅ O(1) - Constante (el mejor)

Siempre tarda **lo mismo** sin importar el tamaño.

```javascript
function obtenerPrimero(array) {
  return array[0]  // 1 operación, siempre
}

// 10 elementos: 1 operación
// 1 millón elementos: 1 operación
// ¡Siempre lo mismo!
```

---

### 👍 O(log n) - Logarítmica (muy bueno)

Crece **muy lentamente** al aumentar los datos.

```javascript
// Búsqueda binaria: divide en dos cada vez
// Con 1,000,000 elementos: máximo 20 pasos
```

---

### 👌 O(n) - Lineal (bueno)

Crece **proporcional** a los datos.

```javascript
function sumarArray(array) {
  let suma = 0
  for (let num of array) {  // n iteraciones
    suma += num
  }
  return suma
}

// 10 elementos: 10 operaciones
// 1 millón elementos: 1 millón operaciones
```

---

### ❌ O(n²) - Cuadrática (malo)

Crece **muy rápido** (cuadráticamente).

```javascript
function tieneDuplicados(array) {
  for (let i = 0; i < array.length; i++) {
    for (let j = i + 1; j < array.length; j++) {  // 2 bucles anidados
      if (array[i] === array[j]) return true
    }
  }
  return false
}

// 100 elementos: 10,000 operaciones
// 1,000 elementos: 1,000,000 operaciones
// ¡Crece exponencialmente!
```

---

### 💡 Cómo calcular Big O

**Ignora constantes, mantén el término dominante:**

```javascript
function ejemplo(n) {
  console.log("hola")           // O(1)
  for (let i = 0; i < n; i++) {
    console.log(i)              // n veces → O(n)
  }
  for (let i = 0; i < n; i++) {
    for (let j = 0; j < n; j++) {
      console.log(i, j)         // n × n veces → O(n²)
    }
  }
}

// Total: O(1) + O(n) + O(n²) = O(n²) ← el término dominante
```

---

## Capítulo 19: Búsqueda Binaria 🎯

### 💡 ¿Qué es?

Busca un elemento en un array **ordenado** de forma extremadamente eficiente.

**Complejidad:** O(log n) - ¡muy rápido!

### 🎯 Cómo funciona:

1. Comienza en el **medio**
2. Si el objetivo está a la izquierda, busca en la izquierda
3. Si está a la derecha, busca en la derecha
4. Repite hasta encontrarlo

```javascript
function busquedaBinaria(array, objetivo) {
  let izquierda = 0
  let derecha = array.length - 1

  while (izquierda <= derecha) {
    const medio = Math.floor((izquierda + derecha) / 2)

    if (array[medio] === objetivo) {
      return medio  // ¡Encontrado!
    }

    if (array[medio] < objetivo) {
      izquierda = medio + 1  // Busca a la derecha
    } else {
      derecha = medio - 1    // Busca a la izquierda
    }
  }

  return -1  // No existe
}

const numeros = [1, 3, 5, 7, 9, 11]
console.log(busquedaBinaria(numeros, 7))  // 3 (índice)
console.log(busquedaBinaria(numeros, 4))  // -1 (no existe)
```

---

### 📊 Comparación: Lineal vs Binaria

| Elementos | Búsqueda Lineal (peor) | Búsqueda Binaria (peor) | Diferencia |
|-----------|----------------------|----------------------|-----------|
| 10 | 10 pasos | 4 pasos | ⚡ 2.5x más rápido |
| 1,000 | 1,000 pasos | 10 pasos | ⚡ 100x más rápido |
| 1,000,000 | 1,000,000 pasos | 20 pasos | ⚡ 50,000x más rápido |

---

## Capítulo 20: Two Sum (Problema Clásico) 🎯

### 📝 El problema:

Dado un array y un **target** (objetivo), encuentra **dos números que sumen el target**.

```javascript
// Ejemplo:
const numeros = [2, 7, 11, 15]
const target = 9
// Resultado: [0, 1] porque 2 + 7 = 9
```

---

### ❌ Solución lenta O(n²):

```javascript
function twoSum_lento(nums, target) {
  for (let i = 0; i < nums.length; i++) {
    for (let j = i + 1; j < nums.length; j++) {
      if (nums[i] + nums[j] === target) {
        return [i, j]
      }
    }
  }
  return []
}
```

**Problema:** dos bucles anidados = O(n²)

---

### ✅ Solución rápida O(n) con objeto:

```javascript
function twoSum(nums, target) {
  const visto = {}  // { número: índice }

  for (let i = 0; i < nums.length; i++) {
    const complemento = target - nums[i]

    // ¿Ya vimos el complemento?
    if (complemento in visto) {
      return [visto[complemento], i]  // ¡Encontrado!
    }

    // Guardar este número para luego
    visto[nums[i]] = i
  }

  return []
}

console.log(twoSum([2, 7, 11, 15], 9))    // [0, 1]
console.log(twoSum([3, 2, 4], 6))          // [1, 2]
console.log(twoSum([1, 2, 3], 10))         // []
```

### 🔍 Cómo funciona:

```
Entrada: [2, 7, 11, 15], target = 9

i=0: 2
  complemento = 9 - 2 = 7
  ¿Vimos 7? No → guardamos { 2: 0 }

i=1: 7
  complemento = 9 - 7 = 2
  ¿Vimos 2? Sí, en índice 0 → retorna [0, 1] ✅
```

---

## 🎓 Lo que aprendiste en esta sesión

✅ Recursión: casos base y recursivos  
✅ Factorial y Fibonacci  
✅ Complejidad Big O  
✅ Búsqueda Binaria (O(log n))  
✅ Two Sum (O(n))  
✅ Cómo escribir algoritmos eficientes  

---

## 🚀 Próximo paso

[➡️ SESIÓN 9: Event Loop y Modularización](./09-event-loop.md)

**En la próxima sesión aprenderás cómo funciona JavaScript internamente y cómo dividir el código en módulos.**
