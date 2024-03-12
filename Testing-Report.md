# Introduction
## Objective of Testing:
 The primary goal was to evaluate the usability and functionality of the inventory application from the perspectives of two distinct user roles: Administrator and Employee. The focus was on navigating through the application's various features, identifying usability issues, and gathering user feedback to enhance the overall user experience.

## Methodology
**Participants:** Testing involved three users - Sai, Priya, and Meet - who interacted with the application as both Administrators and Employees. These participants were chosen to represent a range of experiences and to provide insights into the application’s usability across its intended user base.

## Test Environment and Procedure: 
Participants were briefed on the basic functionalities of the inventory application before commencing the test. They were then asked to navigate through the application, performing a series of tasks designed to cover all major functionalities. Observations focused on user interactions, the intuitiveness of the UI, and any difficulties encountered during navigation or task completion.

## Data Collection:
 Feedback was collected through a combination of direct observation, and post-task interviews to capture a comprehensive view of the user experience, including both qualitative and quantitative data.

## Detailed Feedback and Actionable Insights
### Home Page
Confusion with "Welcome Back" Message: Testers found the welcome message confusing, possibly because it was not personalized or clear in its intent. 

**Action:** Consider personalizing the message or making its purpose clearer to enhance user engagement.

**Background Image and Buttons Confusion:** 

The combination of the background image with buttons created a confusing visual experience. 

**Action:** Simplify the design by choosing clearer, distinct elements that do not blend into each other, improving navigability.

### Register Page
**User Details Popup Post-Login:** Users were confused by the popup of user details after logging in and navigating.

**Action:** Streamline the user experience by ensuring popups are contextually relevant or by moving success messages to a less intrusive area, like the bottom of the page.

### Employee Login
**Unnecessary Menu Items:** The presence of a 'department' menu item was deemed unnecessary by the testers. 

**Action:** Simplify the menu by removing irrelevant items, focusing on what's essential for the user's role.

**Editing and Redirect Issues:** There were problems with the redirection after editing, and some filters were not functioning as expected.

**Action:** Debug and ensure that the edit function redirects correctly and that all filters are fully operational.

### Administrator Login
**Home Page Redirection and Mandatory Image Upload:** Testers noted that they weren't redirected to the home page after login and that image uploads were mandatory, which they found cumbersome. 

**Action:** Fix the redirection issue and reconsider whether image uploads need to be mandatory, possibly making them optional.

**Functional Issues:** Problems were identified with delete functionality, unintentional changes to selected values, and allowing past dates in the expiry date selector.

**Action:** Address these specific functional issues by ensuring the delete function works, maintaining the integrity of selected values, and restricting past dates in date selectors.

### General Usability and Design
**Navigation and Authentication:** Testers found navigating back and forth between pages problematic, and there were implicit concerns about authentication processes. 

**Action:** Improve the navigation flow and ensure robust authentication mechanisms are in place.

**Responsive Design:** Issues were noted with spacing and alignment in the application's responsive design.

**Action:** Conduct a thorough review and adjustment of the application's design to ensure it is fully responsive and visually appealing on all devices.

**Footer Links:** The non-functional footer links were a concern. Action: Ensure all footer links are active and lead to the intended pages or resources.

**Future Research Plans**

**Iterative Testing:** The insights from this round of testing will inform the next set of design and development priorities. Future testing should expand to include a wider range of users and potentially explore additional functionalities not covered in this round.

**Adjustments to Methodology:** Based on the outcomes of this test, future research may incorporate more diverse data collection methods, such as targeted surveys or A/B testing, to validate the effectiveness of implemented changes and explore new areas for improvement.

## Conclusion
This user testing session has provided valuable insights into the usability and functionality of the inventory application. By addressing the identified issues and implementing the suggested improvements, we can enhance the user experience for both Administrators and Employees. Ongoing testing and refinement will be crucial to ensure the application meets user needs effectively and efficiently.