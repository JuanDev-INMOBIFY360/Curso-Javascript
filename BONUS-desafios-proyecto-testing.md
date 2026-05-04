# 🎯 BONUS: DESAFÍOS, PROYECTO Y DEBUGGING

> Material adicional para practicar y profundizar en JavaScript.

---

## 📋 TABLA DE CONTENIDOS BONUS

1. **Desafíos prácticos por sesión**
2. **Proyecto integrador: TODO App**
3. **Debugging avanzado**
4. **Introducción a Testing**

---

# 🏆 PARTE 1: DESAFÍOS PRÁCTICOS POR SESIÓN

## SESIÓN 1: Desafíos de Algoritmos

### Desafío 1: Suma Simple
**Dificultad:** ⭐ (Muy fácil)

Escribe una función que sume todos los números en un array.

```javascript
// Tu solución aquí
function sumarNumeros(array) {
  // ...
}

// Pruebas
console.log(sumarNumeros([1, 2, 3, 4, 5]))      // 15
console.log(sumarNumeros([10, 20, 30]))         // 60
console.log(sumarNumeros([]))                   // 0
```

### Desafío 2: Número Mayor
**Dificultad:** ⭐ (Muy fácil)

Encuentra el número más grande sin usar `Math.max()`.

```javascript
function numeroMayor(array) {
  // ...
}

console.log(numeroMayor([3, 7, 2, 9, 1]))       // 9
console.log(numeroMayor([100, 50, 75]))         // 100
```

### Desafío 3: Contar Pares
**Dificultad:** ⭐⭐ (Fácil)

Cuenta cuántos números pares hay en un array.

```javascript
function contarPares(array) {
  // ...
}

console.log(contarPares([1, 2, 3, 4, 5, 6]))    // 3
console.log(contarPares([10, 15, 20, 25]))      // 2
```

---

## SESIÓN 2: Desafíos de Variables y Tipos

### Desafío 4: Validar Edad
**Dificultad:** ⭐⭐ (Fácil)

Crea una función que valide si una edad es válida (18-100).

```javascript
function esEdadValida(edad) {
  // ...
}

console.log(esEdadValida(25))                   // true
console.log(esEdadValida(15))                   // false
console.log(esEdadValida(150))                  // false
```

### Desafío 5: Convertir a Booleano
**Dificultad:** ⭐⭐ (Fácil)

Convierte cualquier valor a booleano correctamente.

```javascript
function aBooleano(valor) {
  // ...
}

console.log(aBooleano(""))                      // false
console.log(aBooleano("texto"))                 // true
console.log(aBooleano(0))                       // false
console.log(aBooleano([]))                      // true
```

---

## SESIÓN 3: Desafíos de Control

### Desafío 6: Calificación
**Dificultad:** ⭐⭐ (Fácil)

Asigna una calificación basada en la nota (A, B, C, D, F).

```javascript
function obtenerCalificacion(nota) {
  // 90-100: A, 80-89: B, 70-79: C, 60-69: D, <60: F
}

console.log(obtenerCalificacion(95))            // "A"
console.log(obtenerCalificacion(75))            // "C"
console.log(obtenerCalificacion(45))            // "F"
```

### Desafío 7: Números en Rango
**Dificultad:** ⭐⭐⭐ (Medio)

Imprime números del 1 al n que sean divisibles por 3 o 5.

```javascript
function numerosDivisibles(n) {
  // ...
}

console.log(numerosDivisibles(15))
// Resultado: 3, 5, 6, 9, 10, 12, 15
```

---

## SESIÓN 4: Desafíos con Arrays y Objetos

### Desafío 8: Invertir Array
**Dificultad:** ⭐⭐ (Fácil)

Invierte un array sin usar `.reverse()`.

```javascript
function invertirArray(array) {
  // ...
}

console.log(invertirArray([1, 2, 3, 4, 5]))     // [5, 4, 3, 2, 1]
```

### Desafío 9: Eliminar Duplicados
**Dificultad:** ⭐⭐⭐ (Medio)

Elimina elementos duplicados de un array.

```javascript
function eliminarDuplicados(array) {
  // ...
}

console.log(eliminarDuplicados([1, 2, 2, 3, 3, 3, 4]))  // [1, 2, 3, 4]
```

