# Sistema de Gestión de Proyectos — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Construir un backend REST con Spring Boot 3.x que gestione Proyectos, Empleados y Tareas con relaciones JPA (@ManyToOne, @ManyToMany) sobre PostgreSQL.

**Architecture:** Capas estándar: entidades JPA → repositories (JpaRepository) → services (@Service) → controllers (@RestController). Hibernate genera las tablas automáticamente con `ddl-auto=update`.

**Tech Stack:** Java 21, Spring Boot 3.3.x, Spring Web, Spring Data JPA, PostgreSQL, Maven

---

## Mapa de archivos

| Archivo | Acción | Responsabilidad |
|---|---|---|
| `pom.xml` | Crear | Dependencias Maven |
| `src/main/java/com/krakedev/proyectos/ProyectosApplication.java` | Crear | Entry point |
| `src/main/resources/application.properties` | Crear | Config DB + JPA |
| `src/main/java/com/krakedev/proyectos/entidades/Proyecto.java` | Crear | Entidad JPA |
| `src/main/java/com/krakedev/proyectos/entidades/Empleado.java` | Crear | Entidad JPA |
| `src/main/java/com/krakedev/proyectos/entidades/Tarea.java` | Crear | Entidad relacional JPA |
| `src/main/java/com/krakedev/proyectos/repositories/ProyectoRepository.java` | Crear | Acceso DB Proyecto |
| `src/main/java/com/krakedev/proyectos/repositories/EmpleadoRepository.java` | Crear | Acceso DB Empleado |
| `src/main/java/com/krakedev/proyectos/repositories/TareaRepository.java` | Crear | Acceso DB Tarea |
| `src/main/java/com/krakedev/proyectos/services/ProyectoService.java` | Crear | CRUD Proyecto |
| `src/main/java/com/krakedev/proyectos/services/EmpleadoService.java` | Crear | CRUD Empleado |
| `src/main/java/com/krakedev/proyectos/services/TareaService.java` | Crear | CRUD Tarea |
| `src/main/java/com/krakedev/proyectos/controllers/ProyectoController.java` | Crear | REST /api/proyectos |
| `src/main/java/com/krakedev/proyectos/controllers/EmpleadoController.java` | Crear | REST /api/empleados |
| `src/main/java/com/krakedev/proyectos/controllers/TareaController.java` | Crear | REST /api/tareas |
| `src/test/java/com/krakedev/proyectos/ProyectosApplicationTests.java` | Crear | Context load test |

---

## Task 1: Estructura Maven y dependencias

**Files:**
- Create: `pom.xml`
- Create: `src/main/java/com/krakedev/proyectos/ProyectosApplication.java`
- Create: `src/test/java/com/krakedev/proyectos/ProyectosApplicationTests.java`

- [ ] **Step 1: Crear pom.xml**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.3.5</version>
        <relativePath/>
    </parent>

    <groupId>com.krakedev</groupId>
    <artifactId>proyectos</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>proyectos</name>
    <description>Sistema de Gestión de Proyectos</description>
    <packaging>jar</packaging>

    <properties>
        <java.version>21</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

- [ ] **Step 2: Crear ProyectosApplication.java**

```java
package com.krakedev.proyectos;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class ProyectosApplication {
    public static void main(String[] args) {
        SpringApplication.run(ProyectosApplication.class, args);
    }
}
```

- [ ] **Step 3: Crear test de contexto (verifica que el contexto Spring carga sin errores)**

```java
package com.krakedev.proyectos;

import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class ProyectosApplicationTests {

    @Test
    void contextLoads() {
    }
}
```

- [ ] **Step 4: Crear base de datos en PostgreSQL**

Abre pgAdmin y ejecuta:
```sql
CREATE DATABASE proyectos_db;
```

- [ ] **Step 5: Commit manual**
```
git add pom.xml src/
git commit -m "chore: scaffold proyecto Spring Boot con dependencias Maven"
```

