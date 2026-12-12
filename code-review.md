
# CS 499 Code Review

## Introduction

This code review presents the three artifacts selected for my Computer Science ePortfolio. Each artifact represents a different area of computer science: software engineering and design, algorithms and data structures, and databases.

For each category, I describe the original functionality, analyze the strengths and areas for improvement, and identify the enhancements intended to demonstrate my growth throughout the Computer Science program.

## Category One: Software Engineering and Design

**Artifact: Travlr Getaways Application (CS 465)**

### Existing Functionality

I selected the Travlr Getaways application, which I developed in CS 465: Full Stack Development I. The project involved developing a full-stack web application using the MEAN stack, consisting of MongoDB, Express.js, Angular, and Node.js.

The application provides a platform for displaying and managing travel destinations and trip information. Customers can view available trips and related information through the public website. An administrative website, developed using Angular, allows authorized users to manage travel information.

Node.js and Express.js support backend operations, handle application requests, and connect the application to the MongoDB database. The frontend and backend communicate through API endpoints that retrieve, update, and display information.

### Code Analysis

One of the main strengths of this application is its full-stack architecture, which separates the frontend and backend. Angular manages the frontend, while Express and Node.js handle backend operations. This structure supports future maintenance and makes it easier to add functionality without changing the entire application.

However, the organization and maintainability of the code could be improved. As functionality increases, consistent naming, code reuse, and separation of responsibilities become more important.

Input validation and error handling also require attention. Administrators enter information through forms when managing trips. Without appropriate validation, incomplete or incorrect information could be stored in the system. Improved error handling would also provide more useful feedback when API requests fail or information cannot be retrieved.

Security is another important area. Administrative functionality should be protected from unauthorized users through consistent authentication and authorization practices. Sensitive information should not be exposed through application responses or client-side code.

Additional testing, comments, and documentation would also improve the application. Testing individual modules and their interactions would help identify problems, while documentation would make the code easier for other developers to understand.

### Proposed Enhancements

The planned enhancements focus on improving the application's organization, reliability, and security. These improvements include strengthening input validation, improving error handling for API requests, and reviewing the organization of Angular components and Express routes.

Authentication and authorization will also be reviewed to ensure that administrative functionality is properly protected. Consistent code structure, readability, documentation, and testing will remain important considerations.

These enhancements demonstrate my ability to work with a full-stack application, understand the relationship between its components, and improve an existing software solution.

This category supports the following course outcomes:

- **CS-499-02:** Professional communication through technical documentation and clear explanations.
- **CS-499-04:** Applying software development practices and tools to improve an existing application.
- **CS-499-05:** Identifying security concerns and improving application access control.

## Category Two: Algorithms and Data Structures

**Artifact: Course Data Management System (CS 300)**

### Existing Functionality

For the algorithms and data structures category, I selected the Course Data Management System from CS 300: Data Structures and Algorithms.

This C++ application manages course information by organizing, storing, retrieving, and displaying records. The project involved evaluating different data structures and determining which options would be appropriate for managing course information.

In Project One, I worked with vectors, hash tables, and binary search trees. I compared these structures based on their runtime and memory requirements to better understand their strengths and weaknesses.

In Project Two, I developed a functioning C++ program that reads course information, manages the records using a selected data structure, and allows users to retrieve course information. The application also displays course records in alphanumeric order.

### Code Analysis

One of the main strengths of this project is its demonstration of how data structures can be applied to a practical problem. Evaluating different solutions helped me understand how selecting a particular data structure can affect program performance.

There are several areas that could be improved. The first is error handling. Since the program reads information from an external file, it should account for situations in which the file is missing, cannot be opened, or contains improperly formatted information.

Search and retrieval functionality could also be expanded. In addition to displaying course information, users could benefit from searching for a specific course using its course number.

Efficiency is another consideration. The differences between vectors, hash tables, and binary search trees become increasingly important as the amount of stored information grows. Evaluating search, insertion, and traversal operations would help determine whether the selected data structure remains appropriate for larger datasets.

Finally, the code could benefit from improved organization, reusable functions, comments, and additional testing. Testing with different datasets, including missing files and invalid records, would help identify potential problems.

### Proposed Enhancements

The planned enhancements focus on improving search functionality, evaluating efficiency, and strengthening error handling.

One improvement is the ability to search for individual courses using their course IDs. This would make the application more practical by allowing users to locate information without reviewing the entire list.

I also intend to review the sorting and traversal methods to determine whether they are efficient for the application's needs. File handling and data processing will be improved to identify missing files and invalid records before they cause problems.

Additional improvements will focus on organizing the C++ code into reusable functions, adding comments, and testing the program with larger datasets. This will provide an opportunity to evaluate the performance of different data structures and determine how well they support the completed application.

