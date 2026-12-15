# Solutto On-Time Training for Moodle · Support

On-Time Training tracks course completion by deadline, awards points based on the completion date and preserves the results of a closed period. Use monthly campaigns for learners already enrolled in Moodle courses. Use recurring training to preview enrolment batches, apply scoring rules and build rankings that account for each learner's course load.

[Product overview](https://www.youtube.com/watch?v=hPPfEfRS8Lc) · [English tutorials](https://www.youtube.com/playlist?list=PLWtmzw6aolwg) · [Terms of Sale](marketplace-terms.md)

## Install and check your first campaign

Production support for version 1.0.0 (build `2026121502`) covers the tested matrix of Moodle LMS 4.5.15 and 5.3 with PHP 8.3.35, MariaDB 11.4.10 and Boost.

1. Back up the Moodle code, database and Moodledata together. Enable completion tracking, confirm which criteria mark each course complete and check that Moodle cron is running.
2. In **Site administration → Plugins → Install plugins**, install `local_slontime.zip` and complete the Moodle upgrade. The local plugin works on its own.
3. If you use the optional block, install `block_slontime.zip` next. It requires `local_slontime` build `2026121502` or newer. Add **On-Time Training** to the dashboard or a relevant course in editing mode.
4. Open **On-Time Training → Campaigns**. Create a practice campaign with already enrolled learners, preview an assignment CSV and confirm that a learner and a site lead each see the records they are authorised to view.
5. For recurring enrolment imports, map the initial and recurring course types in the plugin's general settings, enable manual enrolment on the relevant courses and check the site's organisational fields before importing. [Recurring training setup tutorial](https://www.youtube.com/watch?v=-juRN4HfX88)

## Report a defect

Open an issue with your Moodle and plugin versions, the steps you took, what you expected and what happened. Use fictional records or anonymised examples. Send purchase, download or security reports and anything containing private information by email. [Open an issue](https://github.com/Solutto-Consulting/moodle-slontime-support/issues/new) · [Email Solutto](mailto:info@soluttoconsulting.com)

## Soporte en español

On-Time Training registra qué cursos se completan en plazo, asigna puntos según la fecha de finalización y conserva el resultado de cada período cerrado. Usa las campañas mensuales con participantes ya matriculados. El flujo de formación recurrente permite previsualizar matrículas por lotes, aplicar reglas de puntuación y comparar resultados según la carga de cada participante.

[Presentación en inglés](https://www.youtube.com/watch?v=hPPfEfRS8Lc) · [Tutoriales en inglés](https://www.youtube.com/playlist?list=PLWtmzw6aolwg) · [Condiciones de venta](marketplace-terms.md#condiciones-de-venta)

### Instala el plugin y comprueba tu primera campaña

El soporte de producción para la versión 1.0.0 (build `2026121502`) cubre la matriz probada de Moodle LMS 4.5.15 y 5.3 con PHP 8.3.35, MariaDB 11.4.10 y Boost.

1. Respalda en el mismo punto el código de Moodle, la base de datos y Moodledata. Activa el seguimiento de finalización, revisa los criterios de cada curso y comprueba que el cron esté operativo.
2. En **Administración del sitio → Extensiones → Instalar extensiones**, instala `local_slontime.zip` y completa la actualización de Moodle. El plugin local funciona por sí solo.
3. Si quieres usar el bloque opcional, instala después `block_slontime.zip`. Requiere `local_slontime` desde el build `2026121502`. Activa el modo de edición y añade **On-Time Training** al Área personal o a un curso.
4. Abre **On-Time Training → Campañas**. Crea una campaña de prueba con participantes ya matriculados, previsualiza el CSV de asignaciones y comprueba qué registros ven un participante y un responsable de sede de acuerdo con sus permisos.
5. Para importar matrículas de formación recurrente, asocia los tipos de curso inicial y recurrente en los ajustes generales, habilita la matrícula manual en los cursos que correspondan y verifica los campos de organización antes de importar. [Tutorial de configuración en inglés](https://www.youtube.com/watch?v=-juRN4HfX88)

### Reporta un fallo

Abre una incidencia con las versiones de Moodle y del plugin, los pasos, el resultado esperado y lo que ocurrió. Usa registros ficticios o ejemplos anonimizados. Envía las consultas de compra o descarga, los reportes de seguridad y cualquier información privada por correo. [Abrir una incidencia](https://github.com/Solutto-Consulting/moodle-slontime-support/issues/new) · [Escribir a Solutto](mailto:info@soluttoconsulting.com)

Development, documentation and review by Solutto Consulting LLC and Gilson Rincón <gilson.rincon@soluttoconsulting.com>.
