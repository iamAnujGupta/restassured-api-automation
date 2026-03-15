# RestAssured API Automation Framework

![Java](https://img.shields.io/badge/Java-11+-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![RestAssured](https://img.shields.io/badge/RestAssured-5.x-4CAF50?style=flat-square)
![Cucumber](https://img.shields.io/badge/Cucumber-BDD-23D96C?style=flat-square&logo=cucumber&logoColor=white)
![TestNG](https://img.shields.io/badge/TestNG-7.x-FF6C37?style=flat-square)
![Maven](https://img.shields.io/badge/Maven-3.x-C71A36?style=flat-square&logo=apachemaven&logoColor=white)

Enterprise REST API automation framework using **RestAssured + TestNG + BDD Cucumber**. Covers full CRUD operations, auth flows (OAuth2, API Key, JWT Bearer), JSON schema validation, and contract testing. Built for Hybris-backed e-commerce APIs.

---

## Features

- **Full CRUD Coverage**: GET, POST, PUT, PATCH, DELETE with assertions on status, body, headers
- - **Auth Support**: OAuth2, API Key, JWT Bearer, Basic Auth
  - - **Schema Validation**: JSON Schema validation using json-schema-validator
    - - **BDD Layer**: Cucumber feature files for business-readable scenarios
      - - **Data-Driven**: JSON/CSV/Excel test data parameterisation
        - - **Request/Response Logging**: Filtered logging with request/response specs
          - - **Environment Config**: Dev, staging, prod endpoint management
            - - **Reporting**: Extent Reports + Cucumber HTML reports
             
              - ---

              ## Architecture

              ```
              restassured-api-automation/
              ├── src/
              │   ├── main/java/
              │   │   ├── api/
              │   │   │   ├── BaseAPI.java              # RequestSpecification builder
              │   │   │   ├── ProductAPI.java           # Product endpoints
              │   │   │   ├── CartAPI.java              # Cart/order endpoints
              │   │   │   └── UserAPI.java              # User/auth endpoints
              │   │   ├── models/
              │   │   │   ├── Product.java              # POJO for product response
              │   │   │   ├── CartItem.java
              │   │   │   └── User.java
              │   │   └── utils/
              │   │       ├── ConfigManager.java        # Environment config
              │   │       ├── AuthTokenManager.java     # OAuth2/JWT token caching
              │   │       └── SchemaValidator.java      # JSON schema validator
              │   └── test/
              │       ├── java/
              │       │   ├── tests/
              │       │   │   ├── ProductAPITest.java
              │       │   │   ├── CartAPITest.java
              │       │   │   └── AuthAPITest.java
              │       │   └── stepdefs/
              │       │       ├── ProductStepDefs.java
              │       │       └── AuthStepDefs.java
              │       └── resources/
              │           ├── features/
              │           │   ├── product_api.feature
              │           │   └── checkout_api.feature
              │           └── schemas/
              │               ├── product_schema.json
              │               └── cart_schema.json
              ├── testdata/
              │   └── api_test_data.json
              ├── config/
              │   ├── dev.properties
              │   ├── staging.properties
              │   └── prod.properties
              └── pom.xml
              ```

              ---

              ## Quick Start

              ```bash
              # Run all API tests
              mvn test -Denv=staging

              # Run BDD scenarios only
              mvn test -Dcucumber.filter.tags="@regression"

              # Run smoke tests
              mvn test -Dcucumber.filter.tags="@smoke"
              ```

              ---

              ## Core Components

              ### BaseAPI.java

              ```java
              package api;

              import io.restassured.builder.RequestSpecBuilder;
              import io.restassured.filter.log.RequestLoggingFilter;
              import io.restassured.filter.log.ResponseLoggingFilter;
              import io.restassured.http.ContentType;
              import io.restassured.specification.RequestSpecification;
              import utils.AuthTokenManager;
              import utils.ConfigManager;

              public class BaseAPI {

                  protected static RequestSpecification buildSpec() {
                      return new RequestSpecBuilder()
                          .setBaseUri(ConfigManager.getBaseUrl())
                          .setContentType(ContentType.JSON)
                          .addHeader("Authorization", "Bearer " + AuthTokenManager.getToken())
                          .addFilter(new RequestLoggingFilter())
                          .addFilter(new ResponseLoggingFilter())
                          .build();
                  }

                  protected static RequestSpecification buildSpecWithApiKey() {
                      return new RequestSpecBuilder()
                          .setBaseUri(ConfigManager.getBaseUrl())
                          .setContentType(ContentType.JSON)
                          .addHeader("x-api-key", ConfigManager.getApiKey())
                          .build();
                  }
              }
              ```

              ### ProductAPI.java

              ```java
              package api;

              import io.restassured.response.Response;
              import models.Product;
              import static io.restassured.RestAssured.given;

              public class ProductAPI extends BaseAPI {

                  private static final String PRODUCTS_PATH = "/api/v1/products";

                  public static Response getAllProducts() {
                      return given(buildSpec())
                          .when()
                          .get(PRODUCTS_PATH)
                          .then()
                          .extract().response();
                  }

                  public static Response getProductById(String productId) {
                      return given(buildSpec())
                          .pathParam("id", productId)
                          .when()
                          .get(PRODUCTS_PATH + "/{id}")
                          .then()
                          .extract().response();
                  }

                  public static Response createProduct(Product product) {
                      return given(buildSpec())
                          .body(product)
                          .when()
                          .post(PRODUCTS_PATH)
                          .then()
                          .extract().response();
                  }

                  public static Response updateProduct(String productId, Product product) {
                      return given(buildSpec())
                          .pathParam("id", productId)
                          .body(product)
                          .when()
                          .put(PRODUCTS_PATH + "/{id}")
                          .then()
                          .extract().response();
                  }

                  public static Response deleteProduct(String productId) {
                      return given(buildSpec())
                          .pathParam("id", productId)
                          .when()
                          .delete(PRODUCTS_PATH + "/{id}")
                          .then()
                          .extract().response();
                  }
              }
              ```

              ### ProductAPITest.java

              ```java
              package tests;

              import api.ProductAPI;
              import io.restassured.module.jsv.JsonSchemaValidator;
              import io.restassured.response.Response;
              import models.Product;
              import org.testng.Assert;
              import org.testng.annotations.Test;

              public class ProductAPITest {

                  @Test(description = "Verify GET /products returns 200 with valid schema")
                  public void testGetAllProducts() {
                      Response response = ProductAPI.getAllProducts();

                      Assert.assertEquals(response.getStatusCode(), 200, "Expected HTTP 200");
                      Assert.assertFalse(response.jsonPath().getList("$").isEmpty(), "Products list should not be empty");
                      response.then().assertThat()
                          .body(JsonSchemaValidator.matchesJsonSchemaInClasspath("schemas/product_list_schema.json"));
                  }

                  @Test(description = "Verify POST /products creates product and returns 201")
                  public void testCreateProduct() {
                      Product newProduct = new Product("Trail Running Shoes", "Footwear", 89.99, 50);
                      Response response = ProductAPI.createProduct(newProduct);

                      Assert.assertEquals(response.getStatusCode(), 201, "Expected HTTP 201 Created");
                      String productId = response.jsonPath().getString("id");
                      Assert.assertNotNull(productId, "Created product should have an ID");

                      // Verify the created product can be retrieved
                      Response getResponse = ProductAPI.getProductById(productId);
                      Assert.assertEquals(getResponse.getStatusCode(), 200);
                      Assert.assertEquals(getResponse.jsonPath().getString("name"), "Trail Running Shoes");
                  }

                  @Test(description = "Verify DELETE /products/{id} removes product")
                  public void testDeleteProduct() {
                      // Create a product first
                      Product product = new Product("Temp Product", "Test", 1.00, 1);
                      String productId = ProductAPI.createProduct(product).jsonPath().getString("id");

                      // Delete it
                      Response deleteResponse = ProductAPI.deleteProduct(productId);
                      Assert.assertEquals(deleteResponse.getStatusCode(), 204, "Expected HTTP 204 No Content");

                      // Verify 404 on subsequent GET
                      Response getResponse = ProductAPI.getProductById(productId);
                      Assert.assertEquals(getResponse.getStatusCode(), 404, "Deleted product should return 404");
                  }

                  @Test(description = "Verify auth failure returns 401 with invalid token")
                  public void testUnauthorizedAccess() {
                      Response response = given()
                          .header("Authorization", "Bearer invalid_token_xyz")
                          .when()
                          .get(ConfigManager.getBaseUrl() + "/api/v1/products");

                      Assert.assertEquals(response.getStatusCode(), 401, "Expected HTTP 401 Unauthorized");
                  }
              }
              ```

              ### BDD Feature File (`features/product_api.feature`)

              ```gherkin
              Feature: Product API Validation
                As a QA engineer
                I want to validate the product API endpoints
                So that I can ensure the API behaves correctly

                Background:
                  Given I have a valid authentication token

                @smoke @regression
                Scenario: Get all products returns successful response
                  When I send GET request to "/api/v1/products"
                  Then the response status code should be 200
                  And the response should match JSON schema "product_list_schema.json"
                  And the response should contain at least 1 product

                @regression
                Scenario Outline: Create product with valid data
                  When I create a product with name "<name>" price "<price>" and category "<category>"
                  Then the response status code should be 201
                  And the response should contain field "id"
                  And the product name should be "<name>"

                  Examples:
                    | name              | price  | category   |
                    | Hiking Backpack   | 149.99 | Outdoor    |
                    | Yoga Mat          | 39.99  | Fitness    |
                    | Water Bottle      | 24.99  | Accessories|

                @regression
                Scenario: Update product price
                  Given a product exists with name "Running Shoes"
                  When I update the product price to 79.99
                  Then the response status code should be 200
                  And the product price should be 79.99
              ```

              ---

              ## Test Coverage

              | API Endpoint | Tests | Auth Types |
              |-------------|-------|-----------|
              | GET /products | 5 | API Key, JWT |
              | POST /products | 4 | JWT |
              | PUT /products/{id} | 3 | JWT |
              | DELETE /products/{id} | 3 | JWT |
              | POST /auth/login | 4 | Basic Auth |
              | GET /cart | 4 | OAuth2 |
              | POST /cart/checkout | 5 | OAuth2 |
              | **Total** | **28** | |

              ---

              ## Author

              **Anuj Gupta** — Senior QA Automation Engineer / Staff SDET
              [LinkedIn](https://linkedin.com/in/anuj-gupta-sdet) | anuj180993@gmail.com
