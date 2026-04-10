 Proyecto-Fase-1-DWF
📘 Sistema Bancario – Documentación del Proyecto
📌 Portada

Nombre del proyecto: Sistema de Gestión Bancaria
Curso: Desarrollo de Aplicaciones con Web Frameworks
Docente: Henry Porfirio Avalos Cardoza
Integrantes:

Persona 1 – Documentación + Tecnologías
Persona 2 – Base de Datos Parte 1
Persona 3 – Base de Datos Parte 2
Persona 4 – Mockups (Figma)
Persona 5 – Gestión + Soporte

Fecha: 11/01/2026

📑 Índice
Introducción
Cuerpo del trabajo
Mockups
Diagrama de base de datos
Tecnologías implementadas
Gestión del proyecto
Conclusión
📖 Introducción

El presente proyecto tiene como objetivo el desarrollo de un sistema de gestión bancaria que permita administrar clientes, cuentas, transacciones y préstamos de manera eficiente.

Se busca aplicar buenas prácticas de desarrollo de software, incluyendo diseño de base de datos, arquitectura MVC, control de versiones y gestión de proyectos colaborativos.

🧠 Cuerpo del Trabajo
🎯 Objetivo General

Desarrollar un sistema bancario funcional utilizando tecnologías modernas que permita la gestión de operaciones financieras.

🎯 Objetivos Específicos
Diseñar una base de datos relacional eficiente
Implementar arquitectura MVC
Crear interfaces amigables según el rol del usuario
Gestionar el proyecto mediante herramientas colaborativas
🎨 Mockups (Figma / Adobe XD)

Se desarrollaron prototipos visuales para las siguientes vistas:

🔐 Login
Acceso seguro al sistema
👥 Vistas por Rol
Cliente: consulta de cuentas, transacciones
Cajero: gestión de operaciones
Gerente: supervisión general
📄 Formularios
Registro de clientes
Transacciones
Solicitud de préstamos

📎 Enlace a mockups: Algun Enlace Metere Aqui Preferente mente de Figma 

🗄️ Diagrama Relacional de Base de Datos
📌 Entidades Principales
Cliente
Cuenta
Transacción
Préstamo
Empleado
Sucursal
🔗 Relaciones
Cliente → Cuenta (1:N)
Cuenta → Transacción (1:N)
Cliente → Préstamo (1:N)
Empleado → Sucursal (N:1)

⚙️ Tecnologías Implementadas
🔹 JSF (JavaServer Faces)

Se utiliza para la capa de presentación, permitiendo crear interfaces web dinámicas basadas en componentes.

🔹 Spring MVC

Framework utilizado para manejar la arquitectura Modelo-Vista-Controlador, facilitando la separación de responsabilidades.

🔹 Hibernate

Framework ORM que permite mapear objetos Java a tablas en la base de datos, simplificando la persistencia.

🔹 JPA (Java Persistence API)

Estándar utilizado para la gestión de datos, garantizando interoperabilidad y buenas prácticas.

✅ Justificación

Estas tecnologías fueron seleccionadas por:

Alta escalabilidad
Separación clara de capas
Facilidad de mantenimiento
Amplia adopción en entornos empresariales
🧩 Gestión del Proyecto
🔧 GitHub

📎 Repositorio: 

🌿 Estrategia de Ramas

Se implementa una rama por integrante:

main → rama principal estable
dev → integración de cambios
feature/persona1-docs
feature/persona2-db1
feature/persona3-db2
feature/persona4-mockups
feature/persona5-gestion
📋 Trello

📎 Tablero: https://trello.com/invite/b/67da76155914cc95c82af58e/ATTI81504e516e268003a6407e963901db85624CE384/proyecto-fase-1-dwf

Organización:
Backlog
En progreso
En revisión
Finalizado
👨‍💻 Responsabilidades
Persona 1: Documentación y tecnologías
Persona 2: Entidades y atributos
Persona 3: Relaciones y diagrama
Persona 4: Diseño UI/UX
Persona 5: Control del proyecto
