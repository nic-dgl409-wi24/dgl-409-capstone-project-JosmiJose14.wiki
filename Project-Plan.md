# **Project Introduction**

This document presents a detailed roadmap for creating an innovative web application focused on inventory management. Our chosen technologies, React.js, Axios, and Google Sheets, are at the heart of this project. The application aims to streamline inventory processes with distinct functionalities tailored for two user groups: administrators and employees.

**Capabilities for Administrators:** The application empowers administrators with full control over inventory management. This includes the ability to input new items into the system, modify existing entries, remove outdated items, and conduct thorough searches within the inventory data. These capabilities are pivotal in ensuring the inventory remains current and precise.

**Employee Features:** For employees, the application offers a streamlined interface to update and peruse the inventory data. This user group will engage mainly with updating existing entries and utilizing search functionalities to navigate the inventory system, a crucial aspect for the routine operations of the business.

**Technological Framework:** Development strategy is centered around React.js, a renowned JavaScript library for crafting interactive user interfaces, ensuring an engaging and responsive application. Axios, a robust HTTP client, will be instrumental in facilitating seamless data exchanges between the React.js frontend and the backend. I have chosen Google Sheets as backend storage solution for its adaptability and ease of use, making inventory data management both efficient and accessible.

**Security and Access Management:** A comprehensive security protocol will be in place, differentiating user roles between administrators and employees. This will ensure a secure environment, maintaining integrity and privacy in access control and operations.


# **Technical Stack** 

**React.js:** I will utilize React.js to craft a dynamic and responsive front-end interface. Its modular nature allows for efficient updates and a seamless user interface, which is essential for an inventory management system.

**Axios:** Axios will play a crucial role beyond just handling HTTP requests. I will use it for implementing robust authentication and authorization processes, ensuring secure and controlled access to the application's features and data.

**Google Sheets:** Acting as a simple yet effective backend, Google Sheets will store and organize inventory data. The integration with Axios enables real-time data synchronization, making the data management process smooth and accessible.

**GitHub:** For version control and collaborative coding, GitHub will be my repository of choice. It will support the management of code changes and facilitate collaboration if needed.

**Toggl & Trello:** To manage my project effectively, I will employ Toggl for time tracking and Trello for task organization and milestone management, ensuring a well-organized and timely execution of the project.

**AWS:** Amazon Web Services will provide the necessary cloud computing resources, offering scalability and reliability for the application's hosting.

**Moodboard & Wireframe Tools:** In the initial stages, these tools will be pivotal in designing the application’s user interface and experience, guaranteeing an aesthetic and intuitive layout.

**Visual Studio Code (VS Code):** As my primary IDE, VS Code will be used for its robust features in code writing and debugging, supplemented by a wide range of extensions and integrations.

# **MVP Plan**

The MVP phase aims to establish a functional baseline for the web application, focusing on the essential features required for effective inventory management. This includes setting up the foundational user interface, implementing basic user authentication, and developing core functionalities for both administrators and employees. The moodboard and wireframe stages will ensure that the design is user-friendly and visually appealing, laying the groundwork for a more detailed and refined user experience in subsequent development phases.

In the development of the MVP for the UnityStock Hub project, while leveraging technologies like React.js, Axios, and Google Sheets as the spreadsheet backend, there are potential risks due to my relatively limited experience with these technologies. Each presents its own set of challenges; React.js, with its comprehensive ecosystem and component lifecycle, may have a steep learning curve. Axios, while simplifying asynchronous HTTP requests, requires a solid understanding of JavaScript promises and error handling. Google Sheets, used as a non-traditional database through its API, necessitates a creative approach to CRUD operations typically handled by more conventional databases.

**MVP Development Focus**

**1. Moodboard & Wireframe Creation:**  

Timeline - 29 Januvary 2024 to 5 februvary 2024 

**Moodboard:** Initially, I will develop a moodboard to visually conceptualize the application's aesthetic and user interface design elements. This will include color schemes, layout ideas, and interface inspirations to guide the overall look and feel of the application.

**Wireframe:** Following the moodboard, I will create wireframes for the application. These wireframes will serve as basic blueprints for each page, outlining the structure and placement of elements such as navigation menus, inventory lists, user login and registration forms, and admin and employee interfaces.

**2. User Authentication:**

Timeline - 5 februvary 2024 to 29 februvary 2024 

**User Registration and Login:** A simple yet secure user registration and login system will be implemented. This will enable users to create accounts and access the application with their credentials. The system will distinguish between administrator and employee roles, granting appropriate access levels.

**3. Administrator Capabilities:**

Timeline - 8 februvary 2024 to 29 februvary 2024

**Inventory Input:** Admins will be able to input new inventory items into the system, providing essential details like item name, quantity, and description.

**Edit and Delete Functions:** Admins will have the ability to edit existing inventory entries and delete items that are no longer needed.

**Search Functionality:** A search feature will be integrated to allow admins to quickly locate items within the inventory.

**4. Employee Features:**

Timeline - 8 februvary 2024 to 29 februvary 2024

**Inventory Updates:** Employees will have access to a simplified interface where they can update existing inventory information, ensuring the data remains accurate and up to date.

**Search Inventory:** Employees will also search the inventory, allowing them to easily find specific items.

**Frontend MVP:**

• User Registration Functionality

Develop a user registration form and integrate it with the backend to allow new users to create accounts.

