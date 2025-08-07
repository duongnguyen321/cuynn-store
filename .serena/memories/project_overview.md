# CommunityStarter - Broadleaf Commerce Demo Project

## Project Purpose
This is a Spring Boot implementation of a community Broadleaf Commerce application. It serves as a fully functioning eCommerce demo site with examples of catalog management, ordering, payments, and administrative interfaces.

## Tech Stack
- **Framework**: Spring Boot (v1.5.4.RELEASE based on boot parent)
- **Commerce Platform**: Broadleaf Commerce 6.2.13-GA
- **Build Tool**: Maven
- **View Technology**: Thymeleaf (traditional MVC)
- **Database**: Configurable via JPA/Hibernate
- **Search**: Apache Solr
- **Security**: Spring Security with exploit protection enabled
- **Cache**: EhCache, JCache disabled in dev
- **Payment**: Demo payment implementations (PayPal, Credit Card, COD)

## Project Structure
The project is a multi-module Maven project with 4 main modules:

1. **core** - Common jar with shared functionality, domain objects, and configuration
2. **site** - Customer-facing eCommerce website (Thymeleaf MVC)
3. **admin** - Administrative interface for catalog management, order viewing, etc.
4. **api** - REST API endpoints for headless commerce

## Key Features
- Complete eCommerce functionality (catalog, cart, checkout, orders)
- Administrative interface for content and catalog management
- Multi-ship and single-ship checkout flows
- Payment processing with multiple methods
- Product reviews and ratings
- Wishlist functionality
- Customer account management
- SEO-friendly URLs and sitemap generation
- Internationalization support (English, Spanish, French)
- Security features (XSS/XSRF protection)