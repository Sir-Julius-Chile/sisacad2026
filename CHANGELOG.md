# Registro de Cambios - SISacad2026LGT

## Version  - 2026-12-07

### Cambios detectados automaticamente:

#### Funciones nuevas:
- logActivity
- loadActivityLog
- exportActivityLog

#### Funciones modificadas:
- getAttStats
- chgAtt
- loadAttendanceView
- addStudent
- importCSV
- migrateStudents

#### Calendario:
- Feriados agregados: 2026-04-03, 2026-05-01 a 2026-05-21, 2026-06-19, 2026-12-12, 2026-12-16, 2026-12-20

#### Asistencia:
- Asistencia solo desde la fecha de matricula del alumno (2026-03-04 para la mayoria)
- Fecha de matricula editable desde la ficha del alumno (campo `sf_enrolledAt`)

#### Manual:
- Manual actualizado con imagenes (logos Liceo y SLEP)
- Capturas de pantalla pendientes (bloqueo del navegador para capturas)

#### Nuevas vistas:
- Vista "Pasar Asistencia" (listado de alumnos vs. días hábiles del mes, clic en celda para marcar Presente)

---

## Version  - 2026-10-01

### Cambios detectados automaticamente:

#### Funciones nuevas:
- buildAnualRow
- computeAnualAverage
- conceptSelect
- getConceptList
- isAnualSubject
- isOrientacion
- isPrevioSubject
- retirarAlumno
- undoRetirarAlumno

#### Funciones eliminadas:

#### Variables nuevas:
- alertCell
- ANUAL_SUBJECTS
- anualRows
- attCell
- cls
- isOrient
- nameCell
- p1Cell
- p2Cell
- parts
- prev
- promCell
- r1
- raw
- raw2
- retBtn
- retirado
- rowCls
- stu

#### Tamano:
- Antes: 144.3 KB
- Despues: 154.5 KB

---

## Historial de versiones:

### v4.0 - 2026-07-15
- Version inicial del sistema
- Funcionalidades: Notas, Asistencia, Alumnos, Certificados, Citaciones, Usuarios
- Sincronizacion con Google Sheets
- Backup local JSON

### v4.1 - 2026-09-30
- Mejoras en la interfaz de usuario
- Optimizacion de la sincronizacion
- Correccion de errores menores

### v - 2026-10-01
- Actualizacion desde GitHub
- Ver CHANGELOG.md para mas detalles

