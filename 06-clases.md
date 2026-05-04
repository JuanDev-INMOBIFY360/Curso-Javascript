# 🏗️ SESIÓN 6: OBJETOS AVANZADOS Y CLASES

> Aprenderás programación orientada a objetos con clases, herencia, getters y campos privados.

---

## Capítulo 11: Clases

### 💡 ¿Qué es una clase?

Una clase es una **plantilla** para crear objetos similares. Es como un **molde que usas para hacer muchas galletas iguales**.

### 🍪 Analogía:

```
Molde de galletas = Clase
    ↓
Galleta 1, Galleta 2, Galleta 3 = Objetos (instancias)
```

---

### 🔧 Definir y usar una clase

```javascript
// 1. Definir la clase
class Persona {
  constructor(nombre, edad) {
    this.nombre = nombre
    this.edad = edad
  }

  saludar() {
    console.log(`Hola, soy ${this.nombre}`)
  }
}

// 2. Crear objetos a partir de la clase (instancias)
const persona1 = new Persona("Ana", 25)
const persona2 = new Persona("Luis", 30)

// 3. Usar los objetos
persona1.saludar()  // "Hola, soy Ana"
persona2.saludar()  // "Hola, soy Luis"

console.log(persona1.nombre)  // "Ana"
console.log(persona2.edad)    // 30
```

### 📌 El método `constructor()`

Se ejecuta automáticamente cuando usas `new`. Aquí **inicializas las propiedades**.

```javascript
class Auto {
  constructor(marca, modelo) {
    this.marca = marca
    this.modelo = modelo
    this.velocidad = 0  // propiedades iniciales
  }
}

const miAuto = new Auto("Toyota", "Corolla")
console.log(miAuto.marca)   // "Toyota"
console.log(miAuto.velocidad)  // 0
```

---

### 🧬 Herencia (extends)

Una clase **hereda** (copia) propiedades y métodos de otra clase.

#### 📖 Analogía:

```
Clase Animal (padre)
  - respirar()
  - moverse()
    ↓
Clase Perro (hijo) hereda todo
  + ladrar()  (algo nuevo que solo hace Perro)
```

---

### 🐶 Ejemplo: Animal → Perro

```javascript
// Clase PADRE (general)
class Animal {
  constructor(nombre) {
    this.nombre = nombre
  }

  respirar() {
    console.log(`${this.nombre} está respirando`)
  }
}

// Clase HIJO (específica, hereda de Animal)
class Perro extends Animal {
  constructor(nombre, raza) {
    super(nombre)  // llama al constructor del padre
    this.raza = raza  // propiedad nueva del Perro
  }

  ladrar() {
    console.log(`${this.nombre} dice: ¡Guau!`)
  }
}

// Crear un perro
const firulais = new Perro("Firulais", "Labrador")

// Métodos heredados del padre
firulais.respirar()  // "Firulais está respirando" ✅

// Métodos propios del hijo
firulais.ladrar()    // "Firulais dice: ¡Guau!" ✅

console.log(firulais.nombre)  // "Firulais" (del padre)
console.log(firulais.raza)    // "Labrador" (del hijo)
```

#### 🎯 `super()` significa:

"Llama al constructor de la clase padre"

```javascript
class Vehiculo {
  constructor(marca) {
    this.marca = marca
  }
}

class Coche extends Vehiculo {
  constructor(marca, puertas) {
    super(marca)    // ← Llama al constructor de Vehiculo
    this.puertas = puertas
  }
}

const auto = new Coche("Ford", 4)
console.log(auto.marca)   // "Ford"
console.log(auto.puertas) // 4
```

---

### 🔐 Getters (leer propiedades controladas)

Permiten **leer una propiedad** con lógica adicional.

```javascript
class Cuenta {
  constructor(saldo) {
    this._saldo = saldo  // _ indica "no accedas directamente"
  }

  // Getter: se accede como propiedad, SIN paréntesis
  get saldo() {
    console.log("Accediendo al saldo...")
    return this._saldo
  }
}

const miCuenta = new Cuenta(1000)
console.log(miCuenta.saldo)  // "Accediendo al saldo..." → 1000
```

#### 📌 Diferencia importante:

