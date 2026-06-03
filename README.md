# tarazona-post1-u10

**Programación Web — Unidad 10: Pruebas de Software en Aplicaciones Web**  


---

## Tecnologías

| Tecnología              | Versión  | Rol                                          |
|-------------------------|----------|----------------------------------------------|
| Java                    | 17       | Lenguaje                                     |
| Spring Boot             | 3.2.5    | Framework principal                          |
| Spring Data JPA         | 3.2.5    | Persistencia                                 |
| H2 Database             | Runtime  | Base de datos en memoria (app y pruebas)     |
| JUnit 5                 | 5.10.x   | Motor de pruebas                             |
| Mockito                 | 5.x      | Mocks para pruebas unitarias                 |
| AssertJ                 | 3.x      | Aserciones fluidas                           |
| MockMvc                 | incluido | Simulación de peticiones HTTP en pruebas     |
| JaCoCo                  | 0.8.11   | Medición de cobertura de código              |
| Maven                   | 3.9.x    | Gestor de dependencias y build               |

---

## Funcionamiento

El proyecto implementa una API REST de gestión de tareas con tres capas probadas de forma independiente:

- **`TareaServiceTest`** — pruebas unitarias con `@ExtendWith(MockitoExtension.class)`. El repositorio es un `@Mock`; el servicio recibe el mock por `@InjectMocks`. Valida lógica de negocio sin base de datos.

- **`TareaControllerTest`** — pruebas de la capa web con `@WebMvcTest`. Carga solo el contexto del controlador. El servicio es un `@MockBean`. Las peticiones HTTP se simulan con `MockMvc`.

- **`TareaRepositoryTest`** — pruebas de la capa de persistencia con `@DataJpaTest`. Usa H2 en memoria y `TestEntityManager` para insertar datos de prueba. Los cambios se revierten automáticamente entre tests.

- **JaCoCo** — configurado con `prepare-agent`, `report` (genera `target/site/jacoco/index.html`) y `check` con umbral mínimo del **70 %** de cobertura de líneas en el paquete `service`.

---

## Estructura

```
src/
├── main/java/com/universidad/tareas/
│   ├── TareasApplication.java
│   ├── controller/TareaController.java
│   ├── exception/TareaNotFoundException.java
│   ├── model/Tarea.java
│   ├── repository/TareaRepository.java
│   └── service/TareaService.java
└── test/java/com/universidad/tareas/
    ├── controller/TareaControllerTest.java   ← @WebMvcTest
    ├── repository/TareaRepositoryTest.java   ← @DataJpaTest
    └── service/TareaServiceTest.java         ← Mockito puro
```

---

## Ejecución

```bash
# Ejecutar todos los tests
mvn test

# Ejecutar una clase específica
mvn test -Dtest=TareaServiceTest
mvn test -Dtest=TareaControllerTest
mvn test -Dtest=TareaRepositoryTest

# Generar reporte JaCoCo y verificar umbral del 70%
mvn clean test jacoco:check

# Ver el reporte de cobertura
# Abrir en el navegador: target/site/jacoco/index.html
```

---

