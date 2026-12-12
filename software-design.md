# Software Design and Engineering

## Travlr Getaways

**Course:** CS 465, Full Stack Development I  
**Technology:** MongoDB, Express.js, Angular, Node.js (MEAN Stack)

## Project Overview

Travlr Getaways is a full-stack travel application developed as part of my CS 465 coursework. The application allows customers to view available trips and travel information through a customer-facing website. It also includes an administrative application that allows authorized users to manage trip information.

The application uses Angular for the frontend, Node.js and Express.js for backend operations, and MongoDB to store travel information. The frontend and backend communicate through API endpoints that retrieve and manage information from the database.

## Why I Selected This Artifact

I selected Travlr Getaways because it demonstrates my experience working with multiple parts of a full-stack application. It gave me the opportunity to revisit an earlier project and apply concepts I developed throughout the Computer Science program.

My original code review identified areas where the application could be improved, particularly code organization, input validation, error handling, security, and documentation.

## Enhancements Implemented

I made several improvements to the backend to strengthen the application's organization, reliability, and security.

- **Code organization:** Separated trip request operations into controller functions to make the backend easier to maintain.
- **Input validation:** Created a reusable validation module to check required trip fields, dates, field lengths, and image URL protocols.
- **Data consistency:** Added trip code normalization and improved handling of missing records and duplicate trip codes.
- **Error handling:** Improved responses for validation failures and database errors.
- **Authentication and authorization:** Required a valid, signed, unexpired token and an administrator role before allowing administrative trip changes.
- **API security:** Restricted cross-origin access to the configured administrative application origin and limited the size of incoming JSON requests.

These changes helped improve the application's structure and strengthened the way it handles user input and administrative requests.

## Skills Demonstrated

This enhancement demonstrates my ability to work with a full-stack application, organize backend functionality, create reusable validation, troubleshoot errors, and apply security practices. It also strengthened my understanding of the relationship between authentication and authorization.

## Course Outcome Alignment

- **CS-499-02: Professional Communication:** Improved organization and documentation make the application easier for other developers to understand and maintain.
- **CS-499-04: Computing Practices and Tools:** Used full-stack development tools and software engineering practices to improve an existing application.
- **CS-499-05: Security Mindset:** Strengthened authentication, administrator authorization, input validation, and API access controls.

## Reflection

Working on Travlr Getaways helped me understand the importance of considering how different parts of an application interact. Improving the backend required making changes while preserving the behavior expected by the existing frontend.

One important lesson was understanding the difference between authentication and authorization. A valid login token does not automatically mean a user should have permission to modify application data. Adding an administrator role check helped address that distinction.

The updated JavaScript files passed syntax checks, and focused smoke tests passed for validation, normalization, token verification, administrator authorization, and rejection of modified tokens. Full database-backed and browser testing still needs to be completed with MongoDB and the local environment configured.

Overall, this project helped me develop a stronger understanding of maintainable software, backend development, and application security.

## Project Files

The original and enhanced source code will be provided here for review.

- Original Travlr Getaways project
- Enhanced Travlr Getaways project

## AI Use Acknowledgment

I used ChatGPT to help organize and edit this narrative and to assist with reviewing and documenting the code enhancements. I reviewed the resulting work and am responsible for the submitted artifact and the accuracy of the descriptions.
