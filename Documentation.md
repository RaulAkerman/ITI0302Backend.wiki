# Main:
- _**WebprojectApplication**_: Main runner class for the whole program.  

# Controller:
**LOGIN**  
- _**LoginRequest**_: DTO for login
- _**PublicController**_: Controller function for all public services (Login, CreateUser, Weather)    

**MAIN**
- _**CustomerController**_: Controller function for all customer services (getAll, get, saveNew, delete, update  
- _**EstablishmentController**_: Controller function for all establishment services (add, delete, update, getAll)
- _**ReservationController**_: Controller function for all reservation services (save, update, delete, getAll, getByStatus, getByEstablishment, makeReservation, fulfill, get, getHistory, cancel)

# Dto:
All classes here are only used for data transfer purposes.  

# Exception:
- _**ApplicationException**_: Main exception used for this project.  
- _**ErrorHandler**_: Class used for error handling.
- _**ErrorResponse**_: DTO for error response messages.  

# Filter:
- _**JwtRequestFilter**_: Filter class used by the login system to validate tokens.  

# Mapper:
All classes here are used for mapping data to DTO's  

# Repository:
**Customer**  
- _**Customer**_: Entity class for database customer table entry  representation. 
- _**CustomerCrtieriaRepository**_: Class used for pagination and filtering.
- _**CustomerFilter**_: Filter class used by CustomerCrtieriaRepository (for filtering entries).
- _**CustomerRepository**_: JPA repository.

**Establishment**  
- _**Establishment**_: Entity class for database establishment table entry  representation.
- _**EstablishmentCrtieriaRepository**_: Class used for pagination and filtering.
- _**EstablishmentFilter**_: Filter class used by EstablishmentCrtieriaRepository (for filtering entries).
- _**EstablishmentRepository**_:  JPA repository.

**Rank**  
- _**Rank**_: Entity class for database rank table entry representation. 
- _**RankRepository**_: JPA repository.

**Reservastion**  
- _**Reservastion**_: Entity class for database reservastion table entry representation.  
- _**ReservastionCrtieriaRepository**_: Class used for pagination and filtering. 
- _**ReservastionFilter**_: Filter class used by ReservastionCrtieriaRepository (for filtering entries). 
- _**ReservastionRepository**_: JPA repository.

**User**  
- _**Customer**_: Entity class for database user table entry representation.  
- _**CustomerRepository**_: JPA repository.  

# Security:  
- _**SecurityConfiguration**_: Main class used for login and security operations (has premissions to allow general access to publicController and OpenAPI documentation).  


# Service: 
- _**ApiService**_: Class used for accessing weatherApi ([Weather API](https://open-meteo.com/en/docs#latitude=-33.87&longitude=151.21&daily=temperature_2m_max,temperature_2m_min,sunrise,sunset,precipitation_hours&timezone=Australia%2FSydney))
- _**CustomerService**_: Class that has all service logic implementations for CustomerController
- _**EstablishmentService**_: Class that has all service logic implementations for EstablishmentController
- _**LoginService**_: Class that has all service logic implementations for LoginController
- _**ReservationService**_: Class that has all service logic implementations for ReservationController








