# Sistema de Gestión de Munich Startup

Materia: Bases de Datos | Periodo: 2026-Extraordinario | Estado: Completado (entrega académica)

## Equipo de trabajo

Confirma los nombres y perfiles de los participantes en el informe del curso antes de publicar créditos adicionales.

## Capturas / Demo

![Vista principal](docs/screenshots/dashboard-inversiones.jpg)

[Ver todas las capturas](docs/screenshots/)

## Funcionalidad

- [x] Modelo relacional de startups, proyectos e inversiones. [Commit](https://github.com/ChristianG777/MunichStartupApp-BD2/commit/44a38bd680c8c09bc0da762a431de48f1e0c77e5)
- [x] Vistas y procedimientos de consulta. [Commit](https://github.com/ChristianG777/MunichStartupApp-BD2/commit/f64cc9c5925b40eced8e710ee46e80269c926f38)
- [x] Simulación de una inversión en Kotlin. [Commit](https://github.com/ChristianG777/MunichStartupApp-BD2/commit/d2c89f64836a1e67ff1c742b8d38a0b05e289475)

## Tecnologías

Kotlin | MySQL | Pentaho Data Integration

## Ejecución

Instala MySQL y Kotlin con un JDK. En el cliente de MySQL, ejecuta en orden los tres SOURCE de abajo desde la raíz. Los comandos kotlinc y java se ejecutan en la terminal. El ejemplo Kotlin simula una inversión en memoria. Los artefactos de ETL se encuentran en [CONTENIDO FINAL](docs/CONTENIDO%20FINAL/).

Clona el repositorio antes de ejecutar los pasos anteriores.

```powershell
git clone https://github.com/ChristianG777/MunichStartupApp-BD2.git
Set-Location "MunichStartupApp-BD2"
```

```powershell
SOURCE database/schema.sql;
SOURCE database/seeds.sql;
SOURCE database/procedures_and_views.sql;

kotlinc src/Main.kt -include-runtime -d "$env:TEMP\munich-startup.jar"
java -jar "$env:TEMP\munich-startup.jar"
```

## Métricas de Progreso

| Indicador | Valor |
| --- | --- |
| Commits totales en la rama de trabajo | 11, con esta actualización |
| Issues cerrados / PR fusionados | 0 / 0 |
| Cobertura de pruebas | Sin medir |
| Última actualización | 2026-12-09 |

El conteo parte del [historial de main](https://github.com/ChristianG777/MunichStartupApp-BD2/commits/8cc2d5bd5c3928bf72f2ba165dd1f856caff48ac).

## Reflexión y Aprendizajes

El esquema relacional y el ejemplo de Kotlin permiten distinguir entre persistencia y reglas de negocio. Una mejora verificable sería automatizar la carga de datos y contrastar los resultados de los reportes con un conjunto de prueba fijo.

## Documentación original

### MunichStartupApp-BD2

**EXTRAORDINARIO - 2026 - PROYECTO FINAL**

## Sistema de Gestión de Munich Startup

Aplicación orientada a backend y modelo de datos para la gestión integral de startups, inversionistas y rondas de financiamiento, integrada con persistencia en MySQL, ETL en Pentaho Kettle, vistas, stored procedures y lógica de negocio en Kotlin.

---

##  Tecnologías Utilizadas

* **Lenguaje Principal:** Kotlin
* **Base de Datos Relacional:** MySQL / MariaDB (OLTP)
* **Data Warehouse & ETL:** Pentaho Data Integration (Spoon - `.ktr`)
* **Control de Versiones:** Git & GitHub

---

##  Estructura del Repositorio

* `/database`: Scripts de diseño relacional DDL (`schema.sql`), inserción de datos de prueba (`seeds.sql`) y lógica avanzada de base de datos (`procedures_and_views.sql`).
* `/docs`: Informes del proyecto, diseño de Data Warehouse, diagramas entidad-relación y carpeta `CONTENIDO FINAL` con artefactos ETL `.ktr` y consultas OLAP.
* `/src`: Código fuente backend en Kotlin (`Main.kt`) con la implementación de modelos de dominio y reglas de negocio.

---

##  Repositorio Oficial

* **GitHub:** [ChristianG777/MunichStartupApp-BD2](https://github.com/ChristianG777/MunichStartupApp-BD2)