### Desafío 10: Objeto a Array
**Dificultad:** ⭐⭐ (Fácil)

Convierte un objeto en un array de pares [clave, valor].

```javascript
function objetoAArray(obj) {
  // ...
}

const usuario = { nombre: "Ana", edad: 25, ciudad: "Bogotá" }
console.log(objetoAArray(usuario))
// [["nombre", "Ana"], ["edad", 25], ["ciudad", "Bogotá"]]
```

---

## SESIÓN 5: Desafíos de Funciones

### Desafío 11: Multiplicador
**Dificultad:** ⭐⭐ (Fácil)

Crea una función que retorna otra función (closure).

```javascript
function crearMultiplicador(factor) {
  // Retorna una función que multiplica por factor
}

const por3 = crearMultiplicador(3)
console.log(por3(5))                           // 15
console.log(por3(10))                          // 30
```

### Desafío 12: Compose Functions
**Dificultad:** ⭐⭐⭐ (Medio)

Crea una función que ejecuta dos funciones en secuencia.

```javascript
function compose(fn1, fn2) {
  // Retorna una función que ejecuta fn1(fn2(valor))
}

const sumar5 = x => x + 5
const multiplicarPor2 = x => x * 2

const operacion = compose(sumar5, multiplicarPor2)
console.log(operacion(3))                      // (3 * 2) + 5 = 11
```

---

## SESIÓN 6: Desafíos de Clases

### Desafío 13: Herencia Bancaria
**Dificultad:** ⭐⭐⭐ (Medio)

Crea clases Cuenta y CuentaPremium con herencia.

```javascript
class Cuenta {
  constructor(titular, saldo) {
    this.titular = titular
    this.saldo = saldo
  }
  
  depositar(cantidad) {
    // ...
  }
  
  retirar(cantidad) {
    // ...
  }
}

class CuentaPremium extends Cuenta {
  // Cuenta premium tiene intereses (5%)
  // y límite de retiro mayor
}

const cuenta = new CuentaPremium("Ana", 1000)
cuenta.depositar(500)
console.log(cuenta.saldo)                      // 1500
```

---

## SESIÓN 7: Desafíos de Asincronía

### Desafío 14: Fetch Simulado
**Dificultad:** ⭐⭐⭐ (Medio)

Crea una función que simula una llamada a API.

```javascript
function simularAPI(id) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (id > 0) {
        resolve({ id, nombre: "Usuario " + id })
      } else {
        reject("ID inválido")
      }
    }, 2000)
  })
}

// Usar con async/await
async function obtener() {
  try {
    const usuario = await simularAPI(1)
    console.log(usuario)
  } catch (error) {
    console.error(error)
  }
}
```

### Desafío 15: Múltiples Requests
**Dificultad:** ⭐⭐⭐ (Medio)

Obtén datos de múltiples usuarios en paralelo.

```javascript
async function obtenerMultiplesUsuarios(ids) {
  // Usa Promise.all para obtener todos en paralelo
  // Retorna un array de usuarios
}

const usuarios = await obtenerMultiplesUsuarios([1, 2, 3])
```

---

## SESIÓN 8: Desafíos Algorítmicos

### Desafío 16: Búsqueda Lineal
**Dificultad:** ⭐⭐ (Fácil)

Implementa una búsqueda lineal.

```javascript
function busquedaLineal(array, objetivo) {
  // Retorna el índice o -1 si no existe
}

console.log(busquedaLineal([1, 3, 5, 7, 9], 5))    // 2
console.log(busquedaLineal([1, 3, 5, 7, 9], 4))    // -1
```

### Desafío 17: Palindromo
**Dificultad:** ⭐⭐⭐ (Medio)

Verifica si un texto es un palíndromo.

```javascript
function esPalindromo(texto) {
  // Ignora espacios y mayúsculas
}

console.log(esPalindromo("A man a plan a canal Panama"))  // true
console.log(esPalindromo("Hola"))                         // false
```

### Desafío 18: FizzBuzz
**Dificultad:** ⭐⭐ (Fácil)

