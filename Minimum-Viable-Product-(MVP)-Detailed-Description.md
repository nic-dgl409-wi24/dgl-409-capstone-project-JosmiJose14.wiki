# Project Overview

**Purpose:** UnityStock Hub is designed to transform the inventory
management process in healthcare facilities, especially care homes. The
application aims to streamline and optimize inventory management
processes using advanced technology.

**Target Audience:** The primary users of UnityStock Hub are healthcare
administrators, nurses, and IT managers in care homes. These users
require a reliable and easy-to-use tool to manage stock levels
effectively, ensuring the smooth operation of healthcare services.

**Problem/Need Addressed:** Traditional inventory management in care
homes often relies on manual processes or basic spreadsheet systems,
leading to inefficiencies, inaccuracies, and delays. This can lead to
inefficiencies, stock discrepancies, and delays in patient care due to
inventory mismanagement. UnityStock Hub addresses these issues by
providing a real-time, easy-to-use, and integrated solution that
combines the familiarity of spreadsheet interfaces with the efficiency
of modern technology.

## User Stories

At UnityStock Hub, the backbone of any effective inventory management
system lies in its ability to cater to the specific needs of its users.
The application is designed with this principle in mind, ensuring that
every feature adds value and simplifies the day-to-day operations of
healthcare professionals. The following user stories illustrate how
UnityStock Hub addresses the nuanced requirements of various roles
within a healthcare facility, from administrators to nurses, IT
managers, inventory specialists, and department supervisors.

**User Stories and Explanations:**

1.  User Registration

**User Story:** As a potential new user, I want to easily register for
an account, so that I can securely access and manage inventory within my
healthcare facility.

Explanation: This user story addresses the need for a streamlined
registration process that allows new users to create their accounts
without hassle. The process must be secure to protect sensitive
healthcare information.

2.  User Login

**User Story:** As a returning user, I want to log in with my
credentials, so that I can resume managing inventory without having to
re-enter extensive details every time.

Explanation: This user story emphasizes the importance of a simple login
procedure that recognizes returning users, allowing them to access the
system quickly and securely.

3.  Forget Password

**User Story:** As a user who has forgotten my password, I want to
easily reset my password, so that I can regain access to my account
without having to contact customer support.

Explanation: Users inevitably forget their passwords, so the system
needs to have a self-service password reset feature that is
straightforward and secure**.**

4. Healthcare Administrator's Need for Control:

**User Story:** As a healthcare administrator, I want to easily add,
edit, and delete inventory items, so that I can manage our inventory
with accuracy and respond promptly to changes in stock needs.

Explanation: Administrators are granted the autonomy they need to keep
the inventory system precise and responsive to the dynamic needs of the
healthcare environment.

5.  Nurse's Access to Stock Levels:

**User Story:** As a nurse, I need to view current stock levels quickly,
so that I can make informed decisions about patient care without any
unnecessary delays.

Explanation: Nurses receive immediate visibility of stock levels, a
critical factor in providing timely and effective patient care.

6.  IT Manager\'s Data Synchronization:

**User Story:** As an IT manager, I want the inventory data to be
synchronized in real-time between the application and Google Sheets, to
ensure data accuracy and reliability across all our systems.

Explanation: IT managers are assured that data coherence is maintained
across platforms, mitigating the risks associated with data
discrepancies.

7.  Inventory Management Staff's Updating Capability:

**User Story:** As an employee responsible for inventory management, I
need the capability to update stock levels, so that the system
accurately reflects current inventory, enabling efficient and effective
stock management.

Explanation: Staff responsible for inventory have the tools to keep the
system's data aligned with actual stock levels, promoting operational
efficiency.

8.  Department Supervisor's Inventory Search:

**User Story:** As a department supervisor, I want the ability to search
for inventory items within my specific department, so that I can quickly
assess our stock and plan for departmental needs without sorting through
the entire facility's inventory.

Explanation: Supervisors can focus on their department's inventory
without the clutter of irrelevant data, allowing for more precise
resource management and plan

