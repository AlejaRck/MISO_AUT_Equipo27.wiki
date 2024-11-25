| **ID Tag**  | **Escenario**                                | **Descripción**                                                                                     |
|-------------|----------------------------------------------|-----------------------------------------------------------------------------------------------------|
| tag-001     | Sin nombre                                   | Dejar el campo "name" vacío. Valida cómo el sistema maneja la ausencia de este campo.              |
| tag-002     | Sin slug                                     | Dejar el campo "slug" vacío. Verifica si el sistema permite la omisión del identificador único.     |
| tag-003     | Sin ningún campo                             | Dejar todos los campos vacíos. Evalúa el comportamiento frente a una entrada completamente vacía.  |
| tag-004     | Nombre muy corto                             | Introducir un nombre con menos de 3 caracteres. Valida las restricciones de longitud mínima.       |
| tag-005     | Slug muy corto                               | Introducir un slug con menos de 3 caracteres. Prueba las restricciones de longitud mínima.         |
| tag-006     | Color en formato incorrecto                  | Ingresar un código de color no válido (e.g., `#XYZ123`). Valida la verificación de formato.         |
| tag-007     | Nombre con caracteres especiales             | Proporcionar un nombre con caracteres como `@#$%^&*`. Valida el manejo de caracteres no alfanuméricos. |
| tag-008     | Color con código no válido                   | Usar un código hexadecimal incompleto como `#12345`. Valida la validación del color.               |
| tag-009     | Nombre muy largo                             | Proporcionar un nombre que exceda el límite de caracteres permitidos (e.g., más de 255).           |
| tag-010     | Slug muy largo                               | Usar un slug que supere el límite permitido (e.g., más de 255 caracteres).                         |
| tag-011     | Slug con caracteres especiales               | Introducir un slug con caracteres como `@#$%^&*`. Valida la validación del identificador único.    |
| tag-012     | Slug con emojis                              | Proporcionar un slug que incluya emojis (e.g., 🏷️🎉). Prueba la compatibilidad con estos caracteres. |
| tag-013     | Nombre duplicado                             | Usar un nombre que ya exista en la base de datos. Valida la verificación de unicidad.              |
| tag-014     | Nombre corto                                 | Introducir un nombre extremadamente corto (e.g., 1 carácter).                                      |
| tag-015     | Slug corto                                   | Introducir un slug extremadamente corto (e.g., 1 carácter).                                        |
| tag-016     | Descripción muy larga                        | Proporcionar una descripción que supere el límite de caracteres permitidos (e.g., más de 1,000).   |
| tag-017     | Sin descripción                              | Dejar el campo "description" vacío. Valida la gestión de datos sin descripción.                    |
| tag-018     | Descripción con caracteres especiales        | Usar caracteres no permitidos en el campo "description" como `@#$%^&*`.                            |
| tag-019     | Nombre con espacios en blanco                | Introducir un nombre compuesto únicamente por espacios en blanco. Valida la validación de entrada. |
