### Use Case: Add Admin
| Section          | Details                                                   |
|------------------|-----------------------------------------------------------|
| **Actors**       | Admin                                                     |
| **Description**  | The Admin adds a new administrator to the system.         |
| **Preconditions**| Admin is authenticated and logged in.                     |
| **Postconditions**| New admin is added to the system database.               |
| **Basic Flow**   | 1. Admin selects "Add Admin" option.<br>2. Admin fills in required details.<br>3. Admin submits the form.<br>4. System validates and saves the new admin details. |
| **Exception Flow**| 1. If details are incomplete, prompt user to complete them.<br>2. If validation fails, show an error message. |

### Use Case: Add Worker
| Section          | Details                                                   |
|------------------|-----------------------------------------------------------|
| **Actors**       | Admin                                                     |
| **Description**  | The Admin adds a new worker to the system.                |
| **Preconditions**| Admin is authenticated and logged in.                     |
| **Postconditions**| New worker is added to the system database.              |
| **Basic Flow**   | 1. Admin selects "Add Worker" option.<br>2. Admin fills in required details.<br>3. Admin submits the form.<br>4. System validates and saves the new worker details. |
| **Exception Flow**| 1. If details are incomplete, prompt user to complete them.<br>2. If validation fails, show an error message. |

### Use Case: Sign In
| Section          | Details                                                   |
|------------------|-----------------------------------------------------------|
| **Actors**       | Worker, Admin                                             |
| **Description**  | User signs in to the system.                              |
| **Preconditions**| User has valid credentials.                               |
| **Postconditions**| User is logged into the system.                          |
| **Basic Flow**   | 1. User navigates to the sign-in page.<br>2. User enters username and password.<br>3. User submits the form.<br>4. System authenticates the user and grants access. |
| **Exception Flow**| 1. If credentials are incorrect, show an error message.<br>2. If the account is locked, notify the user. |

### Use Case: Add Participant
| Section          | Details                                                   |
|------------------|-----------------------------------------------------------|
| **Actors**       | Admin                                                     |
| **Description**  | Admin adds a new participant to a project.                |
| **Preconditions**| Admin is authenticated and logged in.                     |
| **Postconditions**| New participant is added to the project.                 |
| **Basic Flow**   | 1. User selects "Add Participant" option.<br>2. User fills in required details.<br>3. User submits the form.<br>4. System validates and saves the participant details. |
| **Exception Flow**| 1. If details are incomplete, prompt user to complete them.<br>2. If validation fails, show an error message. |

### Use Case: Add/Delete Project
| Section          | Details                                                   |
|------------------|-----------------------------------------------------------|
| **Actors**       | Admin.                                                    |
| **Description**  | Admin adds or deletes a project.                          |
| **Preconditions**| Admin is authenticated and logged in.                     |
| **Postconditions**| Project is added to or deleted from the system.          |
| **Basic Flow**   | 1. User selects "Add/Delete Project" option.<br>2. User fills in required details or selects project to delete.<br>3. User submits the form.<br>4. System validates and processes the request. |
| **Exception Flow**| 1. If details are incomplete, prompt user to complete them.<br>2. If validation fails, show an error message.<br>3. If project cannot be deleted due to dependencies, show an error message. |

### Use Case: Find Specific Project
| Section          | Details                                                   |
|------------------|-----------------------------------------------------------|
| **Actors**       | Admin, Worker, Guests                                     |
| **Description**  | User searches for a specific project.                     |
| **Preconditions**| no authentication or logged in needed.                    |
| **Postconditions**| Project details are displayed.                           |
| **Basic Flow**   | 1. User selects "Find Specific Project" option.<br>2. User enters search criteria.<br>3. User submits the search.<br>4. System retrieves and displays the project details. |
| **Exception Flow**| 1. If no project matches the criteria, show an error message. |

### Use Case: Print Report
| Section          | Details                                                   |
|------------------|-----------------------------------------------------------|
| **Actors**       | Admin, Worker                                             |
| **Description**  | Admin or worker prints a report.                          |
| **Preconditions**| Admin/Worker is authenticated and logged in.              |
| **Postconditions**| Report is printed.                                       |
| **Basic Flow**   | 1. User selects "Print Report" option.<br>2. User selects the report type and criteria.<br>3. User submits the request.<br>4. System generates and prints the report. |
| **Exception Flow**| 1. If the printer is not available, show an error message.<br>2. If there is an error generating the report, notify the user. |

### Use Case: Find Specific Participant
| Section          | Details                                                   |
|------------------|-----------------------------------------------------------|
| **Actors**       | Admin                                                     |
| **Description**  | Admin searches for a specific participant.                |
| **Preconditions**| Admin is authenticated and logged in.                     |
| **Postconditions**| Participant details are displayed.                       |
| **Basic Flow**   | 1. User selects "Find Specific Participant" option.<br>2. User enters search criteria.<br>3. User submits the search.<br>4. System retrieves and displays the participant details. |
| **Exception Flow**| 1. If no participant matches the criteria, show an error message. |

### Use Case: Update Project
| Section          | Details                                                   |
|------------------|-----------------------------------------------------------|
| **Actors**       | Admin, Worker                                             |
| **Description**  | Admin or worker updates project details.                  |
| **Preconditions**| Admin/Worker is authenticated and logged in.              |
| **Postconditions**| Project details are updated in the system.               |
| **Basic Flow**   | 1. User selects "Update Project" option.<br>2. User modifies project details.<br>3. User submits the updates.<br>4. System validates and saves the updates. |
| **Exception Flow**| 1. If details are incomplete, prompt user to complete them.<br>2. If validation fails, show an error message. |

### Use Case: Fill Details of Participant
| Section          | Details                                                   |
|------------------|-----------------------------------------------------------|
| **Actors**       | Guest                                                     |
| **Description**  | Guest fills in the details of a participant.              |
| **Preconditions**| Guest has access to the form.                             |
| **Postconditions**| Participant details are submitted to the system.         |
| **Basic Flow**   | 1. Guest accesses the participant details form.<br>2. Guest fills in the required details.<br>3. Guest submits the form.<br>4. System validates and saves the details. |
| **Exception Flow**| 1. If details are incomplete, prompt user to complete them.<br>2. If validation fails, show an error message. |