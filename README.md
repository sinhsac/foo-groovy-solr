# foo-groovy-solr

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Groovy](https://img.shields.io/badge/Groovy-JVM-4298B8.svg)](https://groovy-lang.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.3.0-6DB33F.svg)](https://spring.io/projects/spring-boot)
[![Apache Solr](https://img.shields.io/badge/Apache%20Solr-8.5.2%20Embedded-D9411E.svg)](https://solr.apache.org/)

A lightweight Spring Boot and Groovy example project demonstrating **embedded Apache Solr 8** integration with **Spring Data Solr** repositories and REST API endpoints—requiring no external Solr server installation.

## Key Features

- **Embedded Apache Solr Server**: Configured via `EmbeddedSolrServerFactoryBean` using a local `solr_home/` directory with preconfigured `products`, `users`, and `.system` cores.
- **Spring Data Solr Repositories**: Uses `SolrCrudRepository` (`ProductRepo`, `UserRepo`) and `SolrTemplate` with `@EnableSolrRepositories`.
- **Groovy Domain Models**: Annotated `@SolrDocument` entities (`Product`, `User`) mapped directly to Solr core schemas.
- **REST Endpoints**: Sample Spring MVC controllers (`GetProduct`, `GetUser`) for listing and indexing sample documents out of the box.

## Tech Stack

- **Language**: Groovy (Java 8 / `sourceCompatibility = 1.8`)
- **Framework**: Spring Boot `2.3.0.RELEASE` (`spring-boot-starter-web`, `spring-boot-starter-data-rest`)
- **Search / Data**: Spring Data Solr `4.2.0.RELEASE`, Apache Solr Core `8.5.2` (embedded)
- **Build Tool**: Gradle `6.4.1` (via included Gradle Wrapper)
- **Testing**: JUnit 5 (`spring-boot-starter-test`)

## Project Structure

```text
foo-groovy-solr/
├── build.gradle
├── settings.gradle
├── gradlew / gradlew.bat
├── solr_home/
│   ├── solr.xml
│   └── cores/
│       ├── products/               # core.properties, schema.xml, solrconfig.xml
│       ├── users/                  # core.properties, schema.xml, solrconfig.xml
│       └── system/                 # core.properties (.system)
└── src/
    ├── main/
    │   ├── groovy/vn/foo/foogroovy/
    │   │   ├── Application.groovy          # Spring Boot entry point
    │   │   ├── api/
    │   │   │   ├── GetProduct.groovy       # /solr/products REST controller
    │   │   │   └── GetUser.groovy          # /solr/users REST controller
    │   │   ├── config/
    │   │   │   └── SolrConfig.groovy       # EmbeddedSolrServerFactoryBean & SolrTemplate
    │   │   ├── domain/
    │   │   │   ├── Product.groovy          # @SolrDocument(collection = "products")
    │   │   │   └── User.groovy             # @SolrDocument(collection = "users")
    │   │   └── repo/solr/
    │   │       ├── ProductRepo.groovy      # SolrCrudRepository<Product, String>
    │   │       └── UserRepo.groovy         # SolrCrudRepository<User, String>
    │   └── resources/
    │       └── application.properties
    └── test/groovy/vn/foo/foogroovy/
        └── FooApplicationTests.groovy
```

## Prerequisites

- **JDK 8** (matching `sourceCompatibility = '1.8'` and Gradle `6.4.1`)

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/sinhsac/foo-groovy-solr.git
   cd foo-groovy-solr
   ```

2. Run the Spring Boot application with the embedded Solr server:

   ```bash
   # Linux / macOS
   ./gradlew bootRun

   # Windows
   gradlew.bat bootRun
   ```

3. Run tests:

   ```bash
   ./gradlew test
   ```

## API Endpoints

Once started (default port `8080`), you can index and query documents using the sample endpoints:

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/solr/products` | List all documents in the `products` core |
| `GET` | `/solr/products/_add` | Create and index a sample `Product` with random UUIDs |
| `GET` | `/solr/users` | List all documents in the `users` core |
| `GET` | `/solr/users/_add` | Create and index a sample `User` with random UUIDs |

Example requests:

```bash
curl http://localhost:8080/solr/products/_add
curl http://localhost:8080/solr/products

curl http://localhost:8080/solr/users/_add
curl http://localhost:8080/solr/users
```

## Adding a New Solr Core & Domain

1. Create a Groovy domain class under `src/main/groovy/vn/foo/foogroovy/domain/` annotated with `@SolrDocument(collection = "<your_collection>")` and `@Indexed` fields.
2. Create a matching core directory under `solr_home/cores/<your_collection>/` containing:
   - `core.properties` with `name=<your_collection>`
   - `schema.xml` defining the indexed/stored fields
   - `solrconfig.xml` for the core configuration
3. Add a repository interface extending `SolrCrudRepository<YourDomain, String>` under `src/main/groovy/vn/foo/foogroovy/repo/solr/` and inject it into your Spring components.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
