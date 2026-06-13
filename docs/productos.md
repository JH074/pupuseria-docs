# Gestión de Productos

La entidad Producto almacena la información de los productos disponibles en la pupusería.

## Estructura de la tabla

| Campo | Tipo | Descripción |
|---------|---------|---------|
| codigo | VARCHAR(10) | Código único del producto |
| producto | VARCHAR(50) | Nombre del producto |
| descripcion | TEXT | Descripción |
| monto_unitario | DOUBLE | Precio |
| activo | BOOLEAN | Estado del producto |
| aud_usuario | VARCHAR(25) | Usuario que realizó cambios |

## Migración

```php
Schema::create('productos', function (Blueprint $table) {
    $table->id();
    $table->string('codigo',10);
    $table->string('producto',50);
    $table->text('descripcion')->nullable();
    $table->double('monto_unitario');
    $table->boolean('activo')->default(true);
    $table->string('aud_usuario',25);
    $table->timestamps();
});
```
