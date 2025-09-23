# 3. Librerías y datasets

[← Volver al inicio](./index.html)

## ¿Qué es una librería en SAS?

Una **librería** es como una carpeta donde SAS guarda tus tablas o datasets. Es la forma que tiene SAS de organizar y localizar tus datos. 

## 📂 Tipos de librerías

### 1) Librería WORK (temporal)

- Si no especificas librería, usa WORK para guardar cualquier tabla que generes.
- Cualquier tabla **se borra al cerrar SAS**, es útil para pruebas, consultas y tablas intermedias que no desees conservar.

```sas
/* Dos formas equivalentes de crear una tabla en WORK */
/* Implícita, sin añadir work antes de la tabla*/
data mi_dataset;                
  set sashelp.class(obs=5);
run;

/* Explícita */
data work.mi_dataset;           
  set sashelp.class(obs=5);
run;
```

### 2) Librerías permanentes

- **Permanentes**: los datos se guardan en disco.
- **Útil para**: datos importantes que quieras consultar posteriormente y análisis recurrentes.

## 🔧 Crear una librería permanente

> **Nota**: ajusta la ruta a tu sistema (Windows, Linux, etc.). En Windows, por ejemplo:

```sas
/* Paso 1: Asignar la librería */
libname milib "C:\MisProyectos\DatosSAS";  /* crea/usa la carpeta si existe */
```

```sas
/* Paso 2: Crear datasets en esa librería */
data milib.empleados;
  length nombre $20 departamento $20;
  input nombre $ departamento $ salario;
  datalines;
Juan Ventas 35000
Ana IT 42000
Luis RRHH 38000
;
run;

/* Paso 3: Usarlos más tarde (en otra sesión) */
libname milib "C:\MisProyectos\DatosSAS";

proc print data=milib.empleados;
  title "Datos guardados permanentemente";
run;
```

## 📋 Explorar librerías y datasets

### Ver todas las librerías asignadas (libref y ruta)

```sas
proc sql;
  select libname, path
  from dictionary.libnames
  order by libname;
quit;
```

(Muestra libref y ruta física de cada librería asignada.) 

### Ver los datasets de una librería concreta

```sas
/* Opción A: listado rápido sin detalles */
proc contents data=milib._all_ nods;
run;

/* Opción B: con PROC DATASETS (lista el "directorio" de la librería) */
proc datasets library=milib;
quit;
```

### Ver la estructura de un dataset

```sas
proc contents data=milib.empleados;
run;
```

**Resultado:**
```
Variables en MILIB.EMPLEADOS
#   Variable      Type  Len
1   nombre        Char   20
2   departamento  Char   20
3   salario       Num     8
```

## 🎯 Ejemplo práctico completo

```sas
/* 1) Crear/Asignar librería del proyecto */
libname proyecto "C:\Analisis2024";

/* 2) Dataset de ventas con fechas */
data proyecto.ventas_enero;
  input fecha :date9. producto $ ventas region $;
  format fecha date9.;
  datalines;
15JAN2024 Laptop 1200 Norte
20JAN2024 Mouse 25 Sur
25JAN2024 Teclado 89 Centro
30JAN2024 Laptop 1350 Norte
;
run;

/* 3) Dataset de empleados */
data proyecto.empleados;
  length nombre $20;
  input id nombre $ salario;
  datalines;
101 Juan 35000
102 Ana 42000
103 Luis 38000
;
run;

/* 4) Ver qué hemos creado */
proc contents data=proyecto._all_ nods;
run;

/* 5) Usar los datos */
proc print data=proyecto.ventas_enero;
  title "Ventas de Enero 2024";
run;
```

## 📊 Trabajar con múltiples tablas

### Copiar tablas entre librerías

```sas
/* Copiar de PROYECTO a MILIB (asegúrate de tener ambas librefs asignadas) */
libname proyecto "C:\Analisis2024";
libname milib    "C:\MisProyectos\DatosSAS";

proc copy in=proyecto out=milib;
  select empleados ventas_enero;
run;
```

### Combinar datasets de la misma librería

Primero, crearemos febrero para que el ejemplo sea reproducible:

```sas
data proyecto.ventas_febrero;
  input fecha :date9. producto $ ventas region $;
  format fecha date9.;
  datalines;
05FEB2024 Laptop 1100 Norte
10FEB2024 Mouse 30 Sur
15FEB2024 Teclado 95 Centro
;
run;

/* Unimos enero + febrero */
data proyecto.ventas_completas;
  set proyecto.ventas_enero proyecto.ventas_febrero;
run;
```

## 🗂️ Buenas prácticas para librerías

```sas
/* 1) Nombres descriptivos */
libname rrhh      "C:\Datos\RecursosHumanos";
libname ventas    "C:\Datos\ComercialVentas";
libname proyecto24 "C:\Proyectos\Analisis2024";

/* 2) Documenta en comentarios la finalidad de la librería */
/* Librería principal del análisis de ventas Q1 2024 */

/* 3) Verifica que la carpeta existe (si falla, revisa ruta/permisos) */
libname test "C:\MiCarpeta";

/* 4) (Opcional) Liberar una librería cuando no la uses */
libname test clear;
```

## 🔍 Información útil sobre datasets

```sas
/* Ver primeras 5 observaciones */
proc print data=proyecto.empleados(obs=5);
run;

/* Contar observaciones */
proc sql;
  select count(*) as total_empleados
  from proyecto.empleados;
quit;

/* Tamaño/estructura (Observaciones, Variables, etc.) */
proc contents data=proyecto.empleados;
run;
```

## ⚠️ Errores comunes

```sas
/* 1) Librería no asignada */
data milib.test;   /* ERROR: librería MILIB no está asignada */
run;

/* Solución */
libname milib "C:\MisProyectos\DatosSAS";
data milib.test; x=1; run;

/* 2) Ruta incorrecta */
/* ERROR: Physical file does not exist */
libname milib "C:\Carpeta\Inexistente";  

/* 3) Dataset no encontrado */
/* ERROR: File does not exist */
proc print data=milib.dataset_inexistente;  
run;
```

## 💡 Consejos prácticos

1. **Usa rutas absolutas** (p. ej., "C:\Datos").
2. **Verifica**: `PROC CONTENTS data=lib._ALL_ NODS;` confirma lo creado. 
3. **Libera librefs** cuando no los necesites: `libname milib clear;`. 
4. **Backup**: las librerías permanentes son archivos reales, haz copias.

## ⚡ Ejercicio práctico

1. **Crea una librería** llamada "practica" en una carpeta de tu ordenador.
2. **Crea un dataset** con productos (nombre, precio, stock).
3. **Verifica** con `PROC CONTENTS`.
4. **Cierra SAS** y vuelve a abrirlo.
5. **Reasigna** la librería y comprueba que los datos siguen ahí.


🔗 Próxima guía

En 4. DATA Step vs PROC Step (./04-data-vs-proc.html)
veremos las diferencias clave entre ambos tipos de pasos.

---

- [← Anterior](./02-tipos-variables.html)
- [Siguiente →](./04-data-vs-proc.html)

---

[← Volver al inicio](./index.html)

*¿Te ha sido útil este tutorial? ¡Compártelo en LinkedIn!*


