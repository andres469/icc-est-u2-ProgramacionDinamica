# Análisis de Algoritmos: Sucesión de Fibonacci

Este proyecto implementa y compara tres enfoques algorítmicos para resolver el problema de Fibonacci, demostrando la evolución desde la recursión simple hasta la **Programación Dinámica**.

## 🚀 Comparativa de Implementaciones

### 1. Recursión Simple (Brute Force)
Es la forma más directa pero menos eficiente. Se basa en la técnica de "Divide y Vencerás".
- **Método:** `fibonacci(int n)`
- **Complejidad Temporal:** $O(2^n)$ - Exponencial.
- **Complejidad Espacial:** $O(n)$ - Debido a la profundidad de la pila de llamadas.
- **Análisis:** Realiza una cantidad masiva de cálculos duplicados. Para $n=47$, el programa tardaría minutos en completar la ejecución.



### 2. Top-Down (Memoización)
Es una técnica de **Programación Dinámica** que optimiza la recursión mediante el almacenamiento de resultados previos.
- **Método:** `fubonacciTD(int n)`
- **Complejidad Temporal:** $O(n)$ - Lineal.
- **Complejidad Espacial:** $O(n)$ - Almacena los resultados en un `HashMap`.
- **Análisis:** Solo calcula cada número de la serie una vez. Es extremadamente rápido comparado con la recursión simple, aunque consume memoria para el mapa y la pila de recursión.

### 3. Bottom-Up (Tabulación)
Es la forma más eficiente de **Programación Dinámica**. Resuelve el problema de forma iterativa, construyendo la solución desde los casos base hacia arriba.
- **Método:** `fibonacciBu(int n)`
- **Complejidad Temporal:** $O(n)$ - Lineal.
- **Complejidad Espacial:** $O(n)$ - Utiliza un arreglo para almacenar la tabla.
- **Análisis:** Es el enfoque más estable. Al ser iterativo, elimina el riesgo de un `StackOverflowError` que podría ocurrir en versiones recursivas con valores de $n$ muy grandes.



---

## 📊 Tabla de Eficiencia Teórica

| Característica | Recursivo | Top-Down (Memo) | Bottom-Up (Tab) |
| :--- | :--- | :--- | :--- |
| **Enfoque** | Divide y Vencerás | DP (Recursivo) | DP (Iterativo) |
| **Cálculos repetidos** | Sí (Muchos) | No | No |
| **Riesgo de Stack Overflow** | Alto | Medio | Nulo |
| **Tiempo para n=47** | Inviable (>5 min) | < 1 ms | < 1 ms |

---

## ⚠️ Notas Técnicas de Implementación
1. **Tipos de Datos:** Se utiliza `long` en lugar de `int` para los resultados, ya que $Fib(47) = 2,971,215,073$, lo cual supera el límite máximo de un entero de 32 bits ($2,147,483,647$).
2. **Medición de Tiempo:** El proyecto incluye métodos genéricos (`timeFunction` y `medirTIempo`) que aceptan interfaces funcionales `Callable` y `Supplier` para medir el rendimiento en nanosegundos y milisegundos.