---

## Task 2: Configuración application.properties

**Files:**
- Create: `src/main/resources/application.properties`

- [ ] **Step 1: Crear application.properties**

Reemplaza `tu_usuario` y `tu_password` con tus credenciales de PostgreSQL:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/proyectos_db
spring.datasource.username=tu_usuario
spring.datasource.password=tu_password
spring.datasource.driver-class-name=org.postgresql.Driver

spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

- [ ] **Step 2: Verificar conexión**

En IntelliJ, ejecuta `ProyectosApplication` (Run > Run 'ProyectosApplication').

Consola debe mostrar:
```
Started ProyectosApplication in X.XXX seconds
```

Sin errores de conexión. Si hay `Connection refused`, verificar que PostgreSQL esté corriendo y las credenciales sean correctas.

- [ ] **Step 3: Commit manual**
```
git add src/main/resources/application.properties
git commit -m "chore: configurar conexión PostgreSQL en application.properties"
```

---

## Task 3: Entidad Proyecto

**Files:**
- Create: `src/main/java/com/krakedev/proyectos/entidades/Proyecto.java`

- [ ] **Step 1: Crear Proyecto.java**

```java
package com.krakedev.proyectos.entidades;

import com.fasterxml.jackson.annotation.JsonIgnore;
import jakarta.persistence.*;
import java.time.LocalDate;
import java.util.List;

@Entity
@Table(name = "proyectos")
public class Proyecto {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;

    @Column(nullable = false, length = 100)
    private String nombre;

    @Column(length = 250)
    private String descripcion;

    @Column(nullable = false)
    private LocalDate fechaInicio;

    @OneToMany(mappedBy = "proyecto")
    @JsonIgnore
    private List<Tarea> tareas;

    public Proyecto() {}

    public Proyecto(String nombre, String descripcion, LocalDate fechaInicio) {
        this.nombre = nombre;
        this.descripcion = descripcion;
        this.fechaInicio = fechaInicio;
    }

    public int getId() { return id; }
    public void setId(int id) { this.id = id; }
    public String getNombre() { return nombre; }
    public void setNombre(String nombre) { this.nombre = nombre; }
    public String getDescripcion() { return descripcion; }
    public void setDescripcion(String descripcion) { this.descripcion = descripcion; }
    public LocalDate getFechaInicio() { return fechaInicio; }
    public void setFechaInicio(LocalDate fechaInicio) { this.fechaInicio = fechaInicio; }
    public List<Tarea> getTareas() { return tareas; }
    public void setTareas(List<Tarea> tareas) { this.tareas = tareas; }
}
```

> **Nota:** `List<Tarea>` causará error de compilación hasta que Tarea.java exista (Task 5). IntelliJ mostrará error temporal — es esperado.

---

## Task 4: Entidad Empleado

**Files:**
- Create: `src/main/java/com/krakedev/proyectos/entidades/Empleado.java`

- [ ] **Step 1: Crear Empleado.java**

```java
package com.krakedev.proyectos.entidades;

import com.fasterxml.jackson.annotation.JsonIgnore;
import jakarta.persistence.*;
import java.util.List;

@Entity
@Table(name = "empleados")
public class Empleado {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;

    @Column(nullable = false, length = 100)
    private String nombre;

    @Column(nullable = false, length = 50)
    private String cargo;

    @ManyToMany(mappedBy = "empleados")
    @JsonIgnore
    private List<Tarea> tareas;

    public Empleado() {}

    public Empleado(String nombre, String cargo) {
        this.nombre = nombre;
        this.cargo = cargo;
    }

    public int getId() { return id; }
    public void setId(int id) { this.id = id; }
    public String getNombre() { return nombre; }
    public void setNombre(String nombre) { this.nombre = nombre; }
    public String getCargo() { return cargo; }
    public void setCargo(String cargo) { this.cargo = cargo; }
    public List<Tarea> getTareas() { return tareas; }
    public void setTareas(List<Tarea> tareas) { this.tareas = tareas; }
}
```

