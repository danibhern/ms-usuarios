# 👤 ms-usuarios — Microservicio de Usuarios

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5-6DB33F?style=flat&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-JWT-6DB33F?style=flat&logo=springsecurity&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?style=flat&logo=mysql&logoColor=white)
![JUnit](https://img.shields.io/badge/JUnit_5-Mockito-25A162?style=flat&logo=junit5&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-OpenAPI-85EA2D?style=flat&logo=swagger&logoColor=black)

Microservicio encargado de la gestión y autenticación de usuarios para la plataforma **Donaton**, desarrollada con arquitectura de microservicios.

---

## 🏗️ Arquitectura del ecosistema Donaton

`ms-usuarios` es el microservicio de identidad de **Donaton**, un sistema
inteligente de coordinación de ayuda humanitaria. Forma parte de un conjunto
de servicios que comparten un **BFF Gateway** con validación JWT:

| Servicio | Puerto | Función |
|---|---|---|
| **[ms-usuarios](https://github.com/danibhern/ms-usuarios)** | 8081 | **Este repo** — Autenticación y gestión de usuarios |
| [donaton-ms-necesidades](https://github.com/danibhern/donaton-ms-necesidades) | 8083 | Registro de necesidades en terreno |
| ms-donaciones | 8082 | Registro de donaciones |
| BFF Gateway | 8080 | Puerta de entrada: valida JWT + Circuit Breaker |
| Frontend | 5173 | SPA React + Vite |

```text
Frontend (5173)
     │
     ▼
BFF Gateway (8080)  ←  valida JWT + Circuit Breaker
     │
     ├──► ms-usuarios (8081)   →  dbusuarios   (MySQL 3306)
     ├──► ms-donaciones (8082) →  dbdonaciones (MySQL 3306)
     └──► ms-necesidades (8083)→  dbnecesidades(MySQL 3306)
```

---

## 🚀 Tecnologías utilizadas

| Tecnología | Versión | Uso |
|---|---|---|
| Java | 17 | Lenguaje principal |
| Spring Boot | 3.x | Framework base |
| Spring Security | 3.x | Autenticación y autorización |
| JWT | 0.11.x | Generación y validación de tokens |
| Spring Data JPA | 3.x | Persistencia de datos |
| Swagger/OpenAPI | 2.x | Documentación de API |
| JUnit 5 + Mockito | 5.x | Pruebas unitarias |
| MySQL | 8.x | Base de datos |

---

## 📁 Estructura del proyecto

```
ms-usuarios/
├── src/
│   ├── main/
│   │   ├── java/com/donaton/usuarios/
│   │   │   ├── controller/        # Endpoints REST
│   │   │   ├── dto/               # Objetos de transferencia de datos
│   │   │   ├── enums/             # Enumeraciones
│   │   │   ├── exception/         # Manejo de excepciones
│   │   │   ├── model/             # Entidades JPA
│   │   │   ├── repository/        # Repositorios Spring Data
│   │   │   ├── security/          # JWT y configuración de seguridad
│   │   │   └── service/           # Lógica de negocio
│   │   └── resources/
│   │       └── application.properties
│   └── test/                      # Pruebas unitarias
└── pom.xml
```

---

## ⚙️ Configuración

### Variables en `application.properties`

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/donaton_usuarios
spring.datasource.username=tu_usuario
spring.datasource.password=tu_contraseña
spring.jpa.hibernate.ddl-auto=update
jwt.secret=tu_clave_secreta
jwt.expiration=86400000
```

---

## 📖 Endpoints disponibles

### Autenticación
| Método | Endpoint | Descripción | Auth |
|---|---|---|---|
| `POST` | `/api/usuarios/registro` | Registrar nuevo usuario | ❌ |
| `POST` | `/api/usuarios/login` | Iniciar sesión y obtener token | ❌ |

### Usuarios
| Método | Endpoint | Descripción | Auth |
|---|---|---|---|
| `GET` | `/api/usuarios` | Listar todos los usuarios | ✅ |
| `GET` | `/api/usuarios/{id}` | Obtener usuario por ID | ✅ |
| `PUT` | `/api/usuarios/{id}` | Actualizar usuario | ✅ |
| `DELETE` | `/api/usuarios/{id}` | Eliminar usuario | ✅ |

---

## 🔐 Seguridad

El microservicio utiliza **JWT (JSON Web Token)** para autenticación:

1. El cliente hace `POST /api/usuarios/login` con sus credenciales
2. El servidor retorna un token JWT
3. El cliente incluye el token en el header de cada request:
```
Authorization: Bearer <token>
```

---

## 🧪 Pruebas unitarias

Ejecutar las pruebas con Maven:

```bash
mvn test
```

Cobertura actual: **+80%**

Clases testeadas:
- `UsuarioService`
- `UsuarioController`
- `GlobalExceptionHandler`

---

## 📄 Documentación Swagger

Una vez levantado el servicio, accede a la documentación interactiva en:

```
http://localhost:8080/swagger-ui/index.html
```

---

## ▶️ Cómo ejecutar el proyecto

```bash
# Clonar el repositorio
git clone https://github.com/danibhern/ms-usuarios.git

# Entrar al directorio
cd ms-usuarios

# Ejecutar con Maven
mvn spring-boot:run
```

---

## 👩‍💻 Autora

**Daniela Barrera** — [@danibhern](https://github.com/danibhern)

Proyecto académico — Arquitectura de Microservicios