## Features Prioritization

Using the MoSCoW method, the following prioritization plan categorizes
the key features for the Minimum Viable Product (MVP) of UnityStock Hub.
This plan ensures a focused approach towards delivering a functional and
user-centric inventory management system for healthcare facilities.

**Must-Haves**

These features are essential for the MVP and form the backbone of the
UnityStock Hub:

1. User Registration and Login:

Purpose: To establish secure access to the application and maintain
user-specific data.

Impact: Ensures each user has a unique profile, maintaining data
integrity and personalization of the user experience.

2.  Basic Inventory Management for Admins:

Purpose: Enables administrators to add, edit, and delete inventory
items.

Impact: Forms the core functionality for inventory control, ensuring the
inventory is always current and accurate.

3.  Stock Update Capability for Employees:

Purpose: Allows employees to maintain accurate stock levels.

Impact: Ensures that the inventory data in the system is a true
reflection of the actual stock, critical for effective inventory
management.

**Should-Haves**

These features are important but not critical for the initial launch of
the MVP:

1. Email Confirmation for New Accounts:

Purpose: Increases security and verifies the user\'s email address.

Impact: Adds an extra layer of security, ensuring that user accounts are
authentic.

2. Password Reset Functionality:

Purpose: Facilitates users in recovering access to their accounts.

Impact: Improves user experience by providing a means to regain access
without external help, thus reducing support overhead.

3. Departmental Filters for Inventory Search:

Purpose: Enhances the ability of users to manage inventory within their
specific department.

Impact: Streamlines the user experience by allowing users to focus on
relevant inventory items, improving efficiency.

**Could-Haves**

These features could enhance the application but are not essential for
the MVP:

1.  Role-Based Access Controls:

Purpose: Limits employee access to necessary functions within the
application.

Impact: Increases security and data integrity, which can be further
refined post-MVP launch.

2.  Product Suggestions by Employees:

Purpose: Allows staff to contribute to inventory management by
suggesting new products.

Impact: Engages users in the inventory process and may lead to a more
relevant and comprehensive inventory.

3. Real-Time Inventory Dashboard:

Purpose: Allows users to quickly identify and address inventory
shortages.

Impact: Enhances operational efficiency by providing immediate insights
into inventory levels, crucial for healthcare facilities.

**Won't-Haves (for MVP)**

These features are not planned for the MVP but could be considered for
future updates:

1.  Advanced Analytics and Reporting:

Purpose: Offers insights into strategic decision-making.

Impact: Requires a more mature application and significant data
accumulation, thus more suitable for later stages.


**Future Implementation (Beyond MVP)**

Planned for development after the MVP phase:

1.  Minimal Employee Access:

Purpose: To ensure precise access control for employees based on their
roles.

Impact: Enhances security and efficiency by tailoring user access to
specific needs and responsibilities.

2.  Advanced Analytics:

Purpose: To provide deeper insights into stock management trends and
forecasting.

Impact: Aids in strategic planning and resource optimization, essential
for long-term operational success.

2.  Damage and Expiry Management:

Purpose: Manages damaged or expired products.

Impact: Involves additional complexity and can be developed after the
MVP to enhance the application's functionality.
## Tech Stack

The technology stack for UnityStock Hub has been carefully selected to
meet the project's requirements for robustness, scalability,
user-friendliness, and security. Each technology, framework, and tool
are chosen for its specific benefits and alignment with the project's
goals.

**Frontend Development**

React.js

Justification: React.js is renowned for its ability to build dynamic and
interactive user interfaces efficiently. Its component-based
architecture is particularly well-suited for developing complex
applications like UnityStock Hub. It allows for the reusability of
components and effective state management, which are crucial for
creating a seamless user experience in inventory management systems.

**Backend Development**

Node.js with Express.js

