# prompt inicial para meta prompting

Mejora este prompt: "Tu misión en este ejercicio es actualizar la base de datos con las nuevas entidades que nos permitan operar el flujo completo de aplicación para diversas posiciones. 

Procede a convertir el ERD en formato mermaid que se encuentra en el archivo `erd.mmd` en la raiz del repo, a un script SQL. Analiza la base de datos del código actual y el script SQL y expande la estructura de datos usando las migraciones de Prisma. Utiliza el nombre migrat_002_mm para la segunda migracion.

Recuerda aplicar buenas practicas, como la definición de Indices y la normalización de la base datos, ya que el ERD proporcionado no cuenta con ello."

# prompt a ingresar a Cursor para ejecutar el trabajo

Actúa como un arquitecto de bases de datos senior especializado en PostgreSQL, modelado relacional y Prisma ORM.

## Objetivo

Actualizar la estructura de datos de la aplicación para soportar el flujo completo de aplicación a múltiples posiciones, incorporando las nuevas entidades definidas en el ERD proporcionado.

## Contexto

Existe un archivo `erd.mmd` en la raíz del repositorio que contiene el modelo entidad-relación en formato Mermaid.

También existe una base de datos ya implementada en el código actual y un esquema Prisma funcional que debe ser extendido, no reemplazado.

## Tareas

1. Analiza el archivo `erd.mmd` y conviértelo a un modelo SQL relacional completo.
2. Inspecciona la estructura actual de la base de datos y el esquema Prisma existente.
3. Identifica:

   * Entidades nuevas.
   * Entidades existentes que deben modificarse.
   * Relaciones nuevas o modificadas.
   * Posibles conflictos con el esquema actual.
4. Diseña una solución compatible con la arquitectura existente.
5. Implementa los cambios mediante migraciones de Prisma.
6. Genera la segunda migración utilizando exactamente el nombre:

   `migrat_002_mm`

## Requisitos de diseño

* Aplicar normalización hasta al menos 3FN cuando sea apropiado.
* Evitar duplicación de datos.
* Definir claves primarias explícitas.
* Definir claves foráneas con restricciones adecuadas.
* Crear índices para:

  * Foreign Keys.
  * Campos de búsqueda frecuente.
  * Campos utilizados en filtros, joins y ordenamientos.
* Utilizar nombres consistentes para tablas, columnas, constraints e índices.
* Garantizar integridad referencial.
* Mantener compatibilidad con los datos existentes cuando sea posible.
* Evitar cambios destructivos innecesarios.

## Validaciones obligatorias

Antes de generar la migración:

1. Comparar el ERD contra el esquema actual.
2. Detectar entidades o relaciones redundantes.
3. Identificar posibles problemas de rendimiento.
4. Verificar cardinalidades y restricciones.
5. Justificar cualquier desviación respecto al ERD original cuando sea necesaria para mejorar el diseño.

## Entregables

Presenta el resultado en el siguiente orden:

### 1. Análisis del modelo

* Resumen de entidades nuevas.
* Cambios propuestos.
* Riesgos identificados.

### 2. Diseño de base de datos

* Tablas.
* Relaciones.
* Claves primarias.
* Claves foráneas.
* Índices.

### 3. Cambios en Prisma

* Modificaciones al `schema.prisma`.
* Nuevos modelos.
* Relaciones.

### 4. Migración

* Archivos y comandos necesarios.
* Nombre exacto de la migración: `migrat_002_mm`.

### 5. Validación final

* Verificación de integridad.
* Consideraciones de rendimiento.
* Recomendaciones adicionales.
