1. Use Case: Add Admin
Actors:

Admin
Description:

This use case describes the process through which a current admin adds a new admin to the system.
Preconditions:

The user is already logged in as an admin.
Postconditions:

A new admin is successfully added to the system.
Basic Flow:

Admin navigates to the 'Add Admin' section.
Admin enters the details of the new admin.
Admin confirms the addition.
The system validates the details and adds the new admin to the database.
A confirmation message is displayed to the admin.
Exception Flow:

If the details are invalid, the system displays an error message and prompts for correction.
2. Use Case: Add Worker
Actors:

Admin
Description:

This use case describes the process of adding a new worker to the system.
Preconditions:

The user is logged in as an admin.
Postconditions:

A new worker is added to the system.
Basic Flow:

Admin navigates to the 'Add Worker' section.
Admin inputs the necessary details for the new worker.
Admin submits the information.
The system verifies and adds the worker to the database.
A confirmation message is shown to the admin.
Exception Flow:

If the worker details are incorrect or incomplete, the system displays an error message for correction.
3. Use Case: Identify Sign In
Actors:

Worker
Admin
Description:

This use case covers the process of signing into the system.
Preconditions:

The user has valid credentials.
Postconditions:

The user is logged into the system.
Basic Flow:

User navigates to the sign-in page.
User enters username and password.
User clicks the 'Sign In' button.
The system verifies the credentials.
The user is granted access to the system.
Exception Flow:

If credentials are incorrect, an error message is displayed and the user is prompted to try again.
4. Use Case: Add/Delete Project
Actors:

Admin
Description:

This use case handles the addition or deletion of a project.
Preconditions:

The user is logged in as an admin.
Postconditions:

The project is successfully added or deleted from the system.
Basic Flow:

Admin navigates to the 'Projects' section.
Admin chooses to either add or delete a project.
For adding: Admin enters project details and submits.
For deleting: Admin selects a project and confirms deletion.
The system processes the request and updates the database.
A confirmation message is shown to the admin.
Exception Flow:

If the project details are invalid or the project cannot be deleted (due to dependencies), an error message is displayed.
5. Use Case: Find Specific Project
Actors:

Admin
Worker
Description:

This use case allows users to search for a specific project.
Preconditions:

The user is logged into the system.
Postconditions:

The requested project information is displayed.
Basic Flow:

User navigates to the 'Find Project' section.
User enters the project identifier or name.
User submits the search query.
The system searches the database and retrieves the project information.
The project details are displayed to the user.
Exception Flow:

If the project is not found, the system displays an error message.
6. Use Case: Print Report
Actors:

Admin
Worker
Description:

This use case describes the process of generating and printing a report.
Preconditions:

The user is logged into the system.
Postconditions:

The report is generated and printed.
Basic Flow:

User navigates to the 'Reports' section.
User selects the type of report to generate.
User initiates the report generation.
The system generates the report.
User selects the print option.
The system sends the report to the printer.
Exception Flow:

If there is an error in generating the report or connecting to the printer, an error message is displayed.
7. Use Case: Find Specific Participant
Actors:

Admin
Worker
Description:

This use case allows users to search for a specific participant.
Preconditions:

The user is logged into the system.
Postconditions:

The requested participant information is displayed.
Basic Flow:

User navigates to the 'Find Participant' section.
User enters the participant identifier or name.
User submits the search query.
The system searches the database and retrieves the participant information.
The participant details are displayed to the user.
Exception Flow:

If the participant is not found, the system displays an error message.
8. Use Case: Fill Details of Participant
Actors:

Guest
Description:

This use case describes the process of a guest filling in their details as a participant.
Preconditions:

The user is accessing the system as a guest.
Postconditions:

The participant details are submitted and stored in the system.
Basic Flow:

Guest navigates to the 'Participant Details' section.
Guest fills in the required details.
Guest submits the information.
The system validates and stores the details.
A confirmation message is displayed to the guest.
Exception Flow:

If the details are invalid or incomplete, the system displays an error message for correction.
9. Use Case: Update Project
Actors:

Admin
Description:

This use case describes the process of updating an existing project's details.
Preconditions:

The user is logged in as an admin.
Postconditions:

The project details are updated in the system.
Basic Flow:

Admin navigates to the 'Update Project' section.
Admin selects the project to be updated.
Admin modifies the project details.
Admin submits the updated details.
The system validates and updates the project information in the database.
A confirmation message is shown to the admin.
Exception Flow:

If the updated details are invalid or if there is an error in updating the database, an error message is displayed.