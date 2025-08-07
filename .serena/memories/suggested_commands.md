# Suggested Commands for Development

## Build Commands
```bash
# Clean and install all modules (REQUIRED before first run)
mvn clean install

# Package all modules
mvn package
```

## Running Applications
```bash
# Run the customer-facing site (port 8080)
cd site && mvn spring-boot:run

# Run the admin interface (port 8081)
cd admin && mvn spring-boot:run

# Run the API service (port 8082)
cd api && mvn spring-boot:run
```

## Development with JRebel (if licensed)
```bash
# With JRebel profile
mvn spring-boot:run -Pjrebel

# With custom JRebel agent path (macOS example)
mvn spring-boot:run -Pjrebel -Djrebel.agent.args='-agentpath:/full/path/to/jrebel/lib/libjrebel64.dylib'
```

## Default Ports and URLs
- **Site**: http://localhost:8080 (customer-facing store)
- **Admin**: http://localhost:8081/admin (administrative interface)
- **API**: http://localhost:8082/api/v1/swagger-ui.html (REST API with Swagger UI)

## Remote Debug Ports
- Site: 8000
- Admin: 8001
- API: 8002

## Important Notes
1. Must run `mvn clean install` from root before running any individual module
2. Each module runs on different ports to avoid conflicts
3. Development environment disables caching and minification for easier debugging
4. HTTPS ports are also available (8443, 8444, 8445) but HTTP is default