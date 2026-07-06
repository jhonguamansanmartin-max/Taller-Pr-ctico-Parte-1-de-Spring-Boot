# Sistema de Gestión de Proyectos — Spring Boot

**Fecha:** 2026-07-06  
**Stack:** Spring Boot 3.x, Java 21, PostgreSQL, Maven  
**Group:** com.krakedev | **Artifact:** proyectos

---

## Arquitectura

Capas estándar por paquete:

```
com.krakedev.proyectos/
├── entidades/       — JPA entities (Proyecto, Empleado, Tarea)
├── repositories/    — interfaces JpaRepository
├── services/        — lógica CRUD
├── controllers/     — endpoints REST
└── ProyectosApplication.java
```

---

## Dependencias (pom.xml)

- `spring-boot-starter-web`
- `spring-boot-starter-data-jpa`
- `postgresql` (runtime, scope runtime)

---

## Base de Datos

- Nombre: `proyectos_db`
- Motor: PostgreSQL (local)
- DDL: `spring.jpa.hibernate.ddl-auto=update` (Hibernate crea tablas automáticamente)
- SQL visible: `spring.jpa.show-sql=true`

---

## Entidades JPA

### Proyecto
- `id` (int) — @Id, @GeneratedValue IDENTITY
- `nombre` (String) — @Column(nullable=false, length=100)
- `descripcion` (String) — @Column(length=250)
- `fechaInicio` (LocalDate) — @Column(nullable=false)
- `tareas` (List\<Tarea\>) — @OneToMany(mappedBy="proyecto"), @JsonIgnore

### Empleado
- `id` (int) — @Id, @GeneratedValue IDENTITY
- `nombre` (String) — @Column(nullable=false, length=100)
- `cargo` (String) — @Column(nullable=false, length=50)
- `tareas` (List\<Tarea\>) — @ManyToMany(mappedBy="empleados"), @JsonIgnore

### Tarea (entidad relacional)
- `id` (int) — @Id, @GeneratedValue IDENTITY
- `descripcion` (String) — @Column(nullable=false, length=200)
- `fechaLimite` (LocalDate) — @Column(nullable=false)
- `costoEstimado` (double) — @Column(nullable=false)
- `proyecto` (Proyecto) — @ManyToOne, @JoinColumn(name="proyecto_id", nullable=false)
- `empleados` (List\<Empleado\>) — @ManyToMany, @JoinTable(name="tarea_empleados", joinColumns=@JoinColumn(name="tarea_id"), inverseJoinColumns=@JoinColumn(name="empleado_id"))

---

## Tablas generadas por Hibernate

- `proyectos`
- `empleados`
- `tareas`
- `tarea_empleados` (tabla intermedia ManyToMany)

---

## Repositories

Interfaces que extienden `JpaRepository<T, Integer>`:
- `ProyectoRepository`
- `EmpleadoRepository`
- `TareaRepository`

---

## Services

Clases `@Service` con CRUD completo via repository:
- `ProyectoService` — save, findAll, findById, update, delete
- `EmpleadoService` — save, findAll, findById, update, delete
- `TareaService` — save, findAll

---

## Controllers REST

Todos usan `ResponseEntity<?>` + try-catch → 500 en error.

| Controller | Base URL | Métodos |
|---|---|---|
| ProyectoController | /api/proyectos | POST /, GET /, GET /{id}, PUT /{id}, DELETE /{id} |
| EmpleadoController | /api/empleados | POST /, GET /, GET /{id}, PUT /{id}, DELETE /{id} |
| TareaController | /api/tareas | POST /, GET / |

---

## Flujo de prueba (Postman)

1. POST /api/empleados → crear empleado
2. POST /api/proyectos → crear proyecto
3. POST /api/tareas → crear tarea con proyecto.id y empleados[{id}]
4. GET /api/tareas → verificar JSON con relaciones completas

---

## Entrega

- Repositorio GitHub con código completo
- Capturas WhatsApp en puntos indicados con 📸
