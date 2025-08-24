# LAB Supabase

Este proyecto corresponde al laboratorio obligatorio del curso.  
Se crearon dos tablas en Supabase: **Usuarios** y **Mascota**.

---

## **Tablas creadas**

### **1. Tabla Usuarios**
Campos:  
- **id** → int8, Primary Key, auto-incremental.
- **nombre** → text, requerido.
- **edad** → int4, requerido.
- **email** → text, requerido.

![Usuarios](./usuario.png)

---

### **2. Tabla Mascota**
Campos:  
- **id** → int8, Primary Key, auto-incremental.
- **nombre** → text, requerido.
- **edad** → int4, requerido.
- **chip_num** → text, requerido.
- **usuario_id** → int8, Foreign Key que referencia a **Usuarios.id**.

![Mascota](./mascota.png)

---

## **Detalles**
- Base de datos creada en **Supabase**.
- Incluye relación **1:N** entre `Usuarios` y `Mascota`.
- Autor: **JoseSaa12**