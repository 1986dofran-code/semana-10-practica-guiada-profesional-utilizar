# Semana 10 - Practica guiada profesional

## Tema
Observacion de resultados y salidas; interpretacion de mensajes; validacion de objetivos.

## Sistema
**AgroSalida S10: Observador de resultados rurales**

## Descripcion
Este proyecto contiene una aplicacion web para validar registros de produccion rural. El sistema recibe datos de producto, cantidad, unidad, responsable y fecha; luego muestra una salida clara segun el resultado de la evaluacion.

La actividad fue organizada y perfeccionada para que los casos guiados comparen correctamente el resultado esperado con el resultado obtenido.

## Objetivo funcional
El sistema debe mostrar:

- **Error**, cuando el dato impide continuar.
- **Advertencia**, cuando el dato puede aceptarse pero debe revisarse.
- **Exito**, cuando el registro es valido.

Tambien debe permitir validar si la salida obtenida cumple con lo esperado en los casos de prueba.

## Estructura del proyecto

```text
semana10-practica-guiada-profesional-v1-main/
|-- README_GENERAL.md
|-- .gitignore
`-- carpeta_estudiante/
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

## Archivos principales

- `carpeta_estudiante/index.html`: interfaz principal de la aplicacion.
- `carpeta_estudiante/css/styles.css`: estilos visuales del sistema.
- `carpeta_estudiante/js/app.js`: logica de validacion y ejecucion de casos guiados.
- `carpeta_estudiante/data/casos_prueba.json`: casos de prueba esperados.
- `carpeta_estudiante/evidencias/bitacora_practica_semana10.md`: bitacora diligenciada.
- `carpeta_estudiante/evidencias/registro_capturas.md`: listado sugerido de capturas.

## Mejoras realizadas

- Se mejoraron los mensajes de salida para que sean especificos.
- Se agrego validacion para cantidades no numericas.
- Se diferencio entre cantidad negativa, cantidad cero, produccion baja y cantidad inusualmente alta.
- Se ajusto el mensaje de exito para registros validos.
- Se completo la bitacora de practica con acciones, interpretaciones y conclusion.
- Se verifico que los 8 casos guiados cumplan con el resultado esperado.

## Como ejecutar

1. Abrir la carpeta `carpeta_estudiante/` en Visual Studio Code.
2. Abrir `index.html` directamente en el navegador o con Live Server.
3. Probar el formulario manualmente.
4. Presionar el boton **Ejecutar casos guiados**.
5. Revisar la tabla de comparacion entre esperado y obtenido.

## Casos validados

| Caso | Situacion evaluada | Resultado final |
|---|---|---|
| S10-01 | Registro valido | Cumple |
| S10-02 | Campo obligatorio vacio | Cumple |
| S10-03 | Cantidad no numerica | Cumple |
| S10-04 | Cantidad negativa | Cumple |
| S10-05 | Cantidad en cero | Cumple |
| S10-06 | Produccion baja | Cumple |
| S10-07 | Cantidad inusualmente alta | Cumple |
| S10-08 | Responsable vacio | Cumple |

## Evidencias de entrega

La entrega incluye:

- Proyecto web corregido.
- Bitacora diligenciada.
- Registro de capturas sugeridas.
- Conclusion sobre el cumplimiento del objetivo funcional.

## Conclusion final
El sistema cumple el objetivo funcional porque identifica errores, advertencias y registros validos mediante mensajes claros. Ademas, la tabla de casos guiados permite comparar el resultado esperado con el resultado obtenido y confirmar que los 8 casos de prueba cumplen correctamente.