This category supports the following course outcomes:

- **CS-499-02:** Communicating technical information through documentation and explanations.
- **CS-499-03:** Evaluating algorithms and data structures and improving the efficiency of a computing solution.

## Category Three: Databases

**Artifact: MongoDB Implementation in Travlr Getaways (CS 465)**

### Existing Functionality

For the database category, I selected the MongoDB implementation used in my CS 465 Travlr Getaways project.

MongoDB is a document-oriented database that stores information in collections of documents. In Travlr Getaways, MongoDB stores travel-related information, including trip records that can be accessed through the backend.

The backend uses database queries to retrieve and manage information that is displayed through the customer website and administrative interface. This approach allows the application to use stored information without requiring users to interact directly with the database.

Working with MongoDB in this project helped me understand how databases are incorporated into full-stack applications and why an appropriate database structure is important.

### Code Analysis

One strength of the current implementation is MongoDB's flexible document-oriented structure. This flexibility is useful for an application such as Travlr Getaways because travel information includes multiple fields and may change as the application evolves.

MongoDB also integrates with the Node.js backend, allowing the application to retrieve information through its API.

There are several areas that could be improved. Data validation and consistency are important because a flexible document structure can result in records with missing fields, incorrect data types, or incomplete information if validation is not applied consistently.

Database error handling is another area for improvement. The application should account for connection failures, queries that return no results, and problems when updating records. Handling these situations appropriately would improve reliability.

Query efficiency should also be considered as the amount of stored information increases. Reviewing existing queries and identifying opportunities to use indexes could improve retrieval performance.

Security is equally important. Database credentials and connection information should remain secure and should not be exposed through frontend code. Database operations should be handled through the backend, with appropriate access controls to prevent unauthorized users from accessing or modifying information.

Finally, additional testing and documentation would help identify problems with creating, updating, and deleting records.

### Proposed Enhancements

The planned database enhancements focus on improving data organization, validation, reliability, and query efficiency.

Data validation will be strengthened to ensure that required information is present and that stored values use the correct data types. This will help maintain consistency and prevent invalid records from being stored.

Database operations will also be reviewed to improve error handling and ensure that the application responds appropriately when database operations fail.

Existing queries will be evaluated for opportunities to improve performance. Security will also be reviewed, including how database credentials and connection details are maintained and how database operations are handled through the backend.

These enhancements demonstrate my ability to work with a NoSQL database, maintain stored information, improve query performance, and apply security practices to an existing application.

This category supports the following course outcomes:

- **CS-499-02:** Professional communication through technical documentation.
- **CS-499-04:** Using database technologies and development practices to improve an existing computing solution.
- **CS-499-05:** Identifying database security concerns and reducing potential vulnerabilities.

## Overall Course Outcome Alignment

The three selected artifacts represent different areas of computer science while demonstrating how these areas work together in practical applications.

The Travlr Getaways application demonstrates my experience with full-stack software development, including frontend and backend programming, application structure, and security. The Course Data Management System demonstrates my understanding of data structures, algorithms, and the importance of evaluating performance when selecting a solution for managing information. The MongoDB implementation demonstrates my experience working with database technology and managing information within a software application.

Together, these projects support all five CS 499 course outcomes:

1. **CS-499-01: Collaborative Environments.** Improving the structure and documentation of my projects makes them easier for other developers to understand, maintain, and contribute to. Consistent development practices also support collaboration and technical decision-making.

2. **CS-499-02: Professional Communication.** My code reviews, technical documentation, and artifact descriptions demonstrate my ability to communicate technical information clearly and professionally.

3. **CS-499-03: Algorithmic Principles.** The Course Data Management System demonstrates my ability to evaluate data structures, analyze algorithm efficiency, and select appropriate solutions for managing information.

4. **CS-499-04: Computing Practices and Tools.** The Travlr Getaways application and MongoDB implementation demonstrate my ability to use programming languages, frameworks, database technologies, and development tools to improve existing computing solutions.

5. **CS-499-05: Security Mindset.** Reviewing authentication, access control, input validation, database connections, and error handling demonstrates my ability to identify potential vulnerabilities and consider improvements that protect applications and information.

## Conclusion

My goal for the CS 499 capstone course was to revisit projects from earlier courses and demonstrate how my computer science skills have developed. Rather than simply repeating the original assignments, I focused on identifying areas for improvement and applying what I learned throughout the program.

These artifacts demonstrate my growth in software engineering, algorithms and data structures, and database development. The review process also helped me better understand the importance of maintainability, efficiency, security, testing, and documentation when developing computing solutions.