Clásico: Números, pero "Fizz" por 3, "Buzz" por 5, "FizzBuzz" por ambos.

```javascript
function fizzBuzz(n) {
  // Retorna array de resultados del 1 al n
}

console.log(fizzBuzz(15))
// [1, 2, "Fizz", 4, "Buzz", "Fizz", 7, 8, "Fizz", "Buzz", 11, "Fizz", 13, 14, "FizzBuzz"]
```

---

# 🚀 PARTE 2: PROYECTO INTEGRADOR - TODO APP

## Descripción

Crea una aplicación de TODO list con:
- ✅ Agregar tareas
- ✅ Marcar como completada
- ✅ Eliminar tareas
- ✅ Guardar en localStorage
- ✅ Interfaz HTML/CSS

---

## Estructura de archivos

```
proyecto-todo/
├── index.html
├── style.css
├── app.js
└── README.md
```

---

## index.html

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mi TODO App</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="container">
    <h1>📋 Mi Lista de Tareas</h1>
    
    <div class="input-container">
      <input 
        type="text" 
        id="inputTarea" 
        placeholder="Escribe una tarea..."
        autocomplete="off"
      >
      <button id="btnAgregar">Agregar</button>
    </div>

    <div class="stats">
      <span>Total: <strong id="total">0</strong></span>
      <span>Completadas: <strong id="completadas">0</strong></span>
      <span>Pendientes: <strong id="pendientes">0</strong></span>
    </div>

    <ul id="listaTareas" class="lista"></ul>
  </div>

  <script src="app.js"></script>
</body>
</html>
```

---

## style.css

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
}

.container {
  background: white;
  border-radius: 10px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
  padding: 30px;
  width: 100%;
  max-width: 500px;
}

h1 {
  text-align: center;
  color: #333;
  margin-bottom: 20px;
}

.input-container {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

#inputTarea {
  flex: 1;
  padding: 12px;
  border: 2px solid #ddd;
  border-radius: 5px;
  font-size: 16px;
  transition: border-color 0.3s;
}

#inputTarea:focus {
  outline: none;
  border-color: #667eea;
}

#btnAgregar {
  padding: 12px 30px;
  background: #667eea;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-weight: bold;
  transition: background 0.3s;
}

#btnAgregar:hover {
  background: #5568d3;
}

.stats {
  display: flex;
  justify-content: space-around;
  margin-bottom: 20px;
  padding: 15px;
  background: #f5f5f5;
  border-radius: 5px;
  font-size: 14px;
}

.stats strong {
  color: #667eea;
}

.lista {
  list-style: none;
}

.tarea {
  display: flex;
  align-items: center;
  padding: 15px;
  background: #f9f9f9;
  border-left: 4px solid #667eea;
  margin-bottom: 10px;
  border-radius: 5px;
  transition: transform 0.2s;
}

.tarea:hover {
  transform: translateX(5px);
}

.tarea.completada {
  opacity: 0.6;
  border-left-color: #4caf50;
}

.tarea.completada .texto-tarea {
  text-decoration: line-through;
  color: #999;
}

.checkbox {
  width: 20px;
  height: 20px;
  margin-right: 15px;
  cursor: pointer;
}

.texto-tarea {
  flex: 1;
  font-size: 16px;
}

.btn-eliminar {
  background: #ff6b6b;
  color: white;
  border: none;
  padding: 8px 15px;
  border-radius: 5px;
  cursor: pointer;
  transition: background 0.3s;
}

.btn-eliminar:hover {
  background: #ff5252;
}
```

---

## app.js

