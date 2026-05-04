# ⚡ SESIÓN 7: ASINCRONÍA

> Aprenderás a trabajar con operaciones lentas usando callbacks, promises y async/await.

---

## Capítulo 12: Síncrono vs Asíncrono ⏱️

### 💡 ¿Qué es síncrono?

El código se ejecuta **línea por línea**, esperando a que cada operación termine antes de pasar a la siguiente.

```javascript
console.log("1")
console.log("2")
console.log("3")
// Resultado: 1, 2, 3 (en orden)
```

### ⚠️ El problema del código síncrono

Si una operación **tarda mucho**, todo se **congela**:

```javascript
console.log("Inicio")

// Imagina que esto tarda 5 segundos (ejemplo)
// leerArchivo("datos.txt")  ← Todo se congela aquí

console.log("Fin")  // Esto espera 5 segundos para ejecutarse
```

---

### 🚀 ¿Qué es asíncrono?

El código **NO espera** a que termine una operación lenta. Continúa ejecutando el resto.

```javascript
console.log("1")
setTimeout(() => console.log("2"), 1000)  // espera 1 segundo, pero...
console.log("3")  // ← Esto se ejecuta INMEDIATAMENTE

// Resultado: 1, 3, (1 segundo después) 2
```

#### 🎯 Analogía:

- **Síncrono**: Te esperas en una fila, todo detenido.
- **Asíncrono**: Escriben tu nombre, te dan un número y sigues tu vida. Te llaman cuando esté listo.

---

### 📍 Cuándo usar asincronía

- 🌐 Llamadas a APIs (GET, POST)
- 📁 Leer/escribir archivos
- ⏲️ Temporizadores
- 🔄 Operaciones en bases de datos

---

## Capítulo 13: Callbacks 📞

### 💡 ¿Qué es un callback?

Una función que se **pasa como argumento** a otra función y se ejecuta "después", típicamente cuando algo termina.

### 📖 Analogía:

Es como cuando llamas a un restaurante y dices: "Avísame cuando la comida esté lista" (callback).

---

### 🔧 Estructura básica

```javascript
function procesar(nombre, callback) {
  console.log(`Procesando a ${nombre}...`)
  callback()  // ← Ejecuta la función que pasaste
}

function terminar() {
  console.log("✅ Proceso terminado")
}

procesar("Ana", terminar)
// Resultado:
// "Procesando a Ana..."
// "✅ Proceso terminado"
```

---

### ⏲️ setTimeout: Callback con retraso

```javascript
console.log("Iniciando...")

setTimeout(() => {
  console.log("✅ Pasó 1 segundo")
}, 1000)  // 1000 milisegundos = 1 segundo

console.log("Continuando...")
// Resultado:
// "Iniciando..."
// "Continuando..."
// (1 segundo después)
// "✅ Pasó 1 segundo"
```

---

### 🌐 Ejemplo real: Simular llamada a API

```javascript
function obtenerUsuario(id, callback) {
  console.log(`Buscando usuario ${id}...`)
  
  setTimeout(() => {
    const usuario = { id: id, nombre: "Ana", edad: 25 }
    callback(usuario)
  }, 2000)  // simula 2 segundos de respuesta
}

obtenerUsuario(1, (usuario) => {
  console.log("✅ Usuario encontrado:", usuario)
})

// Resultado:
// "Buscando usuario 1..."
// (2 segundos después)
// "✅ Usuario encontrado: { id: 1, nombre: "Ana", edad: 25 }"
```

---

### ⛓️ Callback Hell (el infierno de callbacks)

Cuando tienes callbacks dentro de callbacks dentro de callbacks...

```javascript
// ❌ Difícil de leer (callback hell)
obtenerUsuario(1, (usuario) => {
  obtenerPosts(usuario.id, (posts) => {
    obtenerComentarios(posts[0].id, (comentarios) => {
      console.log(comentarios)
    })
  })
})
```

**Solución:** Usar Promises o async/await (verás más adelante)

---

## Capítulo 14: Promises 🤝

### 💡 ¿Qué es una Promise?

Una Promise es un objeto que **representa un valor** que estará disponible en el futuro.

### 📦 Tres estados:

```
PROMISE:
├─ pending (pendiente) - aún no termina
├─ fulfilled (cumplida) - terminó bien ✅
└─ rejected (rechazada) - terminó mal ❌
```

---

### 🔧 Crear una Promise

```javascript
// Crear una Promise
const miPromesa = new Promise((resolve, reject) => {
  const exito = true

  if (exito) {
    resolve("✅ Todo funcionó")  // cumplida
  } else {
    reject("❌ Algo salió mal")  // rechazada
  }
})

// Consumir la Promise
miPromesa
  .then(resultado => console.log(resultado))    // si funciona
  .catch(error => console.error(error))         // si falla
  .finally(() => console.log("Terminó"))        // siempre se ejecuta
```

---

### 📋 Ejemplo: Simular login

```javascript
function login(usuario, contraseña) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (usuario === "admin" && contraseña === "1234") {
        resolve({ id: 1, nombre: "Admin" })
      } else {
        reject("Credenciales incorrectas")
      }
    }, 2000)
  })
}

// Usar la Promise
login("admin", "1234")
  .then(usuario => {
    console.log("✅ Bienvenido:", usuario.nombre)
  })
  .catch(error => {
    console.error("❌", error)
  })
```

