# Code Style and Conventions

## Java Conventions
Based on analysis of existing controller and configuration files:

### Package Structure
- Base package: `com.community`
- Subpackages follow domain organization:
  - `com.community.core.*` - Core functionality and configuration
  - `com.community.controller.*` - Web controllers organized by feature
  - `com.community.configuration.*` - Spring configuration classes
  - `com.community.service.*` - Business service implementations

### Class Naming and Organization
- Controllers extend Broadleaf base controllers (e.g., `BroadleafProductController`)
- Configuration classes use `Config` suffix (e.g., `SiteConfig`, `CoreConfig`)
- Service implementations use `Impl` suffix
- Constants are `protected static final` with descriptive names

### Annotations Style
- Controllers use `@Controller("blControllerName")` with Broadleaf naming convention
- Resource injection uses `@Resource(name = "blServiceName")`
- Spring Boot main classes use standard `@SpringBootApplication` and `@EnableAutoConfiguration`
- Custom configuration classes use `@Configuration` with Broadleaf-specific enables

### Method Patterns
- Override methods from Broadleaf base classes when customizing behavior
- Use descriptive parameter names (e.g., `productId`, `request`, `response`)
- Protected methods for internal template path resolution
- RequestMapping with clear value patterns

### Comments and Documentation
- Javadoc for class-level documentation explaining purpose and relationships
- Minimal inline comments, code should be self-documenting
- Configuration files have explanatory comments for properties

## File Organization
- Resources organized by feature (catalog, checkout, cart, account, etc.)
- Templates use Thymeleaf with `.html` extension
- Properties files follow `messages_[locale].properties` pattern
- CSS and JS organized by functional area