# ⭐ Capa Silver — Definición Oficial de KPIs  
Proyecto: CNH – Data Lake (DatAlquemy)  
Versión: Silver_KPIs_v1.1  
Fecha: 2025-11-XX  
Autor: Dr. Emmanuel Pérez Cabrera  

---

# 🎯 Propósito de la Capa Silver
La capa **Silver** consolida petróleo + gas mediante un modelo unificado diario, aplicando reglas de negocio, validaciones y saneamiento.  
Es la base para la capa Gold y para análisis operativos de BI.

---

# 🧩 1. KPIs de Unificación (OIL + GAS)

### **1.1 kpi_sv_full_outer_join_ok**  
Valida que la combinación FULL OUTER JOIN entre OIL y GAS se aplique correctamente sobre las llaves:  
`fecha, cuenca, ubicacion, campo, operador`.

### **1.2 kpi_sv_fechas_coalesced_correctamente**  
Registra que el campo `fecha` resulte siempre poblado vía COALESCE.

---

# 🛡️ 2. KPIs de Integridad de Datos

### **2.1 kpi_sv_integridad_pk**  
Confirma integridad de la Primary Key en Silver:  
`fecha + cuenca + ubicacion + campo + operador`.

### **2.2 kpi_sv_rechazo_negativos**  
Verifica que columnas de producción nunca admitan valores negativos  
(`petroleo_mbd`, `gas_mmpcd`, `liquidos_mbd`, `condensado_mbd`).

### **2.3 kpi_sv_nulos_resueltos_por_coalesce**  
Garantiza que valores nulos en medidas se reemplacen por 0 solo donde aplica.

---

# 📅 3. KPIs de Rango Temporal

### **3.1 kpi_sv_rango_temporal_valido**  
Silver solo acepta fechas dentro del rango:  
**1960-01-01 → 2025-01-01**

---

# 📈 4. KPIs de Métricas Diarias (del plan original)

### **4.1 produccion_petroleo_mbd_dia**  
Producción diaria de petróleo en mbd.

### **4.2 produccion_gas_mmpcd_dia**  
Producción diaria de gas en mmpcd.

### **4.3 produccion_condensado_mbd_dia**  
Producción diaria de condensado.

### **4.4 total_liquidos_equivalentes**  
Suma de: petróleo + condensado + líquidos.

### **4.5 produccion_por_operador_dia**  
Métrica diaria total agregada por operador.

### **4.6 produccion_por_cuenca_dia**  
Total diario agregado por cuenca.

---

# 🧠 5. KPIs de Optimización Física

### **5.1 kpi_sv_partitioning_ok**  
Valida partición por fecha en el modelo conformado.

### **5.2 kpi_sv_clustering_ok**  
Valida clustering por `campo` y `operador`.

---

# 📜 6. KPIs de Reglas del Negocio (Históricos vs Modernos)

### **6.1 kpi_sv_ceros_historicos_mantenidos**  
Años anteriores a 1975 aceptan valores 0 sin filtrarlos.

### **6.2 kpi_sv_ceros_modernos_filtrados_correctamente**  
Filtra ceros modernos no válidos aplicando la regla:  
*“exclude_only_if_value_is_zero_and_not_historic”*.

---

# ✔ Estado  
Este documento está **alineado 100%** con el contrato técnico `silver_cnh_v1.json` versión 1.0.  
Las desalineaciones del plan original han sido corregidas e integradas.

