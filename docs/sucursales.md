# Gestión de Sucursales

Las sucursales representan los distintos puntos de atención de la pupusería.

## Estructura de la tabla

| Campo | Tipo | Descripción |
|---------|---------|---------|
| id | bigint | Identificador único |
| codigo | varchar(10) | Código de la sucursal |
| nombre | varchar(50) | Nombre de la sucursal |
| descripcion | text | Descripción de la sucursal |
| activo | boolean | Estado de la sucursal |
| aud_usuario | varchar(25) | Usuario que realizó cambios |
| created_at | timestamp | Fecha de creación |
| updated_at | timestamp | Fecha de modificación |

## Consideraciones

!!! tip "Buenas prácticas"

    Se recomienda utilizar códigos únicos para identificar cada sucursal.

## Más información

Ver también la sección de [Horarios](horarios.md).