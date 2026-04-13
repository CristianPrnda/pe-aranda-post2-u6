# spaghetti-lab

**Unidad 6 — Post-Contenido 2**  
Curso: Patrones de Diseño de Software  
Universidad de Santander (UDES) — Ingeniería de Sistemas  
Estudiante: Cristian Alonso Peñaranda Parra  
Código: 02230131010

---

## Descripcion

Este laboratorio identifica y elimina **Spaghetti Code** en un sistema de procesamiento de pedidos, aplicando el **patron Strategy** para encapsular las reglas de descuento y el **patron Command** para desacoplar las operaciones, reduciendo la complejidad ciclomatica del metodo principal y mejorando la testabilidad del sistema.

---

## Antipatron identificado: Spaghetti Code

La clase `ProcesadorPedidos` original contenia un metodo `procesarPedido` con **6 niveles de anidamiento** y multiples responsabilidades mezcladas:

```
procesarPedido()
 └── if (tipo != null)                          // nivel 1
      └── if (tipo.equals("VIP"))               // nivel 2
           └── if (total > 1000)                // nivel 3
                └── if (promo.equals("VIPEXTRA"))  // nivel 4
```

Problemas identificados en el codigo original:
- Logica de descuento mezclada con logica de notificacion
- Imposible agregar un nuevo tipo de cliente sin modificar el metodo principal (viola OCP)
- Alta complejidad ciclomatica: dificil de probar y mantener
- Duplicacion de condiciones sobre `promo` en multiples ramas

---

## Patrones aplicados

### Strategy — encapsular reglas de descuento

Cada tipo de cliente tiene su propia clase de estrategia con una unica responsabilidad:

| Clase | Tipo de cliente | Descuento maximo |
|---|---|---|
| `DescuentoVIP` | VIP | 45% |
| `DescuentoPremium` | PREMIUM | 20% |
| `DescuentoEstandar` | ESTANDAR | 8% |

La interfaz `EstrategiaDescuento` define el contrato. El `SelectorEstrategia` actua como unico punto de decision para elegir la estrategia correcta segun el tipo de cliente.

### Command — desacoplar operaciones

`ComandoProcesarPedido` encapsula la operacion completa de procesamiento. El `Main` crea un comando por pedido y los ejecuta en cadena, sin conocer los detalles internos del calculo.

---

## Comparacion antes y despues

| Aspecto | Spaghetti Code | Refactorizado |
|---|---|---|
| Niveles de anidamiento | 6 | 2 |
| Clases involucradas | 1 | 7 |
| Agregar nuevo tipo de cliente | Modificar metodo existente | Crear nueva clase |
| Testabilidad | Baja (todo acoplado) | Alta (cada estrategia es independiente) |
| Principio OCP | Violado | Cumplido |

---

## Estructura del proyecto

```
penaranda-post2-u6/
└── spaghetti-lab/
    ├── pom.xml
    ├── capturas/
    │   ├── antes.png      <- salida con ProcesadorPedidos (Spaghetti Code)
    │   └── despues.png    <- salida con Strategy + Command
    └── src/
        └── main/
            └── java/
                └── com/universidad/antipatrones/
                    ├── Pedido.java
                    ├── ProcesadorPedidos.java      <- Spaghetti Code original
                    ├── EstrategiaDescuento.java    <- interfaz Strategy
                    ├── DescuentoVIP.java
                    ├── DescuentoPremium.java
                    ├── DescuentoEstandar.java
                    ├── ComandoPedido.java          <- interfaz Command
                    ├── ComandoProcesarPedido.java
                    ├── SelectorEstrategia.java
                    └── Main.java
```

---

## Como ejecutar el proyecto

### Requisitos
- Java 17 o superior
- Maven 3.8+

### Pasos

```bash
# Clonar el repositorio
git clone https://github.com/CristianPrnda/penaranda-post2-u6.git
cd penaranda-post2-u6/spaghetti-lab

# Compilar
mvn compile

# Ejecutar
mvn exec:java
```

### Salida esperada

```
Procesando pedido: P001
  Estrategia: VIP | Descuento: 45%
  Total final: $660.00
  [ALERTA] Pedido de alto valor: P001
Pedido P001 procesado.
Procesando pedido: P002
  Estrategia: VIP | Descuento: 30%
  Total final: $420.00
Pedido P002 procesado.
Procesando pedido: P003
  Estrategia: PREMIUM | Descuento: 15%
  Total final: $255.00
Pedido P003 procesado.
Procesando pedido: P004
  Estrategia: ESTANDAR | Descuento: 8%
  Total final: $138.00
Pedido P004 procesado.
Procesando pedido: P005
  Estrategia: ESTANDAR | Descuento: 0%
  Total final: $80.00
Pedido P005 procesado.
```

---

## Evidencia de ejecucion

### Antes de refactorizar (Spaghetti Code)
![Antes](capturas/antes.png)

### Despues de refactorizar (Strategy + Command)
![Despues](capturas/despues.png)

---

## Checkpoints cumplidos

- El proyecto compila sin errores con `mvn compile`
- La clase `ProcesadorPedidos` con Spaghetti Code esta en el primer commit
- Existe la interfaz `EstrategiaDescuento` con 3 implementaciones: `DescuentoVIP`, `DescuentoPremium`, `DescuentoEstandar`
- Existe la interfaz `ComandoPedido` con la implementacion `ComandoProcesarPedido`
- Existe `SelectorEstrategia` como unico punto de decision
- El metodo con 6 niveles de anidamiento fue eliminado
- La salida del Main refactorizado es equivalente al Spaghetti Code original
- El repositorio tiene minimo 3 commits descriptivos