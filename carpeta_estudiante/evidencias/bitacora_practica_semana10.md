# Bitacora de practica - Semana 10

## Datos generales

- **Nombre del estudiante:** ______________________________
- **Fecha:** 23 de mayo de 2026
- **Sistema evaluado:** AgroSalida S10: Observador de resultados rurales
- **Tema:** Observacion de resultados y salidas; interpretacion de mensajes; validacion de objetivos.

## Objetivo del sistema evaluado

El objetivo funcional de la aplicacion es validar registros de produccion rural y mostrar una salida clara segun el dato ingresado. El sistema debe presentar un mensaje de error cuando el registro no puede continuar, una advertencia cuando el dato se puede aceptar pero debe revisarse, y un mensaje de exito cuando la informacion ingresada es valida.

Tambien permite comparar el resultado esperado con el resultado obtenido mediante casos guiados de prueba.

## Registro de acciones

| No. | Accion realizada | Dato ingresado | Resultado esperado | Resultado obtenido | Interpretacion |
|---|---|---|---|---|---|
| 1 | Abrir el proyecto en VS Code | No aplica | Ver los archivos del proyecto organizados | Se observaron los archivos index.html, css/styles.css, js/app.js, data/casos_prueba.json y la carpeta evidencias | La estructura del proyecto esta completa y permite iniciar la practica. |
| 2 | Revisar la estructura del proyecto | No aplica | Confirmar que existan los archivos solicitados | Se confirmo que el proyecto tiene HTML, CSS, JavaScript, datos de prueba y evidencias | El proyecto cuenta con los elementos necesarios para ejecutar y documentar la actividad. |
| 3 | Ejecutar la pagina principal | No aplica | Cargar la aplicacion en el navegador | La pagina AgroSalida S10 cargo correctamente y mostro el formulario | La aplicacion se puede usar para ingresar datos y observar salidas. |
| 4 | Revisar la consola del navegador | No aplica | No encontrar errores en rojo | No se identificaron errores tecnicos que impidan continuar | El sistema puede probarse sin fallas visibles en la ejecucion inicial. |
| 5 | Probar un registro valido | Producto: Leche; cantidad: 12; unidad: litros; responsable: Ana; fecha actual | Mensaje de exito | Exito: Registro valido. | El sistema reconoce que el registro tiene todos los campos completos y una cantidad aceptable. |
| 6 | Probar un campo obligatorio vacio | Producto vacio; cantidad: 8; unidad: kilos; responsable: Luis | Error por campo obligatorio | Error: completar todos los campos. | El sistema bloquea el proceso porque falta informacion necesaria para validar el registro. |
| 7 | Probar cantidad no numerica | Producto: Cafe; cantidad: abc; unidad: arrobas; responsable: Marta | Error por numero invalido | Error: ingresa un numero valido. | El sistema interpreta que la cantidad debe ser un dato numerico para poder evaluarse. |
| 8 | Probar cantidad negativa | Producto: Maiz; cantidad: -5; unidad: kilos; responsable: Jorge | Error por cantidad negativa | Error: la cantidad no puede ser negativa. | Una produccion negativa no representa un registro valido, por eso el sistema no debe aceptarla. |
| 9 | Probar cantidad en cero | Producto: Huevos; cantidad: 0; unidad: unidades; responsable: Diana | Advertencia por cantidad cero | Advertencia: cantidad registrada es cero. | El dato puede registrarse, pero conviene revisarlo porque indica que no hubo produccion. |
| 10 | Probar produccion baja | Producto: Leche; cantidad: 2; unidad: litros; responsable: Carlos | Advertencia por produccion baja | Advertencia: produccion baja. | El sistema acepta el dato, pero informa que la cantidad es baja y debe verificarse. |
| 11 | Probar cantidad inusualmente alta | Producto: Yuca; cantidad: 99999; unidad: kilos; responsable: Sofia | Advertencia por cantidad alta | Advertencia: cantidad inusualmente alta. | El sistema permite continuar, pero recomienda revisar si hubo un error de digitacion. |
| 12 | Ejecutar los casos guiados despues de mejorar | Casos S10-01 a S10-08 | Que los casos cumplan con el resultado esperado | Los 8 casos guiados aparecen como Cumple | Las salidas coinciden con el tipo y texto clave esperado, por lo tanto el objetivo queda validado. |

## Mensajes interpretados

1. **Mensaje observado:** Error: completar todos los campos.
   - **Interpretacion:** significa que el sistema no puede continuar porque falta informacion obligatoria. El usuario debe completar todos los datos antes de evaluar el registro.

2. **Mensaje observado:** Error: ingresa un numero valido.
   - **Interpretacion:** significa que el valor ingresado en cantidad no es numerico. El sistema necesita un numero para determinar si la produccion es valida, baja, cero o alta.

3. **Mensaje observado:** Advertencia: cantidad inusualmente alta.
   - **Interpretacion:** significa que el dato no se bloquea automaticamente, pero debe revisarse porque puede tratarse de un error de digitacion o de una cantidad fuera de lo normal.

4. **Mensaje observado:** Exito: Registro valido.
   - **Interpretacion:** significa que el registro cumple las condiciones necesarias y puede aceptarse sin correcciones adicionales.

## Validacion del objetivo

- **El sistema cumple su objetivo funcional:** si, porque diferencia correctamente entre errores, advertencias y registros validos.
- **Comparacion esperado vs. obtenido:** los 8 casos guiados cumplen con el resultado esperado.
- **Salida mas clara:** "Error: completar todos los campos", porque indica directamente cual es el problema principal.
- **Salida que necesitaba mejora:** la salida de exito, porque antes era general y ahora confirma de forma clara que el registro es valido.
- **Evidencia principal:** la tabla de casos guiados muestra que cada caso queda marcado como "Cumple".

## Conclusion breve

Durante la practica se observo que los mensajes de salida son importantes para saber si un sistema cumple su objetivo.
Al ejecutar pruebas manuales y casos guiados fue posible identificar si las respuestas eran claras o demasiado generales.
Las validaciones mejoradas permiten diferenciar errores, advertencias y registros validos.
Los errores bloquean datos que impiden continuar, como campos vacios, cantidades no numericas o cantidades negativas.
Las advertencias ayudan a revisar datos que pueden aceptarse, pero que requieren confirmacion.
Despues de ajustar el sistema, los 8 casos guiados cumplieron con el resultado esperado.
Por esta razon, se concluye que AgroSalida S10 cumple el objetivo funcional de validar registros rurales y mostrar salidas comprensibles.
