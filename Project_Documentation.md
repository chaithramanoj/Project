# Patient Management System - Project Documentation

## Folder structure

- backend/
  - pom.xml
  - src/main/java/com/example/... (Java sources)
  - src/main/resources/application.properties
- frontend/
  - package.json
  - public/index.html
  - src/ (React sources and styles)

## Backend

The backend is a Spring Boot application (Maven). Main packages:

- `com.example.model` - entities (Patient, Doctor, Appointment, AvailableSlot, Role, Status)
- `com.example.repository` - JPA repositories
- `com.example.service` - service layer
- `com.example.controller` - REST controllers
- `com.example.config` - security and JWT utilities

See `backend/src/main/java` for full code listing.

## Frontend

React application created under `frontend/`.
Key components are under `src/components` (auth, appointments, common, dashboard).

## Notes

- Package `com.ey` was renamed to `com.example`.
- A minimal `pom.xml` and `package.json` were added.
- Default JWT secret is stored in `application.properties` for development only.
