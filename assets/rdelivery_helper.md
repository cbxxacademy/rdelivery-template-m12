# Rocket Delivery Helper — Module 12

## Overview

This module builds on Module 11 by transitioning from **MVC with Thymeleaf views** to **RESTful APIs with JSON responses**. You will work in **TDD (Test-Driven Development)**: write the service tests before the service methods, and the controller tests before the controller methods. Along the way you will implement Native SQL queries, DTOs, and `@RestController` endpoints, and work with global exception handling and JWT authentication.

---

## What Changed from Module 11?

| Concept | Module 11 | Module 12 |
|---------|-----------|-----------|
| **Controller** | `@Controller` → returns HTML views | `@RestController` → returns JSON data |
| **Repository** | JPA auto-generated (`save()`, `findAll()`) | Native SQL queries with `@Query(nativeQuery = true)` |
| **Data Transfer** | Entity objects passed directly to views | DTOs (Data Transfer Objects) shape the API responses |
| **Service** | Works with entities directly | Maps entities ↔ DTOs, handles business logic |
| **Views** | Thymeleaf HTML templates | No views — JSON responses only (for API) |
| **Authentication** | Form login (session-based) | JWT token-based (stateless) for APIs |
| **Error Handling** | Thymeleaf error pages | `@RestControllerAdvice` with JSON error responses |
| **Testing** | Manual testing via browser/DataSeeder | TDD: automated tests written first, with JUnit 5 + Mockito (service unit tests) and JUnit 5 + MockMvc (controller integration tests) |

---

## Architecture Pattern

This module follows a **dual architecture**:

```
API Path:    Client (Postman) → @RestController → Service → Repository (Native SQL) → Database
                                      ↕ DTOs ↕

Backoffice:  Browser → @Controller → Service → Repository (JPA) → Database
                          ↕ Thymeleaf Views ↕
```

**Implementation Order:**
```
1. Native SQL Queries → 2. Service Tests → 3. DTOs → 4. Service Methods → 5. Controller Tests → 6. Controller Methods
```

