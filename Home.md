**Welcome to the MedReserve wiki!**

MedReserve is a specialized Clinic Appointment System built on .NET 8. The project aims to bridge the gap between patients and healthcare providers by offering a streamlined, digital booking experience. 

​By utilizing Clean Architecture and the CQRS pattern, the system ensures that business logic remains decoupled from infrastructure concerns, making it highly maintainable and testable.

**System Architecture**

The solution is organized into four distinct layers, adhering to the principles of Clean Architecture: 

**1. Domain Layer** 

​Contains the core "blueprints" of the system:

​Entities: Doctor, Patient, Appointment, Schedule, and MedicalFile. 

​Common: BaseEntity providing auditing fields like CreatedAt. 

​Enums: Defines system states such as AppointmentStatus (Pending, Confirmed, etc.) and UserRole. 

​**2. Application Layer** 

​This is the "brain" of the application, where business rules are enforced:

​CQRS with MediatR: Every action is either a Command (writes) or a Query (reads). 

​Validation: All incoming requests are validated using FluentValidation before reaching the handlers. 

​Result Pattern: Instead of throwing exceptions for business logic failures, handlers return a Result<T> object to maintain a clean flow. 

​**3. Infrastructure Layer** 

​Handles communication with external resources:

​Persistence: Uses Entity Framework Core with the Unit of Work and Repository patterns to abstract database operations. 

​Identity Service: Manages user registration, login, and JWT generation. 

​**4. WebAPI Layer** 

​The external-facing interface:

​Controllers: Lean controllers that simply delegate work to MediatR handlers. 

​Middleware: Centralized ExceptionMiddleware to catch all errors and return standardized JSON responses. 

