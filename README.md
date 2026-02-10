# Actividad 3 - Sistema Bancario Legacy (Vector y sincronización)

**Autor:** Larry David Botia Contreras  
**Tecnología:** Java (JDK) + VS Code  
**Tema:** `java.util.Vector`, `ArrayList` y concepto de `synchronized` (Thread-Safe)

---

## Descripción del problema

Un sistema bancario antiguo (legacy) necesita guardar logs de transacciones críticas.  
Como pueden existir varios hilos escribiendo al mismo tiempo, se requiere una estructura **segura para hilos (Thread-Safe)**, aunque sea más lenta.

---

## ¿Qué se hizo en esta actividad?

### 1) Se usó `Vector<String>` para el log
- Se creó un `Vector<String>` llamado `logTransacciones`.
- Se eligió **Vector** porque sus métodos son **`synchronized`**, entonces evita problemas cuando varios hilos intentan usarlo al tiempo.
- Esto es más seguro, pero puede ser más lento (overhead del bloqueo).

### 2) Se agregaron 5 mensajes simulados
- Se usó `.add()` para guardar 5 logs de ejemplo como:
  - Depósito aprobado
  - Retiro aprobado
  - Transferencia realizada, etc.

### 3) Se comparó el costo de rendimiento
- Se midió el tiempo de insertar **1,000,000** elementos en:
  - `Vector` (con sincronización)
  - `ArrayList` (sin sincronización)
- Esto sirve para evidenciar que **Vector puede tardar más** por el bloqueo interno.

---

## Estructura del proyecto

Este proyecto está separado en 2 archivos:

- `RegistroBancario.java`  
  Aquí está el `Vector<String>`, los 5 logs simulados y el método de comparación de tiempos.

- `SistemaBancarioLegacy.java`  
  Tiene el `main` y se encarga de crear el objeto `RegistroBancario` y ejecutar todo.

---

## ¿Por qué Vector y no ArrayList?

- **Vector** es Thread-Safe porque sus métodos son **`synchronized`**.  
  Eso significa que si un hilo está escribiendo, otro hilo debe esperar.

- **ArrayList** es más rápido, pero **no es synchronized** por defecto.  
  En un sistema bancario, es más importante que el registro no se dañe, por eso se prefiere Vector en este caso.
