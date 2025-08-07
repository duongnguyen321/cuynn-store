# Task Completion Checklist

## When a Development Task is Completed

### 1. Build Verification
- [ ] Run `mvn clean install` from project root to ensure all modules build successfully
- [ ] Check for any compilation errors or warnings
- [ ] Verify that all dependencies are resolved correctly

### 2. Testing (if tests exist)
- [ ] Run existing tests (check for Maven Surefire plugin usage)
- [ ] Verify no existing functionality is broken
- [ ] Add appropriate tests for new functionality

### 3. Code Quality
- [ ] Follow established coding conventions (see code_style_conventions.md)
- [ ] Ensure proper package organization
- [ ] Use appropriate Broadleaf naming conventions for beans and controllers

### 4. Configuration Review
- [ ] Check that any new properties are added to appropriate `.properties` files
- [ ] Verify cache and security configurations are appropriate
- [ ] Ensure database schema changes are handled properly (hibernate.hbm2ddl.auto)

### 5. Runtime Verification
- [ ] Start the affected module(s) with `mvn spring-boot:run`
- [ ] Test the functionality in the browser
- [ ] Check logs for errors or warnings
- [ ] Verify all ports are accessible (8080/site, 8081/admin, 8082/api)

### 6. Resource Management
- [ ] Ensure static resources (CSS, JS, images) are properly organized
- [ ] Check that Thymeleaf templates render correctly
- [ ] Verify internationalization works if multiple locales are supported

### Notes
- This project uses development-friendly settings (caching disabled, minification off)
- Hot reload is available with JRebel if licensed
- Exploit protection is enabled by default and should remain so
- The application uses Broadleaf Commerce framework - follow their conventions and patterns