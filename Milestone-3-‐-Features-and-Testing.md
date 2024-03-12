## Introduction

To address the milestone for the project, incorporating features identified from the MVP (Minimum Viable Product) stage, critiques received, and the outcomes of test plan, I organized a structured walkthrough of the implemented features. This walkthrough will cover the enhancements made to the home page, user registration, profile, login page, department, subdepartment, and inventory pages.

## MVP
### **Basic Inventory Management for Admin**
* **MVP Feature:** The MVP allowed administrators to add, edit, delete, and view inventory items, providing them with comprehensive control over stock management.

**Enhancements:** Building on this foundation, the user interface for administrative tasks to make it more intuitive. Error handling was improved to provide clearer feedback during inventory management tasks, such as validations for adding or editing items to prevent stock inconsistencies.

**Benefit:** These improvements ensure that administrators can manage inventory more accurately and efficiently, reducing the likelihood of stock discrepancies and enhancing overall operational control.

### **Basic Inventory Management for Employee**
* MVP Feature: Employees were enabled to edit and view inventory items, simplifying day-to-day inventory management tasks.

**Enhancements:** Expanded employee capabilities to include more granular edits, such as quantity adjustments directly from the inventory list. The interface was also optimized to make these tasks quicker and more straightforward.

**Benefit:** These enhancements empower employees to contribute more effectively to inventory accuracy and management, streamlining operations and improving the workflow.
### **Google Sheets Integration**
* MVP Feature: Real-time data synchronization between the React.js application and Google Sheets was established, offering a familiar and accessible way to manage inventory data.

**Enhancements:** To build upon the MVP's Google Sheets integration, implemented additional error checking and data validation features to ensure the integrity of the data synchronized between the application and Google Sheets.

**Benefit:** The enhanced integration with Google Sheets now provides a more reliable and robust system for managing inventory data, ensuring that information remains current and reducing the risk of data entry errors.

### **User Authentication**
* MVP Feature: A secure login system was implemented to ensure that access to the inventory system was restricted to authorized personnel.

**Enhancements:** The authentication system was strengthened with additional security measures, such as two-factor authentication (2FA), to further protect sensitive inventory data. And also improved the user interface for login and registration processes to enhance user experience.

**Benefit:** With these security enhancements, the inventory system is now better protected against unauthorized access, ensuring that sensitive data is secure and access is granted only to users with proper credential.

## Application Pages

### **Home Page**

**Initial Feedback:** The home page initially caused confusion among users with its "Welcome Back" message and the interplay of background images and buttons, which detracted from the user experience.

**Enhancements:** I will simplify the home page design to create a more welcoming and less confusing first impression. This included clearer navigation cues and a more personalized greeting message to enhance user engagement.

**Result:** The redesigned home page will serves as a clear, engaging entry point that efficiently guides users into the application.
![Home page](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/2d3a6b74-4579-4277-8efa-251fbb88d37c)


### **User Registration and Login Page**
**Initial Feedback:** Users found the registration process to be cumbersome, and the login page had issues with user detail pop-ups after logging in.

**Enhancements:** The registration flow was streamlined, and success messages were made more intuitive by relocating them to the bottom of the page. The login process was refined to ensure a smoother user experience with clearer navigation for new users.

**Result:** The registration and login process will be more intuitive, encouraging new users to join with less friction and more clarity.
![Registration Page](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/2f522d1e-8934-461f-b27b-39bd894e9ad8)

![Login Page](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/0a2d0dc4-d0bc-4e95-ab05-6cf055bc1025)

### **Profile Page**
**Initial Feedback:** The profile page initially defaulted to an edit mode, which could be overwhelming for users simply looking to review their information.

**Enhancements:** I will adjust the profile page to default to a view mode, with a clear option to switch to editing. Special attention was given to employee users, ensuring they could easily edit inventory quantities as needed.
**Result: **The profile page is will be more user-friendly, providing a clear and straightforward way for users to view and edit their information when necessary.
![Profile page](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/69b9e7f9-bb76-444c-836f-7a143887dbbe)


## **Department and Subdepartment Pages**
**Initial Feedback:** Users found the inclusion of unnecessary department items in the menu and experienced issues with subdepartment filters not working correctly.

**Enhancements:** I will refine the menu to remove irrelevant items and fixed the filtering issues, ensuring that users can navigate these pages without confusion or unnecessary clutter.

**Result:** The department and subdepartment pages are will be more streamlined and functional, making it easier for users to find the information they need.

_**Admin View**_

**Department**
![Department](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/9ddd051a-ac97-4430-93de-ce9162909b8f)
**Add/ Edit Department**
![Add Department](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/bae4454e-a7b7-4caa-bb27-a52b8aa5d07d)

**Sub Department**
![Sub Department](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/9655be4c-4c9a-420a-91a5-e7003269f6bb)
**Add/ Edit Sub Department**
![Add sub department](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/a89929bf-2c6e-4e28-82a5-19de0d5d0141)

_**Employee View**_

**Department**
![Department](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/e2a0a24b-0ab4-40fa-9733-5a03f73423f9)

**Sub Department**
![SubDivision](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/ed065c79-3715-45d1-b7a1-22f70a09b8c2)


**## Inventory Page**

**Initial Feedback:** The inventory page lacked comprehensive filtering options, making it difficult for users to locate specific items efficiently.

**Enhancements:** Comprehensive filtering options were added to the inventory page, alongside layout adjustments to accommodate these new filters without overwhelming the user interface.

**Result:** With the introduction of effective filtering options and a cleaner layout, the inventory page now offers a more efficient and user-friendly experience for locating items.

**Inventory Page - Admin**
![View Inventory](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/08608772-8223-4ccc-8768-92fecbdf47a3)
**Add Inventory Page - Admin**
![Add Inventory](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/b1f7832a-c0b6-4f50-846d-780f5e3c3be3)

**Inventory Page - Employee**
![view inventory page](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-JosmiJose14/assets/12296093/ca137631-b3b0-4622-a18d-199fa28a7e59)


## Overall Impact of Enhancements
Across all these pages, the common theme was simplification, clarification, and enhancement of user interaction. By addressing specific feedback points and implementing targeted improvements,I've made the application not only more intuitive and efficient but also more aligned with the needs and expectations of theusers. The journey from MVP feedback to the current milestone has been deeply informed by user input, driving home the importance of listening to and engaging with the user community at every step of the development process.