Justification: Node.js, in combination with Express.js, provides a
lightweight and efficient solution for server-side operations. This
pairing is particularly adept at handling multiple simultaneous
connections, a common requirement in multi-user systems like UnityStock
Hub. It supports the development of scalable and fast backend services,
which are essential for real-time inventory management.

**Database**

MySQL

Justification: MySQL is a robust and reliable database management
system. It is chosen for UnityStock Hub to manage and store user data
efficiently.

**Integration with Google Sheets**

Google Sheets API

Justification: Integrating with Google Sheets via its API is critical
for UnityStock Hub. It allows real-time data synchronization and
utilizes Google Sheets for backend data storage, offering a familiar and
accessible platform for users to interact with their inventory data.

**Development Tools**

Git and GitHub

Justification: Git, coupled with GitHub, is essential for version
control and collaborative development. This combination facilitates
effective team collaboration through features like branching, merging,
and version tracking, which are indispensable for maintaining code
quality and managing changes in team-based projects.

**Deployment**

AWS

Justification: AWS is selected for its scalability and reliability as a
cloud-based hosting solution. It offers a comprehensive range of
services that support the hosting and scaling of web applications like
UnityStock Hub, ensuring high availability and performance.

**HTTP Client**

Axios

Justification: Axios is a popular HTTP client used for making
asynchronous HTTP requests to REST endpoints and performing CRUD
operations. It is particularly advantageous for UnityStock Hub due to
its ease of use, ability to handle promises, and wide browser
compatibility. Axios will be instrumental in facilitating communication
between the frontend React.js application and the backend services,
ensuring efficient data fetching, posting, and synchronization.

## Wireframes

### Landing page
![Landing Page](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/5909236f-01e7-4c8c-a90f-34414505bad4)

### Login page 
![Login Page](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/5c628b79-f183-47d2-9c4c-cbcc7d4a5791)


### User Registration page 
![Registration Page](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/75255641-4a79-4217-bd68-d8402f888b2f)

### Profile page 
![Profile Page](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/102977a9-cd35-4a71-9ff8-8522827697b6)

### Category page 
![Division Page](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/feec42ee-3c89-4eb2-9ae9-511a6833bc72)

### Sub-Category Page 
![Sub Division Page](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/d397a157-672f-419c-8a31-f431b45a0795)

### Search page.
![Search Page](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/d2c5cbd6-1533-4955-b837-ced19f764c81)

### Add Category page.
![Add Category](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/f3af2173-f317-4065-9189-d2f51b3b4d2d)

### Add sub-category page.
![Add Sub-Category](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/4cbb1647-6aa4-4626-bd3c-0d8134658537)

### Add Inventory Page
![Add New Item Page](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/9e5b2cf8-6f66-4311-bfc2-7d50eb21fd7a)


## Data Model

The data model for UnityStock Hub is designed to manage the complex
relationships between users, divisions, subdivisions, and inventory
items within a healthcare facility. Let\'s delve into the details of
each entity and expand on their attributes and relationships.

1. User

Attributes:

-   UserID (Primary Key): A unique identifier for each user.

-   Name: The full name of the user.

-   Email: The user\'s email address, used for login and communication.

-   Contact Number: Useful for communication or emergency contact.

-   PasswordHash: A hashed version of the user\'s password for security.

-   RoleId: The role of the user (e.g., Administrator, Nurse, Inventory
    Manager), which determines their access and capabilities within the
    system.

-   DivisionID (Foreign Key): Links the user to a specific division.

-   Image: Image of the inventory item.

Relationships:

Each user is assigned to one division, but a user can have different
roles in different divisions.

Users interact with the inventory based on their specific roles and
permissions.

2. Role Table

Attributes:

-   RoleID (Primary Key): A unique identifier for each role.

-   RoleName: The name of the role (e.g., Administrator, Nurse,
    Inventory Manager).

Relationships:

A user is assigned one or more roles. This relationship is many-to-many,
as a single user can have multiple roles, and each role can be assigned
to multiple users.

3. Division

Attributes:

-   DivisionID (Primary Key): Unique identifier for each division.

