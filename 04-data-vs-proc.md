# 4. Pasos DATA vs Pasos PROC

[← Volver al inicio](./index.html)

## ¿Qué diferencia hay entre pasos DATA y pasos PROC?

En SAS existen **dos tipos fundamentales** de pasos que realizan funciones completamente diferentes:

- **Paso DATA**: Para **crear, modificar y transformar** datos
- **Paso PROC**: Para **analizar, procesar y mostrar** datos

Piénsalo así: paso DATA = "cocinar los ingredientes", paso PROC = "presentar el plato terminado".

> 💡 **Nota importante**: Aunque la mayoría de procedimientos (PROC) solo analizan o muestran datos sin modificarlos, **PROC SQL** es una excepción que usa lenguaje SQL y permite crear datasets y calcular nuevas variables, combinando lo mejor de ambos mundos. 

## 🔨 Paso DATA - El constructor de datos

### ¿Cuándo usar paso DATA?

- Crear nuevos datasets
- Leer datos desde archivos externos
- Calcular nuevas variables
- Filtrar observaciones
- Transformar y limpiar datos
- Combinar múltiples datasets

### Estructura básica:
```sas
data nombre_dataset;
    /* Instrucciones para manipular datos */
    input variables;
    /* o */
    set dataset_existente;
    /* Transformaciones, cálculos, filtros... */
run;
```

### Ejemplos prácticos de paso DATA:

#### 1) Crear dataset desde cero:
```sas
data asegurados;
    length Nombre $20 Poliza $15;
    input Nombre $ Poliza $ Prima;
    datalines;
    Juan Vida 35000
    Ana Salud 42000
    Luis Accidentes 38000
    ;
run;
```

#### 2) Calcular nuevas variables:
```sas
data asegurados_ampliado;
    set asegurados;
    Prima_Anual = Prima * 12;
    if Prima > 40000 then Valor = "Alto";
    else Valor = "Medio";
run;
```

#### 3) Filtrar datos:
```sas
data polizas_vida;
    set asegurados;
    where Poliza = "Vida";
run;
```

#### 4) Leer archivo externo:
```sas
data siniestros;
    infile "C:\datos\siniestros.csv" dlm="," firstobs=2;
    input Fecha :date9. Poliza $ Importe;
    format Fecha date9.;
run;
```

## 📊 Paso PROC - Analizando datos

### ¿Cuándo usar un paso PROC?

- Mostrar datos (tablas, reportes)
- Calcular estadísticas
- Crear gráficos
- Realizar análisis estadísticos
- Exportar resultados
- Obtener información sobre datasets

### Estructura básica:
```sas
proc nombre_procedimiento data=dataset;
    /* Opciones del procedimiento */
run;
```

### Ejemplos prácticos de un paso PROC:

#### 1) Mostrar datos:
```sas
proc print data=asegurados;
    title "Listado de Asegurados";
run;
```
<img width="233" height="137" alt="image" src="https://github.com/user-attachments/assets/a1b2ef16-8e67-4e11-9632-c3a1d478e4d4" />


#### 2) Estadísticas básicas:
```sas
proc means data=asegurados;
    var Prima;
    title "Estadísticas de Primas";
run;
```
<img width="288" height="148" alt="image" src="https://github.com/user-attachments/assets/28e549fd-ab3e-42d5-a354-3fd603f62282" />


#### 3) Tablas de frecuencia:
```sas
proc freq data=asegurados;
    tables Poliza;
    title "Distribución por Tipo de Póliza";
run;
```
<img width="388" height="165" alt="image" src="https://github.com/user-attachments/assets/12ad0083-09c0-4722-ae84-08ba566b7ed8" />


#### 4) Información del dataset:
```sas
proc contents data=asegurados;
run;
```
<img width="225" height="123" alt="image" src="https://github.com/user-attachments/assets/5d82a6d2-eb63-4138-ae55-85bb43937201" />


#### 5) Exportar a Excel:
```sas
proc export data=asegurados
    outfile="C:\resultados\asegurados.xlsx"
    dbms=xlsx replace;
run;
```

## ⚠️ Excepción importante: PROC SQL

**PROC SQL** es un caso especial que combina características de ambos mundos:

- ✅ **Puede crear datasets** con `CREATE TABLE`
- ✅ **Puede calcular nuevas variables**
- ✅ **Puede filtrar y transformar datos**
- ✅ **También puede solo consultar** sin crear nada