• User Password Reset Feature

Establish a comprehensive password reset flow that includes email verification links and mechanisms for updating the password.

• First Time Login Screen Design

Design and implement a welcoming first-time login screen with clear instructions and user guidance.

• Existing Data Login Screen Development

Create a login screen that enables returning users to log in using their existing credentials, ensuring a smooth user experience.

• Data Addition Interface

Build interfaces and functionalities that allow admins to add new inventory items, ensuring the process is intuitive and efficient.

• Data Deletion/Edit Controls Implementation

Implement functionality for admins to remove/update obsolete or incorrect items from the inventory, with appropriate confirmations and safeguards.

• Data Search Capability Creation

Develop a robust and quick search feature that allows both admins and employees to efficiently locate items in the inventory.

• Data Categorization Feature

Create a system that enables admins to categorize and tag inventory items, facilitating better organization and retrieval.

• Logout Functionality Integration

Ensure there is a clear and secure method for users to log out of the platform, terminating their session effectively.

• Search Results Display Interface

Design an interface that clearly and effectively displays the search results to the user after performing a search operation.

**Backend MVP:**

• User Details Storage Post-Registration

Develop the system to securely store user details in the database after they register, including hashing of passwords.

• User Login Validation System

Create a secure login system that validates user credentials against stored details in the database.

• Password Reset Authentication

Implement a secure method to authenticate password reset requests.

• Password Update Logic Upon Reset

Develop backend logic to allow for the secure updating of user passwords in the database when a reset is performed.

• Database Schema Structure

Define and set up the database schema within Google Sheets, ensuring it is well-structured to perform basic CRUD operations.

• Logout Process Logic

Craft logic to handle the logout process, ensuring user sessions are securely ended.


# **Features and Testing**

Timeline - 29 februvary 2024 to 14 March 2024

This milestone focuses on expanding the functionality of the web application with a significant feature set, particularly for inventory monitoring and management. A rigorous testing plan is essential to ensure that all new features are reliable, user-friendly, and ready for deployment. By the completion of this milestone, the application will be prepared for an initial release, with core features tested and validated.

**Features**

- Frontend Functionality:

  Dashboard Development:

- Create a comprehensive dashboard that provides users with an overview of the inventory status, including visual indicators of items with the lowest stock.
- Implement widgets on the dashboard for quick actions like reordering or alerting relevant personnel.

- Backend Functionality:

  Stock Level Analysis:

- Write algorithms to analyze stock levels and identify items that fall below a predetermined threshold.
- Create a notification system within the backend that triggers alerts when items reach low stock levels.

**Testing Strategy:**

- Frontend Testing:
1. Responsive Testing: Ensure the application’s user interface adjusts correctly across different devices and resolutions.
1. Accessibility Testing: Verify that the application meets accessibility standards, ensuring it is usable for all users, including those with disabilities.
1. Usability Testing: Conduct user testing sessions to gather feedback on the application's ease of use and intuitiveness.

- Backend Testing:
1. Functional Testing: Test the logic of new backend features, including stock level analysis and notification systems, to ensure they function as expected.
1. Logical Testing: Validate the business logic implemented for data processing and handling within the application.

1. Deployment Preparation:
- Environment Setup: Set up the deployment environment, configuring servers and databases as needed for the live application.
- Deployment Testing: Perform a series of tests in the deployment environment to ensure that the application operates correctly in a production-like setting.



# **Final Project**

Timeline – 14 March 2024 to 21 March 2024

**1.** **Issue Revision and Bug Fixes:**

- Review feedback and testing reports to identify any bugs or issues with the current features.
- Prioritize the bugs and issues based on their impact on the application's performance and user experience.

**2. Feature Completion:**

- Assess the features that were not completed in the Features and Testing phase.
- Develop a plan to integrate these features into the application, considering the feedback and data gathered from testing.
- Implement the pending features, ensuring they align with the established user needs and application objectives.

**3. Performance Optimization:**

- Analyze application performance metrics to identify any bottlenecks or inefficiencies.
- Optimize code and database queries to improve load times and overall responsiveness.

**4. User Experience Enhancements:**

- Refine the user interface based on this feedback to enhance ease of use and ensure intuitive navigation.


**5. Final Testing:**

- Carry out a complete round of testing on all features, both old and new, to ensure full functionality.
- Ensure that all features work cohesively, and that the application behaves as expected in various scenarios.

**6. Documentation:**

- Update the documentation to reflect any changes made during this phase.
- Create training materials or guides to assist users in navigate ng the updated application.



# **Final Milestone**

Timeline - 21 March 2024 to 28 March 2024

The final milestone of the project will be a comprehensive revision cycle. This cycle will address any remaining issues, refine the application based on user feedback, and ensure that the project is well-documented and prepared for deployment and future maintenance. 

Final Revision and Deployment Milestone Plan

**1. Revision Cycle:**

- Create a detailed revision plan that categorizes and prioritizes issues based on urgency and impact on the user experience.
- Execute the revision plan, systematically resolving issues and making improvements to the application.

**2. Deployment Preparation:**

- Finalize all pre-deployment tasks, including the last checks on code quality and performance.

**3. Post-Deployment Testing:**

After deployment, perform a series of post-deployment tests to confirm that the application is functioning correctly in the live environment.

**4. Documentation:**

Ensure that all documentation is up to date, including code     documentation, system architecture, API documentation, and user manuals.




