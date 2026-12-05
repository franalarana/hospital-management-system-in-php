# Hospital Management System (PHP / MySQL) — Fork de evaluación ISY1102

Fork con fines académicos del proyecto **Hospital Management System Mini-Project**, usado como caso de estudio para la asignatura **ISY1102 - Seguridad y Calidad en el Desarrollo de Software** (Duoc UC). Este documento resume lo que investigamos, lo que encontramos y cómo levantar el sistema localmente.

## Qué investigamos

Evaluamos este sistema como si fuéramos un laboratorio de certificación externo, contratado por un prestador de salud que evalúa adoptarlo. El trabajo incluyó:

- Pruebas funcionales de caja negra sobre los módulos de login, registro, ficha de paciente, agenda de citas y pagos.
- Pruebas unitarias automatizadas (PHPUnit) sobre las funciones de acceso a datos de `library.php`.
- Pruebas funcionales automatizadas con Selenium WebDriver.
- Un análisis de seguridad dinámico con OWASP ZAP.
- Un análisis estático de código con SonarQube y PHP_CodeSniffer.
- Una prueba de carga con Apache JMeter.
- Un análisis de rendimiento y buenas prácticas web (sitespeed.io).

Todas las pruebas se ejecutaron contra una instancia local propia del equipo, nunca contra un sitio de terceros.

## Diagnóstico

La evaluación no certifica el sistema en su estado actual. Se confirmaron 8 hallazgos principales, de los cuales 2 son críticos y bloquean por sí solos la certificación:

| ID | Hallazgo | Severidad |
|----|----------|-----------|
| H-01 | Control de acceso del lado del servidor inexistente en las 6 páginas restringidas (admin_home.php, patient_info.php, update_info.php, add_patient.php, all_appointments.php, payment.php): la verificación de rol solo redirige por JavaScript, sin cortar la ejecución en el servidor. | Crítica |
| H-02 | Inyección SQL explotable en el parámetro appointment_no de update_info.php, que permite extraer el correo y la contraseña del administrador sin autenticación. | Crítica |
| H-03 | Credenciales por defecto y débiles en texto plano en las 7 cuentas sembradas (admin/admin, 123456). | Grave |
| H-04 | Excepciones no controladas exponen trazas de pila y rutas absolutas del servidor. | Grave |
| H-05 | Defecto funcional en payment.php: un acento grave mal ubicado en la sentencia UPDATE de library.php::update_appointment_info() impide registrar cualquier pago. | Grave |
| H-06 | Accesibilidad por debajo del umbral WCAG 2.1 AA (Lighthouse 71/100). | Moderada |
| H-07 | 0 % de las sentencias SQL usan consultas preparadas; además de incumplimientos del estándar PSR-12. | Moderada |
| H-08 | No existe registro de eventos de seguridad ni procedimiento de reporte de incidentes. | Moderada |

Adicionalmente, pruebas automatizadas con Selenium detectaron un registro administrativo duplicado en los datos semilla que bloquea el acceso del administrador en silencio (sin mensaje de error).

El detalle completo de cada hallazgo, su evidencia reproducible y las acciones de remediación recomendadas están en el informe de la evaluación, no en este repositorio.

## Cómo se usa

1. Clonar este repositorio.
2. Crear una base de datos llamada hospital e importar el archivo database/hospital.sql.
3. Levantar el proyecto con un servidor PHP embebido o con XAMPP/WAMP apuntando a la carpeta del proyecto:
   php -S localhost:8899
4. Abrir http://localhost:8899 en el navegador.

Accesos de prueba (datos semilla originales):
- Administrador: usuario admin@admin.com, contraseña admin (ruta /admin_home.php).
- Paciente: usuario customer@gmail.com, contraseña 123456.

Funcionalidad del sistema:
1. Portada con carrusel de imágenes.
2. Inicio de sesión / cierre de sesión para pacientes.
3. Inicio de sesión separado para el administrador.
4. Barra de navegación.
5. Registro de pacientes y reserva de citas.
6. Estilos con Twitter Bootstrap.

## Repositorio original e integrantes

- Repositorio original: https://github.com/projectworldsofficial/hospital-management-system-in-php
- Integrantes del equipo (ISY1102, sección 002D): Nicolás Pérez Toro, Francisca López Abrigo, Francisca Guerrero Oliva.