### Ejemplos de PROC SQL creando/modificando:
```sas
/* Crear tabla con cálculos */
proc sql;
    create table asegurados_sql as
    select Nombre,
           Poliza,
           Prima,
           Prima * 1.10 as Prima_Aumentada,
           case 
               when Prima > 40000 then "Alto"
               else "Medio"
           end as Valor
    from asegurados;
quit;
```
<img width="744" height="130" alt="image" src="https://github.com/user-attachments/assets/2d7bb030-47fd-41c5-80d2-a9f04b2b3d00" />

```sas
/* Resumen agrupado (crear nueva tabla) */
proc sql;
    create table primas_por_poliza as
    select Poliza,
           count(*) as Num_Asegurados,
           sum(Prima) as Total_Primas,
           avg(Prima) as Prima_Media
    from asegurados
    group by Poliza;
quit;
```
<img width="972" height="128" alt="image" src="https://github.com/user-attachments/assets/c588abe9-ab51-4659-b65f-95e0c5b66bac" />


### ¿Cuándo usar PROC SQL vs paso DATA?

**Usa PROC SQL cuando:**
- Necesites hacer agregaciones (SUM, AVG, COUNT por grupos)
- Trabajes con múltiples tablas (JOINs)
- Vengas de otros lenguajes SQL
- Necesites filtros complejos con subconsultas

**Usa paso DATA cuando:**
- Necesites procesamiento fila por fila
- Trabajes con arrays
- Necesites lógica condicional compleja (IF-THEN-ELSE múltiples)
- Transformaciones específicas de SAS

Ambos son igualmente válidos, yo suelo trabajar con ambos, ¡elige el que te resulte más cómodo!

## ⚖️ Comparación directa

| Aspecto | Paso DATA | Paso PROC (general) | PROC SQL |
|---------|-----------|---------------------|----------|
| **Propósito** | Construir/modificar | Analizar/mostrar | Consultar/crear |
| **Resultado** | Nuevo dataset | Salida/reporte | Dataset o reporte |
| **Modifica datos** | ✅ Sí | ❌ No | ✅ Sí |
| **Crea datasets** | ✅ Sí | ❌ No* | ✅ Sí |
| **Genera reportes** | ❌ No | ✅ Sí | ✅ Sí |
| **Sintaxis** | Específica SAS | Específica SAS | SQL estándar |

*Excepto PROC SQL, PROC TRANSPOSE, PROC SUMMARY y algunos otros.

## 🔄 Flujo típico de trabajo
```sas
/* 1) Paso DATA: Crear los datos base */
data ventas;
    input Fecha :date9. Producto $ Importe Territorial $;
    format Fecha date9.;
    datalines;
    15JAN2026 Vida 1200 Norte
    20JAN2026 Accidentes 25 Sur
    25JAN2026 Salud 1350 Norte
    ;
run;

/* 2) Paso DATA: Transformar y calcular */
data ventas_procesadas;
    set ventas;
    Mes = month(Fecha);
    Trimestre = ceil(Mes/3);
    if Importe > 1000 then Valor = "Alto";
    else Valor = "Bajo";
run;

/* 3) Paso PROC: Analizar */
proc means data=ventas_procesadas;
    class Valor;
    var Importe;
    title "Análisis de Ventas por Valor";
run;

/* 4) Paso PROC: Mostrar resultados */
proc print data=ventas_procesadas;
    title "Tabla de Datos";
run;
```
<img width="424" height="301" alt="image" src="https://github.com/user-attachments/assets/06d70198-e038-4c71-a42f-f83cfad41530" />


### Alternativa con PROC SQL:
```sas
/* Opción B: PROC SQL (mismo resultado que paso DATA en el paso de transformar y calcular) */
proc sql;
    create table ventas_procesadas as
    select *,
           month(Fecha) as Mes,
           ceil(calculated Mes/3) as Trimestre,
           case 
               when Importe > 1000 then "Alto"
               else "Bajo"
           end as Valor
    from ventas;
quit;

/* Continuar con análisis */
proc means data=ventas_procesadas;
    class Valor;
    var Importe;
    title "Análisis de Ventas por Valor";
run;
```

## 🎯 Ejemplos combinados prácticos

