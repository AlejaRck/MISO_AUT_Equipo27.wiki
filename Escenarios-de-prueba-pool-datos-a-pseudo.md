| **ID Page** | **Escenario**                         | **Descripción**                                                                                                                                     |
|-------------|---------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| page-001    | título numerico              | agregar un titulo que sea un numero . Datos generados con Faker. |
| page-002    | Sin imagen                           | Proporcionar un título y contenido, pero omitir la imagen. Evalúa cómo el sistema maneja páginas sin recursos visuales. Datos generados con Faker.  |
| page-003    | Sin título                           | Proporcionar contenido, pero omitir el título. Prueba la visualización y manejo de páginas sin encabezados. Datos generados con Faker.             |
| page-004    | Sin contenido                        | Proporcionar un título, pero omitir el contenido. Evalúa la representación de páginas con encabezado pero sin cuerpo de texto. Datos generados con Faker. |
| page-005    | Título con caracteres especiales     | Proporcionar un título que contenga caracteres como `@#$%^&*`. Evalúa si el sistema puede procesar y almacenar caracteres no alfanuméricos. Datos generados con Faker. |
| page-006    | Contenido con emojis                 | Probar si el contenido acepta emojis (e.g., 😀🎉). Evalúa la compatibilidad del sistema con caracteres no estándar. Datos generados con Faker.      |
| page-007    | Espacios en blanco al inicio y final del titulo              | Introducir espacios en blanco en el comienzo y en final del titulo,Permite verificar cómo el sistema maneja entradas vacías o mal formateadas. Datos generados con Faker. |
| page-008    | Contenido con caracteres especiales  | Proporcionar contenido que contenga caracteres especiales como `@#$%^&*` para evaluar la robustez del manejo del texto. Datos generados con Faker. |
| page-009    | Título demasiado largo              | Usar un título con más de 500 caracteres para probar los límites de longitud y la gestión de títulos extensos. Datos generados con Faker.          |
| page-010    | Título corto                        | Proporcionar un título de solo un carácter para probar la funcionalidad y las restricciones mínimas de longitud. Datos generados con Faker.        |
| page-011    | Contenido muy largo                 | Proporcionar contenido extenso para probar cómo el sistema maneja textos largos en términos de almacenamiento y visualización. Datos generados con Faker. |
| mem-001       | Sin email                                | Dejar el campo "email" vacío. Verifica cómo el sistema maneja usuarios sin correo electrónico. Datos generados con Faker.           |
| mem-002       | Sin labels                               | Dejar el campo "labels" vacío. Evalúa si la ausencia de etiquetas es aceptada por el sistema. Datos generados con Faker.            |
| mem-003       | Sin note                                 | Dejar el campo "note" vacío. Valida si los miembros pueden ser creados sin notas. Datos generados con Faker.                        |
| mem-004       | Email sin carácter `@`                   | Introducir un correo electrónico inválido (e.g., `userexample.com`). Prueba la validación de correos electrónicos. Datos con Faker. |
| mem-005       | name con caracteres especiales                        | Usar caracteres especiales o símbolos no permitidos en etiquetas (e.g., `etiqueta1!@`). Valida las restricciones del campo.         |
| mem-006       | Note muy larga                           | Proporcionar una nota que exceda el límite permitido (más de 1,000 caracteres). Datos generados con Faker.                         |
| mem-007       | Note con emojis                          | Introducir notas con emojis o caracteres internacionales (e.g., 😀✨你好). Evalúa la compatibilidad del sistema.                     |
| mem-008       | Todos los campos válidos                 | Probar con datos que cumplan completamente las reglas del negocio. Datos generados con Faker.                                       |
| mem-009       | Email duplicado                          | Probar con un correo electrónico ya existente en el sistema para verificar cómo se maneja. Datos generados con Faker.              |
| mem-010       | Sin name                                 | Dejar el campo "name" vacío. Evalúa el manejo de usuarios sin nombre. Datos generados con Faker.                                    |
| mem-011       | Name muy largo                           | Usar un nombre que exceda el límite permitido (e.g., más de 255 caracteres). Datos generados con Faker.                            |
| mem-012       | Name con emojis                          | Introducir nombres con emojis (e.g., 🎉✨). Evalúa si el sistema admite caracteres no alfanuméricos en nombres.                     |
| mem-013       | Nombre numérico                          | Proporcionar un nombre compuesto exclusivamente por números (e.g., `12345`). Prueba la validación del campo de texto.              |
| mem-014       | Nombre con emojis                        | Introducir nombres que incluyan emojis (e.g., 🧡🌟). Similar al caso mem-012, pero enfocado en nombres válidos pero con emojis.     |
| mem-015       | Nombre con espacios en blanco            | Probar nombres compuestos únicamente por espacios en blanco para validar el manejo de entradas vacías.                             |
| mem-016       | Email con espacios en blanco             | Introducir correos electrónicos con espacios en blanco (e.g., ` user@domain.com `) para verificar si se limpian correctamente.      |