---

### 🔗 Encadenar Promises (.then() encadenado)

```javascript
fetch("https://api.github.com/users/octocat")
  .then(respuesta => respuesta.json())
  .then(datos => console.log("Usuario:", datos.name))
  .catch(error => console.error("Error:", error))
```

---

### ⏳ Promise.all (esperar varias promises)

```javascript
const promesa1 = Promise.resolve(1)
const promesa2 = Promise.resolve(2)
const promesa3 = Promise.resolve(3)

Promise.all([promesa1, promesa2, promesa3])
  .then(resultados => console.log(resultados))  // [1, 2, 3]
```

---

## Capítulo 15: Async/Await 🚀

### 💡 ¿Qué es async/await?

Es una forma **más limpia** de escribir código con Promises. Hace que el código asíncrono parezca síncrono.

### 📖 Comparación

#### ❌ Con .then() (forma antigua):

```javascript
function obtenerDatos() {
  fetch("/api/usuario")
    .then(res => res.json())
    .then(data => console.log(data))
    .catch(err => console.error(err))
}
```

#### ✅ Con async/await (forma moderna):

```javascript
async function obtenerDatos() {
  try {
    const respuesta = await fetch("/api/usuario")
    const datos = await respuesta.json()
    console.log(datos)
  } catch (error) {
    console.error(error)
  }
}
```

**Mucho más limpio y fácil de entender.**

---

### 🔧 Reglas de async/await

1. **`async`** se pone antes de `function`
2. **`await`** solo se puede usar dentro de funciones `async`
3. Usa **`try/catch`** para manejar errores

```javascript
// async + await
async function ejemplo() {
  try {
    const resultado = await operacionLenta()
    console.log(resultado)
  } catch (error) {
    console.error(error)
  }
}
```

---

### 📋 Ejemplo: Obtener datos de una API

```javascript
async function obtenerUsuarios() {
  try {
    const respuesta = await fetch("https://api.example.com/usuarios")
    
    if (!respuesta.ok) {
      throw new Error(`Error: ${respuesta.status}`)
    }
    
    const datos = await respuesta.json()
    console.log("✅ Usuarios obtenidos:", datos)
    return datos
  } catch (error) {
    console.error("❌ Error:", error.message)
  }
}

obtenerUsuarios()
```

---

## Capítulo 16: Fetch API 🌐

### 💡 ¿Qué es Fetch?

Es la forma **moderna** de hacer peticiones a servidores (APIs).

```javascript
fetch(url, opciones)
  .then(respuesta => respuesta.json())
  .then(datos => console.log(datos))
```

---

### GET - Obtener datos 📥

```javascript
async function obtenerUsuarios() {
  try {
    const respuesta = await fetch("https://api.example.com/usuarios")
    const datos = await respuesta.json()
    console.log("✅", datos)
    return datos
  } catch (error) {
    console.error("❌ Error de red:", error)
  }
}

obtenerUsuarios()
```

---

### POST - Enviar datos 📤

```javascript
async function crearUsuario(nombre, email) {
  try {
    const respuesta = await fetch("https://api.example.com/usuarios", {
      method: "POST",              // método HTTP
      headers: {
        "Content-Type": "application/json"  // tipo de dato
      },
      body: JSON.stringify({        // datos a enviar
        nombre: nombre,
        email: email
      })
    })
    
    const nuevoUsuario = await respuesta.json()
    console.log("✅ Usuario creado:", nuevoUsuario)
    return nuevoUsuario
  } catch (error) {
    console.error("❌ Error:", error)
  }
}

crearUsuario("Ana", "ana@example.com")
```

---

### 🎯 DELETE - Eliminar datos 🗑️

```javascript
async function eliminarUsuario(id) {
  try {
    const respuesta = await fetch(`https://api.example.com/usuarios/${id}`, {
      method: "DELETE"
    })
    
    if (respuesta.ok) {
      console.log("✅ Usuario eliminado")
    }
  } catch (error) {
    console.error("❌ Error:", error)
  }
}

eliminarUsuario(1)
```

---

### ⚠️ Manejo de errores en Fetch

**IMPORTANTE:** Fetch NO rechaza por códigos HTTP (404, 500). Solo por errores de red.

```javascript
async function peticionSegura(url) {
  try {
    const response = await fetch(url)

    // Verificar MANUALMENTE códigos HTTP
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${response.statusText}`)
    }

    return await response.json()
  } catch (error) {
    console.error("❌ Error:", error.message)
  }
}

peticionSegura("https://api.example.com/usuarios")
```

---

## 🎓 Lo que aprendiste en esta sesión

✅ Síncrono vs Asíncrono  
✅ Callbacks: funciones como argumentos  
✅ Promises: manejo de operaciones futuras  
✅ Async/Await: sintaxis moderna y limpia  
✅ Fetch API: hacer peticiones HTTP  
✅ Manejo de errores con try/catch  

---

## 🚀 Próximo paso

[➡️ SESIÓN 8: Algoritmos y Estructuras de Datos](./08-algoritmos.md)

**En la próxima sesión aprenderás recursión, complejidad algorítmica y problemas clásicos.**