-   DivisionName: The name of the division.

-   SupervisorID (Foreign Key): The user ID of the division\'s
    supervisor.

-   Image: Image of the inventory item.

Relationships:

A division has one supervisor, who is also a user.

Each division can encompass multiple subdivisions, reflecting the
structure of the healthcare facility.

3. Subdivision

Attributes:

-   SubdivisionID (Primary Key): Unique identifier for each subdivision.

-   SubdivisionName: The name of the subdivision.

-   DivisionID (Foreign Key): Links the subdivision to its parent
    division.

-   Image: Image of the inventory item.

Relationships:

Each subdivision is part of one division.

Subdivisions house multiple inventory items, categorizing them as per
their specific area within the division.

4. Inventory

Attributes:

-   InventoryID (Primary Key): Unique identifier for each inventory
    item.

-   ItemName: Name or description of the inventory item.

-   Quantity: The current quantity of the item in stock.

-   SubdivisionID (Foreign Key): Links the inventory item to its
    specific subdivision.

-   Expiry Date: Date which item expires.

-   Manufacturer: Detail about manufacturer

-   Supplier: Detail about supplier

-   LastUpdatedBy (UserID, Foreign Key): The ID of the user who last
    updated the item.

-   LastUpdateTimestamp: The date and time when the item was last
    updated.

-   Image: Image of the inventory item.

Relationships:

Each inventory item is associated with one subdivision.

Inventory updates (like changes in quantity) are performed by users,
tracked by the LastUpdatedBy attribute.

## Development Timeline:

Outlined below is a structured development timeline for UnityStock Hub,
delineating key milestones and estimated timeframes. This plan is
tailored to deliver a robust and efficient MVP while accommodating
necessary enhancements and feedback integration.

Phase 1: Project Planning and Setup

Duration: Weeks 1-2

Key Activities:
-   Finalization of project requirements and scope.

-   Setup of the development environment and selection of tools
    including React.js, Node.js, Axios, Google sheets and MySQL.

-   Creation of initial project documentation.

-   Establishment of Git repositories and branch strategy planning.

Phase 2: Design and Prototyping

Duration: Weeks 3-4

Key Activities:

-   Development of wireframes and design prototypes for the user
    interface.

-   Creation of the initial database schema design.

-   Commencement of front-end development with React.js, focusing on
    basic layout and navigation.

Phase 3: Backend Development and Database Integration

Duration: Weeks 5-12

Key Activities:

-   Setup and configuration of the Node.js server with Express.js.

-   Integration of the MySQL database and development of necessary
    backend APIs.

-   Implementation of user authentication and registration logic.

-   Initial integration of front-end components with backend services.

Phase 4: Frontend Development and Integration with Google Sheets

Duration: Continuation from Phase 3

Key Activities:

-   Ongoing front-end development, including dashboard and inventory
    management interfaces.

-   Integration of frontend components with backend APIs.

-   Implementation of real-time data synchronization with Google Sheets
    API.

-   Development of user-specific functionalities like low stock alerts
    and departmental filters.

Phase 5: Testing and Iteration

Duration: Weeks 13-14

Key Activities:

-   Comprehensive testing encompasses unit tests, integration tests, and
    user acceptance testing.

-   Collection of feedback and iterative improvement of functionalities.

-   Assurance of responsive design and cross-browser compatibility.

-   Execution of security audits and adherence to data protection
    compliance standards.

Phase 6: Final Preparations and Deployment

Duration: Weeks 15-16

Key Activities:

-   Finalization of all features and conduct of the final round of
    testing.

-   Preparation for deployment on AWS, including setting up CI/CD
    pipelines.

-   Development of initial user manuals and project documentation.

-   Official MVP launch.

Phase 7: Post-Launch Monitoring and Feedback Collection

Duration: Weeks 17-18

Key Activities:

-   Monitoring of application performance and collection of user
    feedback.

-   Planning and strategizing future updates and enhancements based on
    the gathered feedback.

