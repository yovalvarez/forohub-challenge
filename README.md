# ForoHub

API REST para gestión de un foro desarrollado con Spring Boot 3.

## 🚀 Tecnologías

- Java 21
- Spring Boot 3.4.1
- Spring Security + JWT
- Spring Data JPA
- PostgreSQL
- Flyway
- Maven

## 📋 Funcionalidades

- ✅ Autenticación y autorización con JWT
- ✅ CRUD de tópicos (crear, listar, actualizar, eliminar)
- ✅ Gestión de usuarios
- ✅ Validación de tópicos duplicados
- ✅ Asociación de tópicos con cursos

## ⚙️ Configuración

1. Configurar base de datos PostgreSQL en `application.properties`:
```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/JavaChallengeForo
spring.datasource.username=postgres
spring.datasource.password=root
```

2. Instalar dependencias:
```bash
./mvnw clean install
```

3. Ejecutar aplicación:
```bash
./mvnw spring-boot:run
```

## 🔐 Endpoints Principales

### Autenticación
- `POST /login` - Autenticación de usuarios

### Tópicos
- `GET /topicos` - Listar todos los tópicos
- `POST /topicos` - Crear nuevo tópico
- `GET /topicos/{id}` - Obtener tópico por ID
- `PUT /topicos/{id}` - Actualizar tópico
- `DELETE /topicos/{id}` - Eliminar tópico

### Usuarios
- Gestión de usuarios del foro


