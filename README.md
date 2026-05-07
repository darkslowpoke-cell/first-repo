# Sistema de Control de Versiones: Reporte Mensual de Logística

## 📋 Descripción del Proyecto
Este repositorio contiene la lógica, los scripts de extracción (ETL) y las consultas SQL necesarias para la generación del **Reporte Mensual de Logística y Procura**. El objetivo es garantizar la integridad de los indicadores clave de rendimiento (KPIs), la trazabilidad de los cambios en las fórmulas y la colaboración eficiente entre el equipo de logística y mantenimiento.

---

## 🛠️ Estructura del Repositorio

* **/sql**: Consultas optimizadas para la extracción de datos desde el ERP/SAP (ej. Compras, Inventarios, Mantenimiento).
* **/scripts**: Código en Python para la limpieza, transformación y carga de datos (Pandas/NumPy).
* **/docs**: Documentación técnica, diccionario de datos y guías de usuario para el cierre de mes.
* **/templates**: Plantillas base para la visualización de datos.

---

## 🚀 Flujo de Trabajo (Git Flow)

Para mantener la estabilidad del reporte, se utiliza el siguiente esquema de ramas:

1.  **`main`**: Versión estable y oficial. Solo se actualiza tras la aprobación de un cierre mensual.
2.  **`feature/nueva-metrica`**: Para el desarrollo de nuevos indicadores (ej. Optimización de presupuesto de repuestos).
3.  **`fix/correccion-logica`**: Para corregir errores detectados en fórmulas o filtros de datos.

### Pasos para realizar un cambio:
1. Crear una rama: `git checkout -b feature/nombre-cambio`
2. Realizar cambios y confirmar: `git commit -m "Descripción clara del cambio"`
3. Sincronizar con GitHub: `git push origin feature/nombre-cambio`
4. Abrir un **Pull Request** para revisión.

---

## 📊 KPIs Controlados
* **Lead Time de Proveedores:** Tiempo promedio desde la orden hasta la recepción.
* **Cumplimiento de Presupuesto:** Ejecución del gasto en mantenimiento y repuestos vs. lo planificado.
* **Índice de Rotación de Inventario:** Eficiencia en el movimiento de stock en almacén.
* **Ahorro en Compras:** Variación de precios negociados vs. precios históricos.

---

## ⚠️ Seguridad y Buenas Prácticas
* **Datos Sensibles:** Está estrictamente prohibido subir archivos `.csv` o `.xlsx` con datos reales de proveedores o costos al repositorio. Estos archivos deben estar listados en el `.gitignore`.
* **Mensajes de Commit:** Deben ser descriptivos (Ej: "Ajuste de fórmula para el cálculo de fletes en compras locales").
* **Tags:** Al finalizar cada cierre mensual, se debe crear una etiqueta de versión (Ej: `v2026.05`).

---

## 📝 Contacto
Para dudas sobre la lógica de extracción o acceso a las fuentes de datos, contactar al responsable de Datos del equipo de Logística.
