# Gestión de Horarios

Los horarios permiten definir las horas de apertura y cierre de atención.

## Estructura de la tabla

| Campo | Tipo |
|---------|---------|
| id | bigint |
| codigo | varchar(10) |
| hora_apertura | time |
| hora_cierre | time |
| activo | boolean |
| aud_usuario | varchar(25) |

## Ejemplo de migración

```php
Schema::create('horarios', function (Blueprint $table) {
    $table->id();
    $table->string('codigo', 10);
    $table->time('hora_apertura');
    $table->time('hora_cierre');
    $table->boolean('activo')->default(true);
    $table->string('aud_usuario', 25);
    $table->timestamps();
});
```

## Más información

Consultar la sección de [Productos](productos.md).