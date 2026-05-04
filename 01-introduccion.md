# 🚀 SESIÓN 1: INTRODUCCIÓN A LA PROGRAMACIÓN

> Aprenderás qué es la programación, cómo funciona JavaScript y escribirás tu primer programa.

---

## Capítulo 1: ¿Qué es la programación?

### 💡 ¿Qué es programar?

Imagina que le das instrucciones a un robot para que haga una tarea. La programación es exactamente eso: **darle instrucciones paso a paso a una computadora para que realice algo.**

### 🌍 Ejemplo del mundo real: Instrucciones para hacer un sándwich

```
1. Toma dos rebanadas de pan
2. Unta mayonesa en una rebanada
3. Coloca jamón y queso
4. Tapa con la otra rebanada
5. Sirve en un plato
```

### 🎮 En programación:

```javascript
// Instrucciones para saludar
let nombre = "Carlos"
console.log("Hola " + nombre)
// Resultado: "Hola Carlos"
```

---

### ❓ ¿Qué es JavaScript?

JavaScript es un lenguaje de programación que se usa principalmente para hacer **páginas web interactivas**. Lo usan miles de millones de personas todos los días sin saberlo.

### 🎯 ¿Por qué aprender JavaScript?

- ✅ Es el lenguaje de la web (todos los navegadores lo entienden)
- ✅ Es fácil de empezar (no necesitas instalar nada)
- ✅ Tiene mucha demanda laboral
- ✅ Puedes usarlo para: páginas web, aplicaciones móviles, videojuegos, servidores

### 🖥️ Dónde se ejecuta JavaScript

- En el navegador (Chrome, Firefox, Edge, Safari)
- En tu computadora (con Node.js)
- En servidores
- En aplicaciones móviles

---

### 🎬 Tu primer programa: "Hola Mundo"

El programa más famoso para empezar a programar:

```javascript
console.log("Hola Mundo")
```

#### 🔍 ¿Qué significa cada parte?

- `console.log()` → es una instrucción que dice **"muestra esto en la pantalla"**
- `"Hola Mundo"` → es el **texto** que quieres mostrar
- `;` → indica que **terminó la instrucción**

#### 🎯 Para probarlo:

1. Abre Google Chrome, Firefox o cualquier navegador
2. Presiona la tecla **F12**
3. Ve a la pestaña **"Console"**
4. Escribe `console.log("Hola Mundo")` y presiona **Enter**
5. ¡Verás que aparece "Hola Mundo" en la pantalla!

---

### ⏱️ Qué pasa al ejecutar código

La computadora lee tu código **línea por línea**, de **arriba a abajo**, y va ejecutando cada instrucción en orden.

```javascript
console.log("Primero")   // 1. Se ejecuta primero
console.log("Segundo")   // 2. Se ejecuta segundo
console.log("Tercero")   // 3. Se ejecuta tercero

// En la consola verás:
// Primero
// Segundo
// Tercero
```

**Recuerda:** El orden es muy importante en programación.

---

## Capítulo 2: Algoritmos

### 🧠 ¿Qué es un algoritmo?

Un algoritmo es una **serie de pasos ordenados para resolver un problema**. Es como una receta de cocina.

### ☕ Ejemplo cotidiano: Preparar café

```
Paso 1: Calentar agua
Paso 2: Poner café en una taza
Paso 3: Verter agua caliente
Paso 4: Revolver
Paso 5: Servir
```

Cada paso tiene un propósito y deben hacerse en orden.

### 💻 Ejemplo en programación: Encontrar el número más grande

```javascript
// Algoritmo: encuentra el número más grande de una lista
const numeros = [3, 7, 1, 9, 2]
let maximo = 0

for (let i = 0; i < 5; i++) {
  if (numeros[i] > maximo) {
    maximo = numeros[i]
  }
}

console.log(maximo) // 9
```

**¿Qué hace?**
1. Empieza con `maximo = 0`
2. Compara cada número con el máximo actual
3. Si es más grande, lo guarda
4. Al final, imprime el número más grande

---

### ✨ Características de un buen algoritmo

| Característica | Explicación |
|---|---|
| **Preciso** | Cada paso debe estar claramente definido |
| **Finito** | Debe terminar en algún momento |
| **Eficiente** | No debe hacer pasos innecesarios |

### ❌ Algoritmo malo (demora mucho):
Para saber si un número es par, sumarlo consigo mismo 1000 veces

### ✅ Algoritmo bueno (rápido):
Si el número dividido por 2 da resto 0 → es par

```javascript
// Algoritmo malo
let numero = 10
let suma = 0
for (let i = 0; i < 1000; i++) {
  suma += numero
}
// Resultado después de 1000 operaciones

// Algoritmo bueno
if (numero % 2 === 0) {
  console.log("Es par")
}
// Resultado en 1 operación
```

---

## 🎓 Lo que aprendiste en esta sesión

✅ Qué es la programación  
✅ Por qué JavaScript es importante  
✅ Cómo ejecutar tu primer programa  
✅ Qué es un algoritmo  
✅ La diferencia entre algoritmos buenos y malos  

---

## 🚀 Próximo paso

[➡️ SESIÓN 2: Conceptos Básicos](./02-conceptos-basicos.md)

**En la próxima sesión aprenderás sobre variables y tipos de datos.**
