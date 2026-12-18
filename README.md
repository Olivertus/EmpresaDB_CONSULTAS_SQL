# Taller Práctico: Consultas SQL sobre EmpresaDB

![MySQL](https://img.shields.io/badge/MySQL-8.x-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![MySQL Workbench](https://img.shields.io/badge/MySQL%20Workbench-ejecución-F29111?style=for-the-badge)
![Consultas](https://img.shields.io/badge/consultas-19-2E75B6?style=for-the-badge)

Solución del taller de consultas SQL de **MySQL I** sobre la base de datos **EmpresaDB**, con las tablas `Departamento` y `Empleado`. Incluye 19 consultas organizadas por niveles, con funciones de agregación, `GROUP BY` y `HAVING`, `JOIN` y subconsultas.

---

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `Taller_Consultas_SQL_EmpresaDB.sql` | Las 19 consultas numeradas y comentadas, en el orden del enunciado. |
| `Documentacion_Taller_Consultas_SQL.docx` | Documento de evidencias: enunciado, sentencia, descripción y captura de resultado de cada consulta. |
| `Taller_Departamentos_Empleados_MySQL.sql` | Script que crea EmpresaDB, sus tablas y los datos de prueba. Debe ejecutarse antes que las consultas. |
| `README.md` | Este documento. |

---

## Modelo de datos

La base de datos modela una relación **uno a muchos**: un departamento tiene muchos empleados, y cada empleado pertenece a un único departamento.

```
Departamento (1) ──────── (N) Empleado
  DeptID  PK                 EmpID   PK
  NombreDepto                Nombre
  Ubicacion                  Apellido
                             Edad
                             Salario
                             DeptID  FK
```

- **6 departamentos** y **20 empleados**.
- La columna `DeptID` de `Empleado` es clave foránea hacia `Departamento`.

---

## Requisitos

- MySQL Server 8.x
- MySQL Workbench (o cualquier cliente SQL compatible)

---

## Cómo ejecutar

1. Abre MySQL Workbench y conéctate a tu servidor.
2. Ejecuta `Taller_Departamentos_Empleados_MySQL.sql` para crear `EmpresaDB` con sus datos.
3. Abre `Taller_Consultas_SQL_EmpresaDB.sql`.
4. Ejecuta cada consulta de forma individual. Selecciona el bloque de una consulta (desde su comentario hasta el `;`) y pulsa el icono del rayo.

Cada consulta va precedida de un comentario con su número, para ubicarla fácilmente.

---

## Índice de consultas

### Nivel 3. Funciones de agregación

| # | Consulta | Técnica |
|:-:|---|---|
| 1 | Salario promedio de todos los empleados | `AVG`, `ROUND` |
| 2 | Salario más alto y más bajo de la empresa | `MAX`, `MIN` |
| 3 | Número total de empleados | `COUNT(*)` |
| 4 | Suma de todos los salarios | `SUM` |
| 5 | Edad promedio de los empleados | `AVG`, `ROUND` |

### Nivel 4. Agrupamiento: GROUP BY y HAVING

| # | Consulta | Técnica |
|:-:|---|---|
| 6 | Cantidad de empleados por departamento | `GROUP BY`, `COUNT` |
| 7 | Salario promedio por departamento | `GROUP BY`, `AVG` |
| 8 | Departamentos con más de 3 empleados | `HAVING COUNT(*) > 3` |
| 9 | Departamentos con salario promedio superior a $4.000.000 | `HAVING AVG(Salario) > 4000000` |
| 10 | Salario máximo por departamento | `GROUP BY`, `MAX` |

### Nivel 5. Consultas con relaciones: JOIN

| # | Consulta | Técnica |
|:-:|---|---|
| 11 | Nombre y apellido de cada empleado con su departamento | `INNER JOIN` |
| 12 | Empleados del departamento de Tecnología | `INNER JOIN`, `WHERE` |
| 13 | Nombre de cada departamento y cantidad de empleados | `LEFT JOIN`, `GROUP BY` |
| 14 | Empleados en departamentos del edificio principal | `INNER JOIN`, `LIKE` |
| 15 | Departamento, nombre completo y salario, ordenados | `CONCAT`, `ORDER BY` |

### Nivel 6. Subconsultas

| # | Consulta | Técnica |
|:-:|---|---|
| 16 | Empleados con salario superior al promedio de la empresa | Subconsulta en `WHERE` |
| 17 | Empleado con el salario más alto de la empresa | Subconsulta con `MAX` |
| 18 | Empleados con salario superior al promedio de su departamento | Subconsulta correlacionada |
| 19 | Departamento con mayor número de empleados | Subconsulta en `HAVING` y tabla derivada |

---

## Resultados destacados

| Indicador | Valor |
|---|---|
| Salario promedio de la empresa | 4.160.000 |
| Salario más alto | 7.200.000 (Ricardo Acosta) |
| Salario más bajo | 2.500.000 (Sebastian Navarro) |
| Suma de salarios | 83.200.000 |
| Edad promedio | 33,45 años |

> **Nota sobre la consulta 19:** el enunciado habla de "el departamento" en singular, pero los datos tienen un empate entre **Tecnología** y **Ventas**, con 4 empleados cada uno. La consulta devuelve ambos, porque los dos alcanzan el máximo.

---

## Autor

**Oliver Estivemsom Moreno Patiño**
Campuslands · Software · Grupo A4
Docente: Duvan Yahir Sanabria