---

## Task 5: Entidad Tarea (relacional)

**Files:**
- Create: `src/main/java/com/krakedev/proyectos/entidades/Tarea.java`

- [ ] **Step 1: Crear Tarea.java**

```java
package com.krakedev.proyectos.entidades;

import jakarta.persistence.*;
import java.time.LocalDate;
import java.util.List;

@Entity
@Table(name = "tareas")
public class Tarea {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;

    @Column(nullable = false, length = 200)
    private String descripcion;

    @Column(nullable = false)
    private LocalDate fechaLimite;

    @Column(nullable = false)
    private double costoEstimado;

    @ManyToOne
    @JoinColumn(name = "proyecto_id", nullable = false)
    private Proyecto proyecto;

    @ManyToMany
    @JoinTable(
        name = "tarea_empleados",
        joinColumns = @JoinColumn(name = "tarea_id"),
        inverseJoinColumns = @JoinColumn(name = "empleado_id")
    )
    private List<Empleado> empleados;

    public Tarea() {}

    public Tarea(String descripcion, LocalDate fechaLimite, double costoEstimado, Proyecto proyecto) {
        this.descripcion = descripcion;
        this.fechaLimite = fechaLimite;
        this.costoEstimado = costoEstimado;
        this.proyecto = proyecto;
    }

    public int getId() { return id; }
    public void setId(int id) { this.id = id; }
    public String getDescripcion() { return descripcion; }
    public void setDescripcion(String descripcion) { this.descripcion = descripcion; }
    public LocalDate getFechaLimite() { return fechaLimite; }
    public void setFechaLimite(LocalDate fechaLimite) { this.fechaLimite = fechaLimite; }
    public double getCostoEstimado() { return costoEstimado; }
    public void setCostoEstimado(double costoEstimado) { this.costoEstimado = costoEstimado; }
    public Proyecto getProyecto() { return proyecto; }
    public void setProyecto(Proyecto proyecto) { this.proyecto = proyecto; }
    public List<Empleado> getEmpleados() { return empleados; }
    public void setEmpleados(List<Empleado> empleados) { this.empleados = empleados; }
}
```

- [ ] **Step 2: Ejecutar proyecto — Hibernate crea las tablas**

Run `ProyectosApplication`. Consola debe mostrar sentencias DDL:
```
Hibernate: create table empleados (...)
Hibernate: create table proyectos (...)
Hibernate: create table tarea_empleados (...)
Hibernate: create table tareas (...)
```

- [ ] **Step 3: Verificar tablas en pgAdmin**

En pgAdmin → proyectos_db → Schemas → public → Tables.
Deben aparecer: `empleados`, `proyectos`, `tareas`, `tarea_empleados`.

📸 **CAPTURA WHATSAPP:** Código fuente de `Tarea.java` mostrando `@ManyToOne` y `@ManyToMany` con `@JoinTable`.

📸 **CAPTURA WHATSAPP:** Consola IntelliJ con las sentencias `CREATE TABLE...` de Hibernate.

- [ ] **Step 4: Commit manual**
```
git add src/main/java/com/krakedev/proyectos/entidades/
git commit -m "feat: agregar entidades JPA Proyecto, Empleado y Tarea con relaciones"
```

---

## Task 6: Repositories

**Files:**
- Create: `src/main/java/com/krakedev/proyectos/repositories/ProyectoRepository.java`
- Create: `src/main/java/com/krakedev/proyectos/repositories/EmpleadoRepository.java`
- Create: `src/main/java/com/krakedev/proyectos/repositories/TareaRepository.java`

- [ ] **Step 1: Crear ProyectoRepository.java**

```java
package com.krakedev.proyectos.repositories;

import com.krakedev.proyectos.entidades.Proyecto;
import org.springframework.data.jpa.repository.JpaRepository;

public interface ProyectoRepository extends JpaRepository<Proyecto, Integer> {
}
```

