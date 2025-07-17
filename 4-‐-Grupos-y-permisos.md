# 🔐 Niveles de acceso en el módulo de empleados

El módulo utiliza los **grupos de Nextcloud** para controlar los niveles de acceso de los usuarios. Dependiendo del grupo asignado, los usuarios tendrán diferentes permisos dentro del módulo.

| **Grupo**          | **Accesos**                                                                            | **Notas**                                                                                                                                                    |
|---------------------|----------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Empleados**       | Acceso limitado a vistas y recursos básicos                                            | Pueden consultar su propio expediente y acceder a funciones básicas relacionadas con empleados.                                                               |
| **Recursos_humanos**| 1. Gestión de empleados. <br> 2. Gestión de vacaciones y reportes. <br> 3. Gestión de ahorro y reportes. | Permite gestionar información del personal, pero no realizar configuraciones administrativas ni gestionar grupos de Nextcloud.                                 |
| **Admin**           | Acceso completo como administrador                                                     | Heredado del grupo **admin** de Nextcloud. Tienen acceso completo al módulo y a todas las configuraciones administrativas y técnicas del servidor Nextcloud.   |

---

# 📋 ¿Cómo asignar niveles de acceso a los empleados?

## 🔑 1. Nivel administrativo (Admin)

- Los **administradores de Nextcloud** ya forman parte del grupo `admin`.
- Para asignar este rol a otro usuario:
  - Un administrador debe agregar manualmente al usuario al grupo **admin** desde la administración de usuarios en Nextcloud.

---

## 👥 2. Nivel Recursos Humanos (Capital Humano)

- Permite gestionar empleados, vacaciones, ahorros y generar reportes.

Pasos para asignar:
1. Ingresa a las **Configuraciones administrativas** del módulo.
2. En el apartado de configuraciones, al final, encontrarás el selector de **empleados con nivel Recursos Humanos**.
3. Selecciona al usuario deseado.

![Seleccionar usuario de capital humano](.attachments.94852/imagen.png)

> ℹ️ **Nota:**  
> Solo los empleados dados de alta en el módulo podrán ser seleccionados como gestores de Recursos Humanos.

---

## 👤 3. Nivel Empleados (Automático)

- Al dar de alta un empleado desde el menú correspondiente, se asigna automáticamente este nivel básico.
- Los empleados podrán acceder a su expediente y funcionalidades limitadas, sin permisos administrativos.

---

# ✅ Resumen

- Usa los **niveles de acceso** correctamente para mantener el control y seguridad del módulo.
- Aprovecha los grupos de Nextcloud para gestionar permisos sin depender de configuraciones adicionales.

