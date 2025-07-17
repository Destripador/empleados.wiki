# ERP para Nextcloud — Módulo de Gestión de Empleados y Recursos Humanos

Desarrollado por: Luis Ángel
Versión: Beta 2025
Licencia: GNU AGPL v3

---

## 📄 Descripción general

Este módulo ERP para Nextcloud permite a las empresas gestionar de forma integral la información de empleados, departamentos, puestos, equipos y beneficios, con una integración nativa en el ecosistema Nextcloud.

Diseñado para PyMEs, despachos y organizaciones que buscan soberanía digital y personalización, evitando los altos costos de SaaS comerciales.

---

## 🏢 Funcionalidades actuales

### 🔹 Capital Humano

* Empleados
  * Datos generales, bancarios y laborales.
  * Historial de vacaciones.
  * Fondo de ahorro.
  * Estructura laboral (Socio / Gerente / Empleado).
  * Asignación a departamentos y puestos.
  * Notas internas.
  * Documentos (expedientes, memorándums, identificaciones).
* Departamentos
  * Creación y asignación de empleados a departamentos.
* Puestos
  * Gestión de puestos de trabajo.
* Equipos
  * Agrupación de empleados bajo líderes o gerentes.

### 🔹 Módulo de Ahorro (Ahorro Gossler)

* Solicitud y gestión del fondo de ahorro por parte de los empleados.
* Historial de solicitudes.
* Panel de administración para revisar y autorizar solicitudes.

### 🔹 Tiempo Laboral

* Calendario de ausencias y vacaciones.
* Cálculo automático de días de vacaciones conforme a la Ley Federal del Trabajo (México).

---

## 🖼️ Interfaz de usuario

Vista general del empleado:![Empleado](https://raw.githubusercontent.com/Destripador/employees/refs/heads/main/docs/screenshots/empleado_general.png)

Notas personales:![Notas](https://raw.githubusercontent.com/Destripador/employees/refs/heads/main/docs/screenshots/notas.png)

Datos personales (RFC, IMSS, CURP):![Personal](https://raw.githubusercontent.com/Destripador/employees/refs/heads/main/docs/screenshots/personal.png)

Archivos y expedientes:![Archivos](https://raw.githubusercontent.com/Destripador/employees/refs/heads/main/docs/screenshots/archivos.png)

Departamentos y puestos:![Áreas y puestos](https://raw.githubusercontent.com/Destripador/employees/refs/heads/main/docs/screenshots/areas_puestos.png)

Equipos de trabajo:![Equipos](https://raw.githubusercontent.com/Destripador/employees/refs/heads/main/docs/screenshots/equipos.png)

Solicitud de ahorro:![Solicitud](https://raw.githubusercontent.com/Destripador/employees/refs/heads/main/docs/screenshots/solicitud_ahorro.png)

Panel de administración de solicitudes:![Panel Ahorro](https://raw.githubusercontent.com/Destripador/employees/refs/heads/main/docs/screenshots/panel_ahorro.png)

Calendario de vacaciones:![Calendario](https://raw.githubusercontent.com/Destripador/employees/refs/heads/main/docs/screenshots/calendario.png)

Tabla de aniversarios y ausencias:![Aniversarios y ausencias](https://raw.githubusercontent.com/Destripador/employees/refs/heads/main/docs/screenshots/aniversarios_ausencias.png)

Configuraciones globales del módulo:![Configuraciones](https://raw.githubusercontent.com/Destripador/employees/refs/heads/main/docs/screenshots/configuraciones.png)

---

## ⚙️ Requisitos técnicos

* Nextcloud 28+
* PHP 8.1+
* MariaDB / MySQL
* Docker (opcional, recomendado)

---

## 🔄 Próximos pasos en el Roadmap

1. Completar el flujo completo de vacaciones y ausencias.
2. Reportes descargables en Excel/PDF.
3. Roles y permisos refinados.
4. Desarrollo de manuales técnicos y de usuario.
5. Preparar una versión estable de código abierto.

---

## 🔒 Licencia

GNU Affero General Public License v3 (AGPL-3.0) — Software libre para su uso, modificación y distribución bajo los términos de la licencia. Las modificaciones y las interacciones en red requieren la divulgación del código fuente.

---

## 🤝 Contribuciones

Este módulo está destinado para uso interno y colaboración con otras firmas interesadas en soluciones ERP personalizadas sobre Nextcloud.

Se aceptan colaboraciones y sugerencias.

---

## 🚀 Estado actual

* Módulo funcional en entorno de producción interno.
* Beta pública en preparación.
* Documentación en desarrollo.