- [ ] **Step 2: Crear EmpleadoRepository.java**

```java
package com.krakedev.proyectos.repositories;

import com.krakedev.proyectos.entidades.Empleado;
import org.springframework.data.jpa.repository.JpaRepository;

public interface EmpleadoRepository extends JpaRepository<Empleado, Integer> {
}
```

- [ ] **Step 3: Crear TareaRepository.java**

```java
package com.krakedev.proyectos.repositories;

import com.krakedev.proyectos.entidades.Tarea;
import org.springframework.data.jpa.repository.JpaRepository;

public interface TareaRepository extends JpaRepository<Tarea, Integer> {
}
```

- [ ] **Step 4: Commit manual**
```
git add src/main/java/com/krakedev/proyectos/repositories/
git commit -m "feat: agregar repositories JpaRepository para las tres entidades"
```

---

## Task 7: Services

**Files:**
- Create: `src/main/java/com/krakedev/proyectos/services/ProyectoService.java`
- Create: `src/main/java/com/krakedev/proyectos/services/EmpleadoService.java`
- Create: `src/main/java/com/krakedev/proyectos/services/TareaService.java`

- [ ] **Step 1: Crear ProyectoService.java**

```java
package com.krakedev.proyectos.services;

import com.krakedev.proyectos.entidades.Proyecto;
import com.krakedev.proyectos.repositories.ProyectoRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Optional;

@Service
public class ProyectoService {

    @Autowired
    private ProyectoRepository proyectoRepository;

    public Proyecto save(Proyecto proyecto) {
        return proyectoRepository.save(proyecto);
    }

    public List<Proyecto> findAll() {
        return proyectoRepository.findAll();
    }

    public Optional<Proyecto> findById(int id) {
        return proyectoRepository.findById(id);
    }

    public Proyecto update(int id, Proyecto proyecto) {
        proyecto.setId(id);
        return proyectoRepository.save(proyecto);
    }

    public void delete(int id) {
        proyectoRepository.deleteById(id);
    }
}
```

- [ ] **Step 2: Crear EmpleadoService.java**

```java
package com.krakedev.proyectos.services;

import com.krakedev.proyectos.entidades.Empleado;
import com.krakedev.proyectos.repositories.EmpleadoRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Optional;

@Service
public class EmpleadoService {

    @Autowired
    private EmpleadoRepository empleadoRepository;

    public Empleado save(Empleado empleado) {
        return empleadoRepository.save(empleado);
    }

    public List<Empleado> findAll() {
        return empleadoRepository.findAll();
    }

    public Optional<Empleado> findById(int id) {
        return empleadoRepository.findById(id);
    }

    public Empleado update(int id, Empleado empleado) {
        empleado.setId(id);
        return empleadoRepository.save(empleado);
    }

    public void delete(int id) {
        empleadoRepository.deleteById(id);
    }
}
```

- [ ] **Step 3: Crear TareaService.java**

```java
package com.krakedev.proyectos.services;

import com.krakedev.proyectos.entidades.Tarea;
import com.krakedev.proyectos.repositories.TareaRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class TareaService {

    @Autowired
    private TareaRepository tareaRepository;

    public Tarea save(Tarea tarea) {
        return tareaRepository.save(tarea);
    }

    public List<Tarea> findAll() {
        return tareaRepository.findAll();
    }
}
```

- [ ] **Step 4: Commit manual**
```
git add src/main/java/com/krakedev/proyectos/services/
git commit -m "feat: agregar services con CRUD para Proyecto, Empleado y Tarea"
```

---

## Task 8: Controllers REST

**Files:**
- Create: `src/main/java/com/krakedev/proyectos/controllers/ProyectoController.java`
- Create: `src/main/java/com/krakedev/proyectos/controllers/EmpleadoController.java`
- Create: `src/main/java/com/krakedev/proyectos/controllers/TareaController.java`