```javascript
class TodoApp {
  constructor() {
    this.tareas = this.cargarDelLocalStorage() || []
    this.inputTarea = document.getElementById('inputTarea')
    this.btnAgregar = document.getElementById('btnAgregar')
    this.listaTareas = document.getElementById('listaTareas')
    
    this.inicializarEventos()
    this.renderizar()
  }

  inicializarEventos() {
    this.btnAgregar.addEventListener('click', () => this.agregarTarea())
    this.inputTarea.addEventListener('keypress', (e) => {
      if (e.key === 'Enter') this.agregarTarea()
    })
  }

  agregarTarea() {
    const texto = this.inputTarea.value.trim()
    if (texto === '') {
      alert('Escribe una tarea')
      return
    }

    const tarea = {
      id: Date.now(),
      texto,
      completada: false,
      fechaCreacion: new Date().toLocaleString('es-ES')
    }

    this.tareas.push(tarea)
    this.inputTarea.value = ''
    this.guardarEnLocalStorage()
    this.renderizar()
  }

  eliminarTarea(id) {
    this.tareas = this.tareas.filter(t => t.id !== id)
    this.guardarEnLocalStorage()
    this.renderizar()
  }

  toggleCompletada(id) {
    const tarea = this.tareas.find(t => t.id === id)
    if (tarea) {
      tarea.completada = !tarea.completada
      this.guardarEnLocalStorage()
      this.renderizar()
    }
  }

  renderizar() {
    this.listaTareas.innerHTML = ''

    this.tareas.forEach(tarea => {
      const li = document.createElement('li')
      li.className = `tarea ${tarea.completada ? 'completada' : ''}`

      li.innerHTML = `
        <input 
          type="checkbox" 
          class="checkbox"
          ${tarea.completada ? 'checked' : ''}
          onchange="app.toggleCompletada(${tarea.id})"
        >
        <span class="texto-tarea">${tarea.texto}</span>
        <button class="btn-eliminar" onclick="app.eliminarTarea(${tarea.id})">
          Eliminar
        </button>
      `

      this.listaTareas.appendChild(li)
    })

    this.actualizarEstadisticas()
  }

  actualizarEstadisticas() {
    const total = this.tareas.length
    const completadas = this.tareas.filter(t => t.completada).length
    const pendientes = total - completadas

    document.getElementById('total').textContent = total
    document.getElementById('completadas').textContent = completadas
    document.getElementById('pendientes').textContent = pendientes
  }

  guardarEnLocalStorage() {
    localStorage.setItem('tareas', JSON.stringify(this.tareas))
  }

  cargarDelLocalStorage() {
    const datos = localStorage.getItem('tareas')
    return datos ? JSON.parse(datos) : null
  }
}

// Inicializar app cuando cargue el DOM
document.addEventListener('DOMContentLoaded', () => {
  window.app = new TodoApp()
})
```

---

# 🔧 PARTE 3: DEBUGGING AVANZADO

## 1. Herramientas del Navegador (DevTools)

### Abrir DevTools
```
Chrome/Edge: F12 o Ctrl+Shift+I
Firefox: F12 o Ctrl+Shift+I
Safari: Cmd+Option+I
```

### Tabs principales

| Tab | Para qué |
|-----|----------|
| **Console** | Ver errores, logs, ejecutar código |
| **Sources** | Debuggear código paso a paso |
| **Network** | Ver llamadas API, tiempos |
| **Application** | Ver localStorage, sessionStorage |
| **Performance** | Analizar velocidad |

---

### 2. Console (La más importante)

```javascript
// Logs básicos
console.log("Mensaje normal")
console.warn("Advertencia")
console.error("Error")
console.info("Información")

// Tablas
const usuarios = [
  { nombre: "Ana", edad: 25 },
  { nombre: "Luis", edad: 30 }
]
console.table(usuarios)  // ✅ muestra tabla

// Grupos
console.group("Grupo 1")
console.log("Dentro del grupo")
console.groupEnd()

// Tiempo
console.time("mi-operacion")
// ...código...
console.timeEnd("mi-operacion")  // Mostrará: mi-operacion: 1.23ms

// Condicional
console.assert(5 > 3, "5 debe ser mayor que 3")  // No muestra nada
console.assert(5 < 3, "5 debe ser mayor que 3")  // ⚠️ Assertion failed
```

---

### 3. Debugger (Paso a paso)

```javascript
function sumarNumeros(a, b) {
  debugger  // ⏸️ Aquí se pausará la ejecución
  return a + b
}

sumarNumeros(5, 3)  // Se pausa aquí

// Luego puedes:
// - Picar "Step Over" (F10) para ir línea por línea
// - Ver valores de variables
// - Ejecutar código en la consola
```

---

### 4. Breakpoints