```javascript
// Getter: NO usas paréntesis
console.log(miCuenta.saldo)    // ✅ Acceso como propiedad

// Método normal: sí usas paréntesis
console.log(miCuenta.getSaldo())  // ✅ Acceso como método
```

---

### ✏️ Setters (escribir propiedades controladas)

Permiten **modificar una propiedad** con validación.

```javascript
class Cuenta {
  constructor(saldo) {
    this._saldo = saldo
  }

  get saldo() {
    return this._saldo
  }

  // Setter: permite validar antes de cambiar
  set saldo(nuevoSaldo) {
    if (nuevoSaldo < 0) {
      console.error("❌ No se puede tener saldo negativo")
      return
    }
    this._saldo = nuevoSaldo
    console.log(`✅ Saldo actualizado a ${nuevoSaldo}`)
  }
}

const miCuenta = new Cuenta(1000)
console.log(miCuenta.saldo)   // 1000

miCuenta.saldo = 500          // "✅ Saldo actualizado a 500"
console.log(miCuenta.saldo)   // 500

miCuenta.saldo = -500         // "❌ No se puede tener saldo negativo"
console.log(miCuenta.saldo)   // 500 (no cambió)
```

#### 🎯 ¿Por qué usar setters?

**Control y validación:**

```javascript
class Edad {
  constructor(edad) {
    this._edad = edad
  }

  get edad() {
    return this._edad
  }

  set edad(nuevaEdad) {
    if (nuevaEdad < 0 || nuevaEdad > 150) {
      console.error("❌ Edad inválida")
      return
    }
    this._edad = nuevaEdad
  }
}

const persona = new Edad(25)
persona.edad = 30    // ✅ Válido
persona.edad = -5    // ❌ Rechazado
persona.edad = 200   // ❌ Rechazado
```

---

### 🔒 Campos privados (con #)

Hace que una propiedad **NO sea accesible** desde fuera de la clase.

```javascript
class Banco {
  #saldo = 0  // campo privado (comienza con #)

  constructor(saldoInicial) {
    this.#saldo = saldoInicial
  }

  // Método público para acceder
  obtenerSaldo() {
    return this.#saldo
  }

  // Método público para modificar
  depositar(cantidad) {
    if (cantidad <= 0) {
      console.error("❌ Cantidad debe ser positiva")
      return
    }
    this.#saldo += cantidad
    console.log(`✅ Depósito de ${cantidad} realizado`)
  }
}

const miBanco = new Banco(1000)
console.log(miBanco.obtenerSaldo())  // 1000 ✅

miBanco.depositar(500)               // "✅ Depósito de 500 realizado"
console.log(miBanco.obtenerSaldo())  // 1500 ✅

console.log(miBanco.#saldo)          // ❌ Error: campo privado
miBanco.#saldo = -9999               // ❌ Error: no se puede acceder
```

#### 💡 Ventajas de campos privados:

1. **Seguridad**: No puedes cambiar el valor directamente
2. **Control**: Solo cambias a través de métodos validados
3. **Mantenimiento**: Puedes cambiar la implementación sin afectar el código externo

---

### 📊 Comparación: Constructor vs Getter vs Setter

```javascript
class Usuario {
  constructor(nombre) {
    this.nombre = nombre
  }

  // Getter: leer una propiedad transformada
  get nombreMayusculas() {
    return this.nombre.toUpperCase()
  }

  // Setter: escribir con validación
  set nombre(nuevoNombre) {
    if (nuevoNombre.length < 3) {
      console.error("Nombre muy corto")
      return
    }
    this.nombre = nuevoNombre
  }
}

const usuario = new Usuario("Ana")
console.log(usuario.nombre)           // "Ana"
console.log(usuario.nombreMayusculas) // "ANA" (getter)
usuario.nombre = "Lu"                 // Error: muy corto (setter)
```

---

## 🎓 Lo que aprendiste en esta sesión

✅ Qué son clases y por qué usarlas  
✅ Constructor: inicializar propiedades  
✅ Herencia: extends y super  
✅ Getters: leer propiedades con lógica  
✅ Setters: escribir propiedades con validación  
✅ Campos privados: proteger datos con #  

---

## 🚀 Próximo paso

[➡️ SESIÓN 7: Asincronía](./07-asinconia.md)

**En la próxima sesión aprenderás a trabajar con operaciones lentas: callbacks, promises y async/await.**