### Ejemplo 1: Análisis de primas por segmento
```sas
/* Paso DATA: Segmentar asegurados */
data asegurados_segmentados;
    set asegurados;
    length Segmento $10;  /* Definir longitud antes de asignar valores */
    if Prima < 30000 then Segmento = "Bajo";
    else if Prima < 50000 then Segmento = "Medio";
    else Segmento = "Alto";
run;
```
<img width="977" height="132" alt="image" src="https://github.com/user-attachments/assets/c5500201-6353-4832-b4b6-5e79a0f77809" />

```sas
/* Paso PROC: Estadísticas por segmento */
proc means data=asegurados_segmentados;
    class Segmento;
    var Prima;
    title "Análisis de Primas por Segmento";
run;
```
<img width="419" height="148" alt="image" src="https://github.com/user-attachments/assets/8baac92e-2d42-4bce-ad4b-18be056750f4" />

### Ejemplo 2: Resumen de siniestralidad por territorio
```sas
/* PROC SQL: Agrupar siniestros por territorio */
proc sql;
    create table siniestros_territorio as
    select Territorial, 
           sum(Importe) as Total_Siniestros,
           count(*) as Num_Siniestros
    from ventas
    group by Territorial;
quit;
```
<img width="975" height="104" alt="image" src="https://github.com/user-attachments/assets/418ae269-326c-489c-aecc-cb4b61726738" />

```sas
/* Paso PROC: Crear gráfico */
proc sgplot data=siniestros_territorio;
    vbar Territorial / response=Total_Siniestros;
    title "Siniestralidad Total por Territorio";
run;
```
<img width="646" height="496" alt="image" src="https://github.com/user-attachments/assets/b5df41be-c84d-421e-86d8-f33d9e53ef55" />


## 🧠 Qué usar en cada caso

### Pregúntate:

**¿Necesito modificar, crear o transformar datos?**
→ **Paso DATA o PROC SQL**

**¿Quiero ver, analizar o reportar datos existentes?**
→ **Paso PROC**

### Ejemplos de decisión:

- "Quiero crear una variable de segmento de prima" → **Paso DATA o PROC SQL**
- "Quiero ver la media de siniestros" → **PROC MEANS**
- "Quiero filtrar solo pólizas de Vida" → **Paso DATA o PROC SQL**
- "Quiero un gráfico de siniestralidad" → **PROC SGPLOT**
- "Quiero combinar datos de pólizas y siniestros" → **Paso DATA (MERGE) o PROC SQL (JOIN)**
- "Quiero exportar primas a Excel" → **PROC EXPORT**
- "Quiero agrupar y sumar primas por territorio" → **PROC SQL o PROC SUMMARY**

## ⚠️ Errores comunes

### 1) Confundir el propósito:
```sas
/* Erróneo: Intentar calcular en PROC (excepto SQL) */
proc print data=asegurados;
    Prima_Nueva = Prima * 1.1;  /* ¡ERROR! PROC PRINT no calcula variables nuevas */
run;

/* Correcto: Calcular en paso DATA, mostrar en paso PROC */
data asegurados_aumento;
    set asegurados;
    Prima_Nueva = Prima * 1.1;
run;

proc print data=asegurados_aumento;
    title "Primas con Aumento";
run;
```

### 2) Olvidar especificar DATA= en paso PROC:
```sas
/* Erróneo */
proc means;           /* ¿De qué dataset? */
    var Prima;
run;

/* Correcto */
proc means data=asegurados;
    var Prima;
run;
```

## 💡 Consejos prácticos

1. **Planifica el flujo**: Paso DATA para preparar → Paso PROC para analizar
2. **Un paso, una función**: No mezcles creación con análisis en el mismo paso
3. **Nombres descriptivos**: `asegurados_segmentados` es mejor que `temp1`
4. **Documenta**: Comenta qué hace cada paso
5. **Prueba incrementalmente**: Paso DATA → PROC PRINT → seguir transformando

## ⚡ Ejercicio práctico

Usando el dataset de asegurados:

1. **Paso DATA**: Crea una variable `Antiguedad` (asume que todos tienen 5 años de antigüedad base)
2. **Paso DATA**: Filtra asegurados con Prima > 35000  
3. **Paso PROC**: Calcula estadísticas de Prima para estos asegurados
4. **Paso PROC**: Muestra el listado final

## 🔗 Próxima guía

En la [Guía 5: Importar y exportar datos](./05-importar-exportar.html) aprenderemos a trabajar con archivos externos (CSV, Excel, etc.).

---

[← Volver al inicio](./index.html) | [Siguiente guía →](./05-importar-exportar.html)
