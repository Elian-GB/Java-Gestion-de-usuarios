# Java-Gestion-de-usuarios
📁 Sistema de Gestión de Usuarios (Java, Consola)

Una aplicación 100% en consola desarrollada en Java, diseñada para gestionar usuarios usando archivos de texto como almacenamiento. Ideal para quienes buscan practicar E/S de archivos, colecciones y diseño modular, sin complicaciones de bases de datos.

🚀 Características principales

📝 Registro de usuarios: guarda código, nombre, clave, nivel (A/O) y sexo (M/F).

🔍 Consulta: muestra un listado alineado de todos los usuarios desde los archivos .txt.

📊 Informe: genera métricas por rol (Administrador/Operador) y por sexo (H/M).

🧹 Eliminación: borra de forma segura todos los datos almacenados.

🧩 Arquitectura modular:

Registro.java → alta de usuarios

Consulta.java → lectura y visualización

Informe.java → estadísticas

Eliminar.java → limpieza total

Semestral.java → menú principal

🛡️ Robustez: manejo seguro de archivos con try-with-resources.

🧠 Estructura del proyecto
src/semestral/
├── Registro.java
├── Consulta.java
├── Informe.java
├── Eliminar.java
└── Semestral.java

⚙️ Requisitos

☕ JDK 8+

🖥️ Consola o IDE (NetBeans, IntelliJ, VS Code)

💡 Cómo ejecutar

Ejecuta Semestral.java.

Usa el menú principal:

1 → Registrar usuario(s)

2 → Consultar usuarios

3 → Generar informe

4 → Eliminar datos (requiere confirmación)

5 → Salir

🎯 ¿Por qué este proyecto?

🧩 Didáctico: ideal para aprender fundamentos de Java.

💾 Sin base de datos: simple, portable y fácil de entender.

🔒 Buenas prácticas: código limpio, modular y seguro.

⭐ Si te resulta útil, deja una estrella al repo y contribuye al proyecto.