1. Abre DevTools → Sources
2. Haz clic en el número de línea
3. Se crea un breakpoint (círculo rojo)
4. Ejecuta el código
5. Se pausa en ese breakpoint

---

### 5. Try/Catch con Mensajes Útiles

```javascript
async function obtenerDatos(url) {
  try {
    const response = await fetch(url)
    
    if (!response.ok) {
      console.error(`Error ${response.status}: ${response.statusText}`)
      console.error(`URL: ${url}`)
      throw new Error("La petición falló")
    }
    
    const datos = await response.json()
    console.log("✅ Datos obtenidos:", datos)
    return datos
    
  } catch (error) {
    console.error("❌ Error en obtenerDatos:")
    console.error("Mensaje:", error.message)
    console.error("Stack:", error.stack)
    throw error  // Re-lanzar para que se maneje arriba
  }
}
```

---

### 6. Validar datos

```javascript
function validarUsuario(usuario) {
  console.assert(usuario.nombre, "⚠️ Usuario sin nombre")
  console.assert(typeof usuario.edad === 'number', "⚠️ Edad no es número")
  console.assert(usuario.edad > 0, "⚠️ Edad debe ser positiva")
}

validarUsuario({ nombre: "Ana" })  // Muestra 2 advertencias
```

---

# 📊 PARTE 4: INTRODUCCIÓN A TESTING

## ¿Qué es Testing?

Es escribir código que **prueba tu código** automáticamente.

### Tipos de tests

| Tipo | Qué prueba | Ejemplo |
|------|-----------|---------|
| **Unit** | Una función aislada | sumar(2, 3) = 5 |
| **Integration** | Múltiples funciones juntas | Login + Guardar perfil |
| **E2E** | Toda la app (como usuario real) | Click → tipo → envía |

---

## Testing Manual vs Automático

### ❌ Testing Manual (malo)
```javascript
// Tienes que hacer esto cada vez que cambias código:
console.log(sumar(2, 3))      // ¿Es 5? ✅
console.log(sumar(0, 0))      // ¿Es 0? ✅
console.log(sumar(-1, 5))     // ¿Es 4? ✅
// ... muy tedioso
```

### ✅ Testing Automático (bueno)
```javascript
// Lo escribes una vez
test('sumar(2, 3) debe ser 5', () => {
  expect(sumar(2, 3)).toBe(5)
})

// Luego se ejecuta automáticamente
// ✅ PASS
```

---

## Framework: Jest (el más popular)

### Instalación

```bash
npm init -y
npm install --save-dev jest
```

### Crear archivo de test

**math.js** (la función a probar)
```javascript
function sumar(a, b) {
  return a + b
}

function multiplicar(a, b) {
  return a * b
}

module.exports = { sumar, multiplicar }
```

**math.test.js** (las pruebas)
```javascript
const { sumar, multiplicar } = require('./math')

describe('Operaciones matemáticas', () => {
  test('sumar(2, 3) debe ser 5', () => {
    expect(sumar(2, 3)).toBe(5)
  })

  test('sumar(0, 0) debe ser 0', () => {
    expect(sumar(0, 0)).toBe(0)
  })

  test('sumar números negativos', () => {
    expect(sumar(-5, 3)).toBe(-2)
  })

  test('multiplicar(3, 4) debe ser 12', () => {
    expect(multiplicar(3, 4)).toBe(12)
  })
})
```

### Ejecutar tests

```bash
npm test
```

**Resultado:**
```
PASS  math.test.js
  Operaciones matemáticas
    ✓ sumar(2, 3) debe ser 5 (2ms)
    ✓ sumar(0, 0) debe ser 0 (1ms)
    ✓ sumar números negativos (1ms)
    ✓ multiplicar(3, 4) debe ser 12 (1ms)

Test Suites: 1 passed, 1 total
Tests:       4 passed, 4 total
```

---

## Ejemplo: Testing de Clase

**Usuario.js**
```javascript
class Usuario {
  constructor(nombre, email) {
    if (!nombre || !email) {
      throw new Error('Nombre y email requeridos')
    }
    this.nombre = nombre
    this.email = email
    this.activo = true
  }

  desactivar() {
    this.activo = false
  }

  esValido() {
    return this.nombre.length > 0 && this.email.includes('@')
  }
}

module.exports = Usuario
```