## Challenges and Risks:

Developing the Minimum Viable Product (MVP) for UnityStock Hub involves
navigating through various challenges and risks. Identifying and
strategizing against these is crucial for ensuring the project\'s
successful completion.

1\. Technical Complexity and Integration Challenges

Risk: Integrating diverse technologies like React.js, Node.js, Axios,
MySQL, and Google Sheets API could introduce technical complexities.

Mitigation Strategy:

-   Engage in thorough research and initial prototyping phases to
    understand and navigate the complexities.

-   Employ modular development approaches for better management of
    different system components.

-   Consider consulting or hiring experts for specialized guidance on
    specific technologies.

2\. Project Scope Creep

Risk: Expanding or altering the project scope might lead to delays and
budget overruns.

Mitigation Strategy:

Clearly define the project scope and the features included in the MVP
from the start.

Implement a structured change management process for handling scope
alterations.

3\. Resource and Time Constraints

Risk: Limited resources and time constraints could potentially impact
the quality and timely delivery of the project.

Mitigation Strategy:

-   Plan a realistic timeline that includes buffer periods for
    unforeseen delays.

-   Manage resources efficiently and prioritize tasks effectively.

-   Track progress regularly to promptly identify and address any
    delays.

4\. Data Security and Privacy Concerns

Risk: Managing sensitive healthcare data necessitates stringent security
measures, especially when using Google Sheets accessed by all employees.

Mitigation Strategy:

-   Implement industry-standard encryption and robust security
    protocols.

-   Train staff in secure data handling and privacy policies and
    restrict access to Google Sheets as necessary.

5\. Integration with Legacy Systems

Risk: Challenges might arise when integrating with outdated or varying
standards of existing healthcare facility systems.

Mitigation Strategy:

-   Perform extensive research and testing on existing systems in
    healthcare facilities.

-   Develop integration modules that are adaptable and flexible to
    different systems.

6\. User Adaptation in High-Stakes Environments

Risk: Resistance from users in high-pressure healthcare settings to new
technology, particularly if perceived as complex.

Mitigation Strategy:

-   Focus on creating a user-friendly design that is easy to understand
    and use.

-   Provide comprehensive training and robust support during the
    technology transition phase.

7\. Accurate Real-time Inventory Tracking

Risk: Inaccurate inventory data may result in critical stock shortages
or surplus in healthcare settings.

Mitigation Strategy:

-   Implement features for real-time inventory tracking with robust
    failsafe checks.

-   Regularly validate system data against physical inventory checks to
    ensure accuracy.

8\. Scalability for Diverse Healthcare Facilities

Risk: The system may initially lack scalability or adaptability for
different sizes and types of healthcare facilities.

Mitigation Strategy:

-   Design the application with scalable architecture from the outset.

-   Test the application in various healthcare settings and make
    iterative adjustments for scalability.

9\. Data Synchronization and Integration Challenges

Risk: Synchronizing data between the application and Google Sheets,
particularly with large data volumes, could be challenging.

Mitigation Strategy:

-   Optimize API calls and refine data handling processes for
    efficiency.

-   Regularly test and monitor data synchronization to ensure accuracy
    and efficiency.

## Conclusion

The UnityStock Hub project represents a significant step towards
modernizing inventory management in healthcare facilities, particularly
care homes. By meticulously integrating advanced technologies like
React.js, Node.js, Axios, and Google Sheets API into a user-centric
framework, the project aims to address the critical inefficiencies of
traditional inventory systems. With a strong emphasis on user
experience, detailed in the user stories, and strategic prioritization
of essential features, UnityStock Hub is positioned to offer a
streamlined, efficient, and accessible solution. The project's
structured development timeline, robust technical stack, and proactive
approach to potential challenges underscore a commitment to delivering a
reliable and innovative product. UnityStock Hub, therefore, stands as a
promising advancement in digital healthcare solutions, aiming to
significantly enhance inventory management processes while adapting to
the dynamic needs of the healthcare sector.