- [ ] **Step 1: Crear ProyectoController.java**

```java
package com.krakedev.proyectos.controllers;

import com.krakedev.proyectos.entidades.Proyecto;
import com.krakedev.proyectos.services.ProyectoService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/proyectos")
public class ProyectoController {

    @Autowired
    private ProyectoService proyectoService;

    @PostMapping("/")
    public ResponseEntity<?> save(@RequestBody Proyecto proyecto) {
        try {
            return ResponseEntity.ok(proyectoService.save(proyecto));
        } catch (Exception e) {
            return ResponseEntity.internalServerError().body(e.getMessage());
        }
    }

    @GetMapping("/")
    public ResponseEntity<?> findAll() {
        try {
            List<Proyecto> proyectos = proyectoService.findAll();
            return ResponseEntity.ok(proyectos);
        } catch (Exception e) {
            return ResponseEntity.internalServerError().body(e.getMessage());
        }
    }

    @GetMapping("/{id}")
    public ResponseEntity<?> findById(@PathVariable int id) {
        try {
            var result = proyectoService.findById(id);
            if (result.isPresent()) {
                return ResponseEntity.ok(result.get());
            } else {
                return ResponseEntity.notFound().build();
            }
        } catch (Exception e) {
            return ResponseEntity.internalServerError().body(e.getMessage());
        }
    }

    @PutMapping("/{id}")
    public ResponseEntity<?> update(@PathVariable int id, @RequestBody Proyecto proyecto) {
        try {
            return ResponseEntity.ok(proyectoService.update(id, proyecto));
        } catch (Exception e) {
            return ResponseEntity.internalServerError().body(e.getMessage());
        }
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<?> delete(@PathVariable int id) {
        try {
            proyectoService.delete(id);
            return ResponseEntity.noContent().build();
        } catch (Exception e) {
            return ResponseEntity.internalServerError().body(e.getMessage());
        }
    }
}
```

- [ ] **Step 2: Crear EmpleadoController.java**

```java
package com.krakedev.proyectos.controllers;

import com.krakedev.proyectos.entidades.Empleado;
import com.krakedev.proyectos.services.EmpleadoService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/empleados")
public class EmpleadoController {

    @Autowired
    private EmpleadoService empleadoService;

    @PostMapping("/")
    public ResponseEntity<?> save(@RequestBody Empleado empleado) {
        try {
            return ResponseEntity.ok(empleadoService.save(empleado));
        } catch (Exception e) {
            return ResponseEntity.internalServerError().body(e.getMessage());
        }
    }

    @GetMapping("/")
    public ResponseEntity<?> findAll() {
        try {
            List<Empleado> empleados = empleadoService.findAll();
            return ResponseEntity.ok(empleados);
        } catch (Exception e) {
            return ResponseEntity.internalServerError().body(e.getMessage());
        }
    }

    @GetMapping("/{id}")
    public ResponseEntity<?> findById(@PathVariable int id) {
        try {
            var result = empleadoService.findById(id);
            if (result.isPresent()) {
                return ResponseEntity.ok(result.get());
            } else {
                return ResponseEntity.notFound().build();
            }
        } catch (Exception e) {
            return ResponseEntity.internalServerError().body(e.getMessage());
        }
    }

    @PutMapping("/{id}")
    public ResponseEntity<?> update(@PathVariable int id, @RequestBody Empleado empleado) {
        try {
            return ResponseEntity.ok(empleadoService.update(id, empleado));
        } catch (Exception e) {
            return ResponseEntity.internalServerError().body(e.getMessage());
        }
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<?> delete(@PathVariable int id) {
        try {
            empleadoService.delete(id);
            return ResponseEntity.noContent().build();
        } catch (Exception e) {
            return ResponseEntity.internalServerError().body(e.getMessage());
        }
    }
}
```