**Usuario.test.js**
```javascript
const Usuario = require('./Usuario')

describe('Clase Usuario', () => {
  test('crear usuario válido', () => {
    const usuario = new Usuario('Ana', 'ana@example.com')
    expect(usuario.nombre).toBe('Ana')
    expect(usuario.activo).toBe(true)
  })

  test('lanzar error si falta nombre', () => {
    expect(() => {
      new Usuario('', 'ana@example.com')
    }).toThrow('Nombre y email requeridos')
  })

  test('desactivar usuario', () => {
    const usuario = new Usuario('Luis', 'luis@example.com')
    usuario.desactivar()
    expect(usuario.activo).toBe(false)
  })

  test('validar email con @', () => {
    const usuario = new Usuario('Ana', 'ana@example.com')
    expect(usuario.esValido()).toBe(true)
  })

  test('rechazar email sin @', () => {
    const usuario = new Usuario('Ana', 'anaexample.com')
    expect(usuario.esValido()).toBe(false)
  })
})
```

---

## Matchers útiles (lo que comparas)

```javascript
// Igualdad
expect(5).toBe(5)                    // igual exacto
expect({ a: 1 }).toEqual({ a: 1 })  // igual en contenido

// Booleanos
expect(true).toBe(true)
expect(false).toBe(false)

// Nullish
expect(null).toBeNull()
expect(undefined).toBeUndefined()
expect(5).toBeDefined()

// Truthy/Falsy
expect(1).toBeTruthy()
expect(0).toBeFalsy()

// Números
expect(5).toBeGreaterThan(3)
expect(5).toBeLessThan(10)
expect(5).toBeGreaterThanOrEqual(5)

// Strings
expect('Hola').toMatch(/Hola/)
expect('Hola').toContain('Hol')

// Arrays
expect([1, 2, 3]).toContain(2)
expect([1, 2, 3]).toHaveLength(3)

// Errores
expect(() => {
  throw new Error('Oops')
}).toThrow('Oops')
```

---

## Buenas prácticas de Testing

✅ **Haz tests específicos**
```javascript
// ✅ Bien
test('sumar números positivos', () => {
  expect(sumar(2, 3)).toBe(5)
})

// ❌ Mal
test('sumar funciona', () => {
  expect(sumar(2, 3)).toBe(5)
  expect(sumar(0, 0)).toBe(0)
  expect(sumar(-1, 5)).toBe(4)
})
```

✅ **Prueba casos edge (extremos)**
```javascript
test('sumar con negativos', () => {
  expect(sumar(-5, -3)).toBe(-8)
})

test('sumar con cero', () => {
  expect(sumar(0, 5)).toBe(5)
})

test('sumar números grandes', () => {
  expect(sumar(1000000, 2000000)).toBe(3000000)
})
```

✅ **Usa nombres descriptivos**
```javascript
// ✅ Claro
test('un usuario sin email no puede crearse', () => {
  expect(() => new Usuario('Ana', '')).toThrow()
})

// ❌ Confuso
test('error', () => {
  expect(() => new Usuario('Ana', '')).toThrow()
})
```

---

## Next Steps después de Testing

1. **Cobertura de tests** - ¿Cuánto % del código testeas?
   ```bash
   npm test -- --coverage
   ```

2. **TDD (Test-Driven Development)** - Escribe tests ANTES del código

3. **Mocking** - Simula APIs, bases de datos

4. **E2E Testing** - Cypress, Playwright

---

# 🎯 RESUMEN BONUS

| Sección | Qué aprendiste |
|---------|----------------|
| **Desafíos** | 18 ejercicios progresivos |
| **Proyecto** | TODO App completa con localStorage |
| **Debugging** | DevTools, Console, Breakpoints |
| **Testing** | Jest, Unit Tests, Mejores prácticas |

---

**¡Ya tienes todo para ser un Junior profesional! 🚀**

Próximos pasos:
1. Resuelve todos los desafíos
2. Crea la TODO App
3. Aprende a debuggear como experto
4. Escribe tests para tu código
5. ¡Busca tu primer trabajo!

