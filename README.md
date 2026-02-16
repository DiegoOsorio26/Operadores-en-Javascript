# Operadores-en-Javascript
# Investigación: Operadores en JavaScript

## Introducción

Los operadores en JavaScript son símbolos especiales que permiten realizar operaciones sobre valores y variables. Son fundamentales para el desarrollo de programas, ya que permiten hacer cálculos, comparar datos, asignar valores y controlar la lógica del programa.

---

## 1. Operadores aritméticos

Se utilizan para realizar operaciones matemáticas básicas.

| Operador | Descripción | Ejemplo | Resultado |
|----------|------------|---------|----------|
| `+` | Suma | `5 + 3` | 8 |
| `-` | Resta | `5 - 3` | 2 |
| `*` | Multiplicación | `5 * 3` | 15 |
| `/` | División | `6 / 2` | 3 |
| `%` | Módulo (residuo) | `5 % 2` | 1 |
| `**` | Potencia | `2 ** 3` | 8 |
| `++` | Incremento | `x++` | x + 1 |
| `--` | Decremento | `x--` | x - 1 |

**Ejemplo:**

```javascript
let a = 10;
let b = 3;
console.log(a % b); // 1
```

---

## 2. Operadores de asignación

Sirven para asignar valores a las variables.

| Operador | Ejemplo | Equivale a |
|----------|--------|-----------|
| `=` | `x = 5` | Asignación simple |
| `+=` | `x += 3` | `x = x + 3` |
| `-=` | `x -= 3` | `x = x - 3` |
| `*=` | `x *= 3` | `x = x * 3` |
| `/=` | `x /= 3` | `x = x / 3` |
| `%=` | `x %= 3` | `x = x % 3` |
| `**=` | `x **= 2` | `x = x ** 2` |

**Ejemplo:**

```javascript
let x = 10;
x += 5; // x ahora vale 15
```

---

## 3. Operadores de comparación

Comparan valores y devuelven `true` o `false`.

| Operador | Descripción |
|----------|-------------|
| `==` | Igual (compara solo el valor) |
| `===` | Igual estricto (valor y tipo) |
| `!=` | Diferente |
| `!==` | Diferente estricto |
| `>` | Mayor que |
| `<` | Menor que |
| `>=` | Mayor o igual |
| `<=` | Menor o igual |

**Ejemplo:**

```javascript
console.log(5 === "5"); // false
```

> Se recomienda usar `===` porque compara tanto el valor como el tipo de dato.

---

## 4. Operadores lógicos

Permiten combinar condiciones.

| Operador | Nombre | Descripción |
|----------|--------|-------------|
| `&&` | AND | Verdadero si ambas condiciones son verdaderas |
| `||` | OR | Verdadero si al menos una condición es verdadera |
| `!` | NOT | Invierte el valor lógico |

**Ejemplo:**

```javascript
let edad = 20;
let tieneID = true;

if (edad >= 18 && tieneID) {
  console.log("Puede ingresar");
}
```

---

## 5. Operadores de cadena (strings)

Se utilizan para unir textos.

| Operador | Descripción |
|----------|-------------|
| `+` | Concatenación de cadenas |
| `+=` | Añadir texto a una cadena existente |

**Ejemplo:**

```javascript
let nombre = "Juan";
let saludo = "Hola " + nombre;
```

También se pueden usar **template strings**:

```javascript
let saludo = `Hola ${nombre}`;
```

---

## 6. Operador ternario

Es una forma abreviada de escribir una estructura `if-else`.

**Sintaxis:**

```javascript
condición ? valor_si_true : valor_si_false;
```

**Ejemplo:**

```javascript
let edad = 18;
let mensaje = edad >= 18 ? "Mayor de edad" : "Menor de edad";
```

---

## 7. Operadores de tipo

Sirven para identificar o verificar tipos de datos.

| Operador | Descripción |
|----------|-------------|
| `typeof` | Devuelve el tipo de dato |
| `instanceof` | Verifica si es instancia de un objeto |

**Ejemplo:**

```javascript
console.log(typeof 5); // "number"
```

---

## 8. Operadores modernos de JavaScript

### Nullish coalescing (`??`)

Devuelve el segundo valor si el primero es `null` o `undefined`.

```javascript
let nombre = null;
let usuario = nombre ?? "Invitado";
```

### Encadenamiento opcional (`?.`)

Evita errores al acceder a propiedades inexistentes.

```javascript
let usuario = {};
console.log(usuario.perfil?.edad);
```

---

## Conclusión

Los operadores en JavaScript son herramientas esenciales para manipular datos, evaluar condiciones y controlar el flujo de un programa. Dominar su uso permite escribir código más claro, eficiente y seguro.

---

## Autor

Investigación sobre operadores en JavaScript para fines académicos.