- [ ] **Step 3: Crear TareaController.java**

```java
package com.krakedev.proyectos.controllers;

import com.krakedev.proyectos.entidades.Tarea;
import com.krakedev.proyectos.services.TareaService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/tareas")
public class TareaController {

    @Autowired
    private TareaService tareaService;

    @PostMapping("/")
    public ResponseEntity<?> save(@RequestBody Tarea tarea) {
        try {
            return ResponseEntity.ok(tareaService.save(tarea));
        } catch (Exception e) {
            return ResponseEntity.internalServerError().body(e.getMessage());
        }
    }

    @GetMapping("/")
    public ResponseEntity<?> findAll() {
        try {
            List<Tarea> tareas = tareaService.findAll();
            return ResponseEntity.ok(tareas);
        } catch (Exception e) {
            return ResponseEntity.internalServerError().body(e.getMessage());
        }
    }
}
```

- [ ] **Step 4: Ejecutar proyecto final**

Run `ProyectosApplication`. Verificar en consola:
```
Tomcat started on port 8080
Started ProyectosApplication in X.XXX seconds
```

- [ ] **Step 5: Commit manual**
```
git add src/main/java/com/krakedev/proyectos/controllers/
git commit -m "feat: agregar controllers REST para Proyecto, Empleado y Tarea"
```

---

## Task 9: Pruebas con Postman/Insomnia

- [ ] **Step 1: Registrar Empleado (POST)**

```
POST http://localhost:8080/api/empleados/
Content-Type: application/json

{
    "nombre": "Diana Rojas",
    "cargo": "Desarrollador Senior"
}
```

Respuesta esperada `200 OK`:
```json
{
    "id": 1,
    "nombre": "Diana Rojas",
    "cargo": "Desarrollador Senior"
}
```

- [ ] **Step 2: Registrar Proyecto (POST)**

```
POST http://localhost:8080/api/proyectos/
Content-Type: application/json

{
    "nombre": "E-Commerce Plataforma",
    "descripcion": "Desarrollo del nuevo portal de ventas online",
    "fechaInicio": "2026-05-20"
}
```

Respuesta esperada `200 OK`:
```json
{
    "id": 1,
    "nombre": "E-Commerce Plataforma",
    "descripcion": "Desarrollo del nuevo portal de ventas online",
    "fechaInicio": "2026-05-20"
}
```

- [ ] **Step 3: Registrar Tarea con relaciones (POST)**

```
POST http://localhost:8080/api/tareas/
Content-Type: application/json

{
    "descripcion": "Diseñar e implementar el modelo de datos para la base de datos",
    "fechaLimite": "2026-06-15",
    "costoEstimado": 450.50,
    "proyecto": {
        "id": 1
    },
    "empleados": [
        {
            "id": 1
        }
    ]
}
```

Respuesta esperada `200 OK`:
```json
{
    "id": 1,
    "descripcion": "Diseñar e implementar el modelo de datos para la base de datos",
    "fechaLimite": "2026-06-15",
    "costoEstimado": 450.5,
    "proyecto": {
        "id": 1,
        "nombre": "E-Commerce Plataforma",
        "descripcion": "Desarrollo del nuevo portal de ventas online",
        "fechaInicio": "2026-05-20"
    },
    "empleados": [
        {
            "id": 1,
            "nombre": "Diana Rojas",
            "cargo": "Desarrollador Senior"
        }
    ]
}
```

- [ ] **Step 4: Consultar todas las Tareas (GET)**

```
GET http://localhost:8080/api/tareas/
```

Verificar que el JSON devuelva la tarea con `proyecto` y `empleados` anidados.

📸 **CAPTURA WHATSAPP:** Postman/Insomnia mostrando resultado exitoso del `GET /api/tareas/` con JSON completo.

- [ ] **Step 5: Commit final manual**
```
git add .
git commit -m "feat: implementación completa del sistema de gestión de proyectos"
git push origin main
```
