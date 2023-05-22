# Job Board Platform API Documentation

## Overview
Job Board Platform API is a RESTful web service that provides functionality for managing job listings and job applications. It allows users to perform operations such as creating, updating, retrieving, and deleting job listings and job applications. The API is built using the Spring Boot framework, which provides a convenient way to develop production-ready Spring applications. It utilizes the Java Persistence API (JPA) for database persistence and follows the MVC (Model-View-Controller) architectural pattern.

## Technologies Used

- Spring Boot: A Java framework that simplifies the development of stand-alone, production-grade Spring applications.
- Java Persistence API (JPA): A Java specification for accessing, managing, and persisting data between Java objects and a relational database.
- MySQL Database: The most popular Open Source SQL database management system.
- Spring Data JPA: A part of the Spring Data project that provides support for JPA-based repositories.
- Java Persistence API Java Persistence API: A Java specification that provides an object-relational mapping (ORM) standard for accessing databases.
- RESTful API: The API follows the principles of Representational State Transfer (REST) architecture, allowing clients to interact with server resources using standard HTTP methods.
- Maven: A build automation tool used for managing dependencies and building the project.
- JUnit: A unit testing framework for Java that provides annotations and assertions for writing and running tests.
- Mockito: A mocking framework for Java that allows the creation of mock objects for unit testing.

## Architecture
The API follows a layered architecture, separating concerns into different modules:

### Model Layer

- JobListing: The model class representing a job listing. It contains attributes such as jobTitle, description, requirements, location, and salaryRange. It is annotated with JPA annotations to enable object-relational mapping.
- JobApplication: The model class representing a job application. It contains attributes such as jobID, applicantName, applicantEmail, resume, and coverLetter. It is also annotated with JPA annotations.

### Repository Layer

- JobListingRepository: The repository interface that extends the JpaRepository interface provided by Spring Data JPA. It defines methods for performing CRUD operations on job listings, such as finding job listings by job title, location, or salary range.
- JobApplicationRepository: The repository interface that extends the JpaRepository interface provided by Spring Data JPA. It defines methods for performing CRUD operations on job applications.

### Service Layer

- JobListingService: The service class that provides business logic for job listing operations. It interacts with the repository layer to perform database operations and returns the results to the controller layer.
- JobApplicationService: The service class that provides business logic for job application operations. It interacts with the repository layer to perform database operations and returns the results to the controller layer.

### Controller Layer

- JobListingController: The controller class that handles HTTP requests and maps them to the appropriate service methods. It exposes RESTful endpoints for managing job listings, such as retrieving all job listings, creating a new job listing, updating an existing job listing, and deleting a job listing. It also provides a search endpoint for querying job listings based on various criteria.
- JobApplicationController: The controller class that handles HTTP requests and maps them to the appropriate service methods. It exposes RESTful endpoints for managing job applications, such as submitting a job application, retrieving all job applications for a job listing, and updating the status of a job application.

## Usage
The API will be accessible at `http://localhost:8080`. You can send HTTP requests to the specified endpoints using an API client like Postman.

The API provides the following endpoints:

- Job Listing Endpoints:
  - `GET /api/job-listings`: Retrieves all job listings.
  - `GET /api/job-listings/{id}`: Retrieves a specific job listing by its ID.
  - `POST /api/job-listings`: Creates a new job listing.
  - `PUT /api/job-listings/{id}`: Updates an existing job listing.
  - `DELETE /api/job-listings/{id}`: Deletes a job listing.
  - `GET /api/job-listings/search`: Search job listings.
  - `GET /api/job-listings/EUR`: Retrieves all job listings with salary range in EUR (through the integrated external API).

- Job Application Endpoints:
  - `GET /api/job-applications`: Retrieves all job applications.
  - `GET /api/job-applications/{id}`: Retrieves a specific application by its ID.
  - `POST /api/job-applications`: Creates a new job application.
  - `PUT /api/job-applications/{id}`: Updates an existing job application.
  - `DELETE /api/job-applications/{id}`: Deletes a job application.

