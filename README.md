# 🛠️ Zero-Downtime Migrations Playbook

> Colección de patrones, métricas y guías prácticas para modernizar esquemas de base de datos y lógica de negocio críticas **sin detener la operación**.

## 🚦 ¿Qué problema resuelve este repo?
Todo desarrollador senior se ha encontrado con "La Tabla Única" (OTLT), una columna `type` que mezcla peras con manzanas, o una lógica de permisos tan enredada que da miedo tocarla. Este repositorio documenta **cómo desenredar ese cableado sin que el sistema se caiga**.

## 📂 Estructura del Conocimiento
Cada carpeta contiene un caso de estudio completo:

### 1. [Migración de Tabla Mixta a RBAC](./rbac-migration/)
- **Problema:** Una sola tabla contiene `(id, type, name, user_id)` para roles y permisos.
- **Solución:** Implementación de RBAC (NIST) con `users`, `roles`, `permissions`.
- **Estrategia:** Strangler Fig Pattern + Dual Writes + Feature Flags.
- **Métricas de Acoplamiento:** Cómo usar `grep`, `LCOM4` y grafos de dependencia para medir el riesgo.

### 2. [Particionamiento de Tablas Históricas](./table-partitioning/) *(Futuro)*
- **Problema:** Tabla de `logs` con 500M de filas que relentiza todo.
- **Solución:** Particionamiento por rango sin bloquear la tabla principal.

## 📚 Principios Rectores
- **Nunca borres la tabla vieja en el primer despliegue.**
- **Mide el acoplamiento antes de mover un dedo.**
- **Siempre debe existir un "Kill Switch" (Feature Flag).**

## 🤝 Contribuciones
¿Te enfrentaste a una migración similar? Abre un PR con tu "Receta Quirúrgica".