**Why are tests in the middle?** In TDD, you write each test *before* the code it tests. See [Testing Strategy](#testing-strategy--unit-testing-vs-integration-testing).

> **Note:** The backoffice (`@Controller`) side from Module 11 already works with JPA. Module 12 adds the API side (`@RestController`) that uses DTOs and Native SQL.

---

## Key Concepts

### What is a DTO? (Data Transfer Object)

A DTO is a simple Java class that defines the **shape of data** sent to or received from the API. It separates your database structure (entity) from what the client sees (API response).

**Why use DTOs?**
- The client doesn't need to see every database column (e.g., passwords, internal IDs)
- API responses can combine data from multiple tables (e.g., restaurant + average rating)
- You control the exact JSON field names using `@JsonProperty`

**Entity (what the database stores):**
```java
@Entity
@Table(name = "restaurants")
public class Restaurant {
    @Id
    private Integer id;
    private String name;
    @Column(name = "price_range")
    private int priceRange;     // camelCase in Java
    // ... many more fields
}
```

**DTO (what the API returns):**
```java
@Getter @Setter
@AllArgsConstructor @NoArgsConstructor
public class ApiRestaurantDTO {
    private int id;
    private String name;
    @JsonProperty("price_range")    // JSON key will be snake_case
    private int priceRange;
    private int rating;             // computed field, not stored in DB
}
```

> **Key:** Use `@JsonProperty("snake_case")` when the JSON field name differs from the Java field name.

---

### What is a Native SQL Query?

In Module 11, Spring Data JPA automatically generated SQL queries from method names. In Module 12, you write the SQL yourself using `@Query(nativeQuery = true)`.

**Module 11 (JPA auto-generated):**
```java
public interface RestaurantRepository extends JpaRepository<Restaurant, Integer> {
    // JPA automatically creates: SELECT * FROM restaurants WHERE id = ?
    Optional<Restaurant> findById(int id);
}
```

**Module 12 (Native SQL — you write it):**
```java
@Query(nativeQuery = true, value = """
    SELECT * FROM restaurants WHERE id = :restaurantId
""")
Optional<Restaurant> findRestaurantById(@Param("restaurantId") int restaurantId);
```

**When to use Native SQL:**
- Complex queries with JOINs and aggregations (e.g., average rating)
- When you need full control over the SQL
- For INSERT, UPDATE, DELETE operations with `@Modifying` + `@Transactional`

**Native SQL patterns:**

| Operation | Annotations Needed | Return Type |
|-----------|-------------------|-------------|
| SELECT (single) | `@Query` | `Optional<Entity>` |
| SELECT (list) | `@Query` | `List<Entity>` or `List<Object[]>` |
| SELECT (computed) | `@Query` | `List<Object[]>` (raw rows) |
| INSERT | `@Modifying` + `@Transactional` + `@Query` | `void` |
| UPDATE | `@Modifying` + `@Transactional` + `@Query` | `void` |
| DELETE | `@Modifying` + `@Transactional` + `@Query` | `void` |

**Important:** When your SQL returns computed columns (like `COALESCE(CEIL(...)) AS rating`), you must use `List<Object[]>` and manually map each column to a DTO in the service layer.

---

### @RestController vs @Controller

| Feature | `@Controller` (Module 11) | `@RestController` (Module 12) |
|---------|--------------------------|-------------------------------|
| Returns | View name (String) → Thymeleaf renders HTML | Java object → Jackson serializes to JSON |
| Annotation | `@Controller` | `@RestController` |
| Response | `return "restaurant/restaurantList"` | `return ResponseEntity.ok(dto)` |
| Data binding | `Model model` + `model.addAttribute(...)` | `@RequestBody` + `@ResponseBody` (auto) |
| Validation | `BindingResult` + Thymeleaf errors | `@Valid` + Exception handler returns JSON |

**Example comparison:**

```java
// Module 11 — @Controller
@Controller
@RequestMapping("/backoffice/restaurants")
public class RestaurantController {
    @GetMapping
    public String listAll(Model model) {
        model.addAttribute("restaurants", service.findAll());
        return "restaurant/restaurantList";  // returns HTML view name
    }
}

// Module 12 — @RestController
@RestController
public class RestaurantApiController {
    @GetMapping("/api/restaurants")
    public ResponseEntity<Object> getAll() {
        List<ApiRestaurantDTO> dtos = service.getAllRestaurantsAsDTO();
        return ResponseBuilder.buildOkResponse(dtos);  // returns JSON
    }
}
```

---

### ResponseEntity and ResponseBuilder

`ResponseEntity<>` lets you control the HTTP status code and response body.

```java
// Direct usage
return ResponseEntity.ok(data);                              // 200 OK
return ResponseEntity.status(HttpStatus.CREATED).body(data); // 201 Created
return ResponseEntity.status(HttpStatus.NOT_FOUND).body(err);// 404 Not Found

// Using ResponseBuilder utility (provided in the project)
return ResponseBuilder.buildOkResponse(data);      // { "message": "Success", "data": {...} }
return ResponseBuilder.buildCreatedResponse(data); // { "message": "Success", "data": {...} }
```

The `ResponseBuilder` wraps your data in a standard format:
```json
{
    "message": "Success",
    "data": { ... your DTO ... }
}
```

---

### Global Exception Handling

Instead of try-catch in every controller, Module 12 uses `@RestControllerAdvice` to catch exceptions globally and return consistent JSON error responses.

**How it works:**
1. Controller throws a custom exception (e.g., `throw new ResourceNotFoundException("...")`)
2. `ApiExceptionHandler` catches it automatically
3. Returns a JSON error response with the correct HTTP status

**Custom exceptions provided:**
- `ResourceNotFoundException` → returns **404 Not Found**
- `BadRequestException` → returns **400 Bad Request**
- `ValidationException` → returns **400 Bad Request** (with validation details)

**Error response format:**
```json
{
    "error": "Not Found",
    "details": "Restaurant with id 999 not found"
}
```

**Usage in controllers:**
```java
@GetMapping("/api/restaurants/{id}")
public ResponseEntity<Object> getById(@PathVariable int id) {
    ApiRestaurantDTO dto = service.getRestaurantById(id)
        .orElseThrow(() -> new ResourceNotFoundException(
            String.format("Restaurant with id %d not found", id)
        ));
    return ResponseBuilder.buildOkResponse(dto);
}
```

> **Key:** You never need to write try-catch blocks in your API controllers. Just throw the appropriate exception and the handler does the rest.

---

### JWT Authentication

Module 12 secures the API endpoints with JWT (JSON Web Tokens).

**Flow:**
1. Client sends `POST /api/auth` with email + password
2. Server validates credentials and returns a JWT token
3. Client includes the token in subsequent requests: `Authorization: Bearer <token>`
4. `JwtTokenFilter` validates the token on every API request

**Security configuration (already provided):**
- `/api/auth` → public (no token needed)
- `/api/**` → requires valid JWT token
- `/backoffice/**` → uses form login (session-based, separate from API)

> **Note:** In controller integration tests, `@AutoConfigureMockMvc(addFilters = false)` disables the JWT filter so tests don't need tokens.

---

### Testing Strategy — Unit Testing vs Integration Testing

You write two kinds of automated tests in this module:

- **Service tests** are **unit tests**. They check one service class on its own (Step 2).
- **Controller tests** are **integration tests**. They check that all the layers work together (Step 5).

#### 1. Introduction to TDD

In Test-Driven Development, a test describes the expected behavior *before* the code exists. You repeat a short cycle:

1. **Red:** write a test and see it fail. This proves the test can detect missing code.
2. **Green:** write just enough code to make it pass.
3. **Refactor:** clean up the code while the tests stay green.

**Why is TDD applied twice?** Services and controllers have different jobs, so each layer gets its own cycle:

| Cycle | Red | Green | Question it answers |
|-------|-----|-------|---------------------|
| **Services** | Step 2 | Steps 3–4 | Is the business logic correct? |
| **Controllers** | Step 5 | Step 6 | Does the endpoint return the right HTTP response? |

Finishing the services first also makes problems easier to find. If a controller test fails while the service tests are green, look first at the controller, the SQL, or the data.

> **Tip:** Commit the failing test first, then commit the code that makes it pass. Your Git history will show that you worked in TDD.

#### 2. Unit Testing with JUnit 5 and Mockito

A unit test checks one class **in isolation**. In `RestaurantServiceTest` (Step 2), only `RestaurantService` is real:

```
RestaurantServiceTest → RestaurantService → mocked RestaurantRepository (stops here)
```

**Why mock the repository?** A mock is a fake object that you control. With `when(...).thenReturn(...)`, you decide what the repository returns, and the test checks what the service does with it. No SQL runs, so no database is required. Spring does not start either, so these tests are fast.

**What to validate:**
- The DTO contains the correct values (entity-to-DTO conversion)
- The business rules are applied (e.g., an order status that is not allowed is rejected)
- The failure paths work (e.g., an unknown ID returns `Optional.empty()`)
- The correct repository method is called for create, update and delete (Mockito's `verify(...)`)

#### 3. Integration Testing with JUnit 5 and MockMvc

An integration test checks that several layers work **together**. In `RestaurantApiControllerTest` (Step 5), MockMvc simulates an HTTP request, and every layer behind it is real:

```
RestaurantApiControllerTest → MockMvc → RestaurantApiController → RestaurantService → RestaurantRepository → seeded database
```

1. MockMvc sends the simulated request to the controller, without starting a web server
2. The controller calls the service, and the service calls the repository
3. The repository runs your native SQL on your MySQL database, which `DataSeeder` fills with sample data when Spring starts
4. The result comes back as a JSON response, and the test checks it

**What to validate:**
- The HTTP status code (200, 201, 400, 404)
- The JSON structure and field names (e.g., `$.message`, `$.data.price_range`)
- The values in the response
- The failure paths (e.g., an unknown ID returns 404, an invalid request body returns 400)

> **Important:** These tests use your real database, and their changes stay there. Seeded names are random, so do not expect a specific one. For update and delete tests, create a new record first and use its ID.

> **Watch out:** A "not found" test can pass before you write the endpoint, because Spring also returns 404 for a URL that does not exist. Rely on the success test to see **red**.

#### Which tool does what?

| Tool | Purpose | Used in | Example |
|------|---------|---------|---------|
| **JUnit 5** | Runs the tests and checks the results | Both kinds of tests | `@Test`, `assertEquals(...)` |
| **Mockito** | Replaces real dependencies with mocks | Service unit tests | `@Mock`, `when(...).thenReturn(...)` |
| **MockMvc** | Simulates HTTP requests and checks the responses | Controller integration tests | `mockMvc.perform(get(...))`, `status().isOk()` |

> **Note:** Despite its name, MockMvc does not mock your services or repositories. It only replaces the web server and the HTTP client.

#### Unit Testing vs Integration Testing

| | Unit Testing (Step 2) | Integration Testing (Step 5) |
|---|---|---|
| **Example** | `RestaurantServiceTest` | `RestaurantApiControllerTest` |
| **Target** | One service class | An API endpoint and every layer behind it |
| **Dependencies** | Mocked repositories | Real services and repositories |
| **Database** | Not required | Required (MySQL, with seeded data) |
| **Annotations** | `@ExtendWith(MockitoExtension.class)`, `@Mock`, `@InjectMocks` | `@SpringBootTest`, `@AutoConfigureMockMvc`, `@Autowired` |
| **Assertions** | On Java objects: `assertEquals(...)`, `assertTrue(...)` | On the HTTP response: `status()`, `jsonPath(...)` |

#### Why MockMvc does not replace service unit tests

A MockMvc test does run your service methods, but only **indirectly**, on the way to the database. You still need isolated service unit tests because:

- **They show where the problem is.** A failing MockMvc test could come from the controller, the service, the SQL or the data. A failing service test points to the service.
- **They reach more cases.** A mock can return any result you need, even one that is hard to create in a real database.
- **They come first.** In Step 2, there is no endpoint for MockMvc to call yet.

The same "restaurant not found" scenario shows the difference:

| Test | What it checks |
|------|----------------|
| `RestaurantServiceTest.testGetRestaurantById_NotFound` | The service returns an empty `Optional` when the mocked repository finds nothing |
| `RestaurantApiControllerTest.testGetRestaurantById_Failure_NotFound` | The API returns **404 Not Found** when the ID is not in the real database |

The reverse is also true: service unit tests never run your SQL or check your JSON, so they cannot replace integration tests. **You need both.**

---

## Naming Conventions

| Location | Convention | Example |
|----------|-----------|---------|
| Database Table | snake_case | `order_statuses`, `restaurants` |
| Database Column | snake_case | `price_range`, `user_id` |
| Java Class | PascalCase | `OrderStatus`, `Restaurant` |
| Java Variable | camelCase | `priceRange`, `userId` |
| Java File Name | PascalCase.java | `OrderStatus.java` |
| DTO Class | ApiXxxDTO.java | `ApiRestaurantDTO.java` |
| JSON Response | snake_case | `"price_range": 2`, `"user_id": 3` |
| API Endpoint | kebab-case | `/api/order-statuses`, `/api/restaurants` |
| Service Test Class | XxxServiceTest.java | `RestaurantServiceTest.java` |
| Controller Test Class | XxxApiControllerTest.java | `RestaurantApiControllerTest.java` |

> **Tip:** Use `@JsonProperty("snake_case_name")` on DTO fields when Java uses camelCase but the API response needs snake_case.

---

## DTO Organization

DTOs are organized by entity in subfolders:

```
dtos/
├── address/          → ApiAddressDTO
├── auth/             → AuthRequestDTO, AuthResponseSuccessDTO, AuthResponseErrorDTO
├── courier/          → ApiCourierDTO
├── courierStatus/    → ApiCourierStatusDTO
├── customer/         → ApiCustomerDTO
├── employee/         → ApiEmployeeDTO
├── order/            → ApiOrderDTO, ApiCreateOrderDTO, ApiUpdateOrderDTO, ...
├── orderStatus/      → ApiOrderStatusDTO, ApiOrderStatusCrudDTO
├── product/          → ApiProductDTO, ApiCreateProductDTO, ApiProductForOrderApiDTO
├── productOrder/     → ApiProductOrderDTO
├── response/         → ApiResponseDTO, ApiErrorDTO, ApiResponseStatusDTO
├── restaurant/       → ApiRestaurantDTO, ApiCreateRestaurantDTO, ApiRestaurantRatingDTO
└── user/             → ApiUserDTO, ApiCreateUserDTO, ApiAccountDTO, ...
```

**Common DTO patterns:**
- `ApiXxxDTO` → Response DTO (what the API returns)
- `ApiCreateXxxDTO` → Request DTO for create operations (what the client sends)
- `ApiUpdateXxxDTO` → Request DTO for update operations

---

## Development Workflow

### Step 1: Write Native SQL Queries (Repository)

Write the actual SQL for each CRUD operation.

**Location:** `src/main/java/com/rocketFoodDelivery/rocketFood/repository/`

**Tasks:**
- Replace `// todo:` comments with actual SQL statements
- Use `:paramName` for query parameters
- Add `@Modifying` + `@Transactional` for INSERT/UPDATE/DELETE
- Run each query in DBeaver and confirm the result before moving on

> **Important:** The repository already has complex queries implemented (e.g., `findRestaurantWithAverageRatingById` with JOINs and aggregation). Study those as reference for simpler CRUD queries.

---

### Step 2: Write Service Tests

Write unit tests for the service methods **before** writing the methods themselves. Each test describes what a service method should return.

**Location:** `src/test/java/com/rocketFoodDelivery/rocketFood/service/` (create this folder)

**Tasks:**
- Create one test class per service (e.g., `RestaurantServiceTest`)
- Mock the repositories with Mockito, so the tests do not need a database
- Test each CRUD method you plan to write in Step 4
- Test both success and "not found" scenarios

**Example:**

```java
@ExtendWith(MockitoExtension.class)          // Enables Mockito, without loading Spring
public class RestaurantServiceTest {

    @Mock
    private RestaurantRepository restaurantRepository;  // Fake repository

    @Mock
    private AddressRepository addressRepository;

    @InjectMocks
    private RestaurantService restaurantService;        // Real service using the fake repositories

    @Test
    public void testGetRestaurantById_Success() {
        Object[] row = {1, "Pizza Place", 2, 4};        // id, name, price_range, rating
        when(restaurantRepository.findRestaurantWithAverageRatingById(1))
                .thenReturn(Collections.singletonList(row));

        Optional<ApiRestaurantDTO> result = restaurantService.getRestaurantById(1);

        assertTrue(result.isPresent());
        assertEquals("Pizza Place", result.get().getName());
        assertEquals(4, result.get().getRating());
    }

    @Test
    public void testGetRestaurantById_NotFound() {
        when(restaurantRepository.findRestaurantWithAverageRatingById(999))
                .thenReturn(Collections.emptyList());

        assertTrue(restaurantService.getRestaurantById(999).isEmpty());
    }
}
```

> **Important:** These tests will not compile yet, because the DTO fields and service methods do not exist. This is expected: it is your first **red**. Complete **all** the DTOs (Step 3), because the provided services already use their fields and the project does not compile without them. Then add each service method with a temporary body such as `throw new UnsupportedOperationException();`. The tests will then compile and fail, and you can make them pass in Step 4.

> **Note:** Mocked repositories never run your SQL. The queries from Step 1 are tested against the real database by the controller tests (Steps 5–6).

---

### Step 3: Complete DTOs

Define the shape of your API request/response data, with the fields your service tests expect.

**Location:** `src/main/java/com/rocketFoodDelivery/rocketFood/dtos/`

**Tasks:**
- Add Lombok annotations (`@Getter`, `@Setter`, `@AllArgsConstructor`, `@NoArgsConstructor`)
- Add fields matching the expected API response
- Use `@JsonProperty("snake_case")` for JSON field name mapping
- Use validation annotations (`@NotNull`, `@NotBlank`, `@Min`, `@Max`) on request DTOs

---

### Step 4: Complete Service Methods

Add service methods that convert between entities and DTOs, until the service tests from Step 2 pass.

**Location:** `src/main/java/com/rocketFoodDelivery/rocketFood/service/`

**Tasks:**
- Implement DTO-based CRUD methods (the `// todo:` sections)
- Use existing JPA methods or the new native SQL repository methods
- Map entities to DTOs using helper methods
- Return `Optional<DTO>` for single-item lookups
- Run the service tests again: they should now pass (**green**)

> **Tip:** The `mapRowToRestaurantDTO(Object[] row)` helper is already provided in `RestaurantService`. Study it to understand how `Object[]` results from native SQL are mapped to DTO fields.

---

### Step 5: Write Controller Tests

Write automated integration tests using MockMvc, **before** writing the controller methods. Each test describes what an endpoint should return.

**Location:** `src/test/java/com/rocketFoodDelivery/rocketFood/api/`

**Tasks:**
- Complete the `// todo:` test methods in each test class
- Test both success and failure scenarios
- Verify HTTP status codes, response structure, and data values
- Run the tests: those for endpoints you have not written yet should fail (**red**)

**How controller testing works in this project:**

```java
@SpringBootTest                              // Loads the full Spring context
@AutoConfigureMockMvc(addFilters = false)    // Disables JWT security for tests
public class RestaurantApiControllerTest {

    @Autowired
    private MockMvc mockMvc;        // Simulates HTTP requests without starting a real server

    @Autowired
    private ObjectMapper objectMapper;  // Converts Java objects ↔ JSON
}
```

**Key MockMvc methods:**

| Method | Purpose |
|--------|---------|
| `mockMvc.perform(get("/path"))` | Simulate a GET request |
| `mockMvc.perform(post("/path"))` | Simulate a POST request |
| `mockMvc.perform(put("/path"))` | Simulate a PUT request |
| `mockMvc.perform(delete("/path"))` | Simulate a DELETE request |
| `.contentType(MediaType.APPLICATION_JSON)` | Set request Content-Type |
| `.content(jsonString)` | Set request body |
| `.param("key", "value")` | Add query parameter |
| `.andExpect(status().isOk())` | Assert HTTP 200 |
| `.andExpect(status().isCreated())` | Assert HTTP 201 |
| `.andExpect(status().isBadRequest())` | Assert HTTP 400 |
| `.andExpect(status().isNotFound())` | Assert HTTP 404 |
| `.andExpect(jsonPath("$.field").value(x))` | Assert JSON field value |
| `.andExpect(jsonPath("$.data").isArray())` | Assert field is an array |
| `.andExpect(jsonPath("$.data.id").isNumber())` | Assert field is a number |

**JsonPath syntax:**
- `$` → root of the response
- `$.message` → top-level "message" field
- `$.data.id` → "id" inside "data" object
- `$.data[0].name` → "name" of first item in "data" array

---

### Step 6: Complete Controller Methods (@RestController)

Build API endpoints that connect services to JSON responses, until the controller tests from Step 5 pass.

**Location:** `src/main/java/com/rocketFoodDelivery/rocketFood/controller/api/`

**Tasks:**
- Inject the service using constructor injection
- Implement CRUD endpoints following the API spec
- Use `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`
- Use `@RequestBody` for JSON input, `@PathVariable` for URL params, `@RequestParam` for query params
- Use `ResponseBuilder` for success responses
- Throw custom exceptions for error cases
- Run the controller tests again: they should now pass (**green**)

---

## Project Structure

```
src/main/java/com/rocketFoodDelivery/rocketFood/
├── controller/
│   ├── api/                    ← @RestController (JSON APIs) — Module 12
│   │   ├── AuthApiController
│   │   ├── RestaurantApiController
│   │   ├── ProductApiController
│   │   ├── OrderApiController
│   │   ├── OrderStatusApiController
│   │   └── ... (other API controllers)
│   └── backoffice/             ← @Controller (Thymeleaf) — Module 11
│       ├── RestaurantController
│       └── ...
├── dtos/                       ← Data Transfer Objects — NEW in Module 12
│   ├── restaurant/
│   ├── order/
│   ├── product/
│   ├── auth/
│   ├── response/
│   └── ...
├── models/                     ← JPA Entities (same as Module 11)
├── repository/                 ← JPA Repositories + Native SQL — EXTENDED in Module 12
├── service/                    ← Business Logic + DTO mapping — EXTENDED in Module 12
├── exception/                  ← Custom exceptions + global handler — NEW in Module 12
├── security/                   ← JWT + SecurityConfig — NEW in Module 12
└── util/                       ← ResponseBuilder — NEW in Module 12

src/test/java/com/rocketFoodDelivery/rocketFood/
├── service/                    ← Service unit tests (you create this) — NEW in Module 12
└── api/                        ← Controller integration tests — NEW in Module 12
    ├── auth/
    ├── restaurant/
    ├── product/
    ├── order/
    └── ...
```

---

## Tips for Success

- Follow the implementation order: Native SQL Queries → Service Tests → DTOs → Service Methods → Controller Tests → Controller Methods
- Write each test **before** the code it tests, and see it fail first
- Study the **already-implemented examples** (AuthApiController, OrderApiController, OrderStatusApiController) as reference
- Use `ResponseBuilder.buildOkResponse()` and `buildCreatedResponse()` for consistent responses
- Throw `ResourceNotFoundException` / `BadRequestException` — the global handler does the rest
- Use `@JsonProperty("snake_case")` in DTOs to match the expected API response format
- Test both **success** and **failure** scenarios for every service method and endpoint
- Run all tests with `./mvnw test`, or one class with `./mvnw test -Dtest=RestaurantServiceTest`
- The `mapRowToRestaurantDTO(Object[] row)` helper in RestaurantService shows how to convert native SQL results to DTOs

---

## Resources

- [Spring Boot REST API Guide](https://spring.io/guides/tutorials/rest/)
- [Spring Data JPA @Query](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods/at-query.html)
- [Mockito Documentation](https://javadoc.io/doc/org.mockito/mockito-core/5.14.2/org/mockito/Mockito.html)
- [MockMvc Testing](https://docs.spring.io/spring-framework/reference/testing/spring-mvc-test-framework.html)
- [JsonPath Syntax](https://github.com/json-path/JsonPath)
- [JWT Introduction](https://jwt.io/introduction)
- [Jackson @JsonProperty](https://github.com/FasterXML/jackson-annotations/wiki/Jackson-Annotations#property-naming)
- Database Schema: `db_schema_11_v2.txt` (same schema as Module 11)