Ensure that you provide the necessary request payloads and follow the [API Documentation](http://localhost:8080/swagger-ui/index.html) for the expected request and response formats.

## Testing

Unit testing is an important aspect of software development to ensure the correctness and robustness of the codebase. The Job Board Platform API includes testing using JUnit framework along with Mockito for mocking dependencies. The following testing components are used:

- **JUnit**: A unit testing framework for Java that provides annotations and assertions for writing and running tests. JUnit is used to write test cases to validate the functionality of the API components, such as controllers, services and repositories. Test cases can be written to cover scenarios like creating a job listing, submitting a job application, retrieving job listings, updating job applications, and more.

- **Mockito**: A mocking framework for Java that allows the creation of mock objects for unit testing. Mockito is used to mock dependencies and simulate the behavior of collaborating components during testing. It helps in isolating the unit under test and focusing on the specific behavior being tested.

### Test Strategy
The testing strategy for the API involves unit tests to ensure the functionality of individual components, such as controllers and services. The tests aim to cover various scenarios and validate the expected behavior of the application. The key areas of testing include finding job listings, creating and updating job listings, deleting job listings, searching job listings, finding job applications, and creating and updating job applications.

### Test Coverage
The test coverage focuses on achieving high coverage of the core functionalities of the API. Each test case is designed to cover different methods and scenarios, ensuring that critical operations are thoroughly tested. The test cases cover positive scenarios as well as error handling and exception cases.

### Test Cases
1. `testFindAllJobListings()`:
   - Objective: Verify that the `findAll()` method of the `JobListingController` returns all job listings.
   - Steps:
     - Prepare mock data of job listings.
     - Mock the service method to return the mock data.
     - Call the controller method.
     - Verify that the result matches the expected number of job listings.
     - Verify that the service method was called.

2. `testFindJobListingById()`:
   - Objective: Verify that the `findById()` method of the `JobListingController` returns the correct job listing based on the provided ID.
   - Steps:
     - Prepare mock data of a job listing.
     - Mock the service method to return the mock data.
     - Call the controller method with a valid ID.
     - Verify that the result matches the expected job listing.
     - Verify that the service method was called.
     - Test the exception case for a non-existent job listing.

3. `testCreateJobListing()`:
   - Objective: Verify that the `save()` method of the `JobListingController` creates a new job listing and returns the saved job listing.
   - Steps:
     - Prepare mock data of a job listing.
     - Mock the service method to return the saved job listing.
     - Call the controller method with the job listing data.
     - Verify that the result matches the expected saved job listing.
     - Test the exception case for missing job listing details.

4. `testUpdateJobListing()`:
   - Objective: Verify that the `update()` method of the `JobListingController` updates an existing job listing and returns the updated job listing.
   - Steps:
     - Prepare mock data of a job listing and updated job listing data.
     - Mock the service method to return the existing job listing and the updated job listing.
     - Call the controller method with the ID and updated job listing data.
     - Verify that the result matches the expected updated job listing.
     - Verify that the service methods were called.
     - Test the exception cases for a non-existent job listing and missing job listing details.

5. `testDeleteJobListing()`:
   - Objective: Verify that the `deleteById()` method of the `JobListingController` deletes an existing job listing.
   - Steps:
     - Call the controller method with the ID of an existing job listing.
     - Verify that the service method was called.
     - Test the exception case for a non-existent job listing.

6. `testSearchJobListing()`:
   - Objective: Verify that the `search()` method of the `JobListingController` returns the filtered job listings based on the provided search criteria.
   - Steps:
     - Prepare mock data of job listings and search criteria.
     - Mock the service method to return the filtered job listings.
     - Call the controller method with the search criteria.
     - Verify that the result matches the expected filtered job listings.
     - Verify that the service method was called.

7. `testExternalAPI()`:
   - Objective: Verify that the `findAllUSD()` method of the `JobListingController` returns all job listings.
   - Steps:
     - Prepare mock data of job listings.
     - Mock the service method to return the mock data.
     - Call the controller method.
     - Verify that the actual result matches the expected result.
     - Verify that the service method was called.

8. `testFindAllJobApplications()`:
   - Objective: Verify that the `findAll()` method of the `JobApplicationController` returns all job applications.
   - Steps:
     - Prepare mock data of job applications.
     - Mock the service method to return the mock data.
     - Call the controller method.
     - Verify that the result matches the expected number of job applications.
     - Verify that the service method was called.

9. `testFindJobApplicationById()`:
   - Objective: Verify that the `findById()` method of the `JobApplicationController` returns the correct job application based on the provided ID.
   - Steps:
     - Prepare mock data of a job application.
     - Mock the service method to return the mock data.
     - Call the controller method with a valid ID.
     - Verify that the result matches the expected job application.
     - Verify that the service method was called.
     - Test the exception case for a non-existent job application.

10. `testCreateJobApplication()`:
   - Objective: Verify that the `save()` method of the `JobApplicationController` creates a new job application and returns the saved job application.
   - Steps:
     - Prepare mock data of a job application.
     - Mock the service method to return the saved job application.
     - Call the controller method with the job application data.
     - Verify that the result matches the expected saved job application.
     - Test the exception case for missing job application details.

11. `testUpdateJobApplication()`:
    - Objective: Verify that the `update()` method of the `JobApplicationController` updates an existing job application and returns the updated job application.
    - Steps:
      - Prepare mock data of a job application and updated job application data.
      - Mock the service method to return the existing job application and the updated job application.
      - Call the controller method with the ID and updated job application data.
      - Verify that the result matches the expected updated job application.
      - Verify that the service methods were called.
      - Test the exception cases for a non-existent job application and missing job application details.

The testing approach for the API involves comprehensive unit testing to validate the functionality of the controllers and services. The provided test cases cover a wide range of scenarios and aim to achieve high coverage of the core operations. By executing these tests, It will be possible to verify that the API functions as expected, ensuring that changes and updates to the codebase do not introduce unintended bugs or regressions, providing a feedback on code quality and helping to maintain a reliable and stable API.