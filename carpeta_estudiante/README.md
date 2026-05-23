# Semana 10 - Practica guiada en el entorno

## Actividad
**Observacion de resultados y salidas; interpretacion de mensajes; validacion de objetivos**

## Nombre del sistema
**AgroSalida S10: Observador de resultados rurales**

## Descripcion
Esta aplicacion web permite validar registros de produccion rural. El usuario ingresa producto, cantidad, unidad, responsable y fecha. Luego el sistema muestra una salida de error, advertencia o exito segun las condiciones del registro.

La practica consiste en observar las salidas, interpretar los mensajes y validar si el sistema cumple el objetivo funcional.

## Objetivo funcional
El sistema debe validar registros de produccion rural y mostrar mensajes claros de:

- **Error**: cuando el dato impide continuar.
- **Advertencia**: cuando el dato puede aceptarse, pero debe revisarse.
- **Exito**: cuando el registro es valido.

Tambien debe permitir comparar el **resultado esperado** con el **resultado obtenido** en los casos guiados.

## Estructura del proyecto

```text
carpeta_estudiante/
|-- README.md
|-- index.html
|-- css/
|   `-- styles.css
|-- js/
|   `-- app.js
|-- data/
|   `-- casos_prueba.json
`-- evidencias/
    |-- bitacora_practica_semana10.md
    `-- registro_capturas.md
```

## Como ejecutar la aplicacion

1. Abrir la carpeta `carpeta_estudiante/` en Visual Studio Code.
2. Abrir el archivo `index.html` directamente en el navegador o con Live Server.
3. Ingresar datos en el formulario principal.
4. Presionar **Evaluar registro** para observar la salida manual.
5. Presionar **Ejecutar casos guiados** para comparar esperado vs. obtenido.

## Validaciones implementadas

El archivo `js/app.js` valida los siguientes casos:

| Caso | Descripcion | Tipo esperado |
|---|---|---|
| S10-01 | Registro valido | Exito |
| S10-02 | Campo obligatorio vacio | Error |
| S10-03 | Cantidad no numerica | Error |
| S10-04 | Cantidad negativa | Error |
| S10-05 | Cantidad en cero | Advertencia |
| S10-06 | Produccion baja | Advertencia |
| S10-07 | Cantidad inusualmente alta | Advertencia |
| S10-08 | Responsable vacio | Error |

## Resultado de la practica

Despues de perfeccionar el sistema, los 8 casos guiados cumplen con el resultado esperado. Los mensajes ahora son mas especificos y permiten interpretar mejor si el registro debe bloquearse, revisarse o aceptarse.

## Evidencias

Los archivos de evidencia se encuentran en la carpeta `evidencias/`:

- `bitacora_practica_semana10.md`: contiene el registro de acciones, mensajes interpretados, validacion del objetivo y conclusion.
- `registro_capturas.md`: contiene la lista de capturas sugeridas para documentar la actividad.

## Conclusion
AgroSalida S10 cumple el objetivo funcional porque diferencia correctamente entre errores, advertencias y registros validos. La comparacion entre resultado esperado y resultado obtenido permite confirmar que la aplicacion responde de forma clara ante cada caso de prueba.
