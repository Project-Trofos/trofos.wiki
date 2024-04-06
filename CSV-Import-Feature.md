## CSV Import Feature

Course coordinators often deal with large classes, and managing relationships within the class, such as project groupings, can be complex. With such large classes, manually inputting data into Trofos would be incredibly time-consuming for coordinators. Therefore, we aim to provide a CSV import feature for course coordinators to initialize their class information on Trofos. CSV is a suitable format for this purpose, as platforms like Canvas already allow course coordinators to export their class information in a CSV format.

### Approach

The CSV file uploading is facilitated through the ImportDataModal component on the frontend. The implementation of this component is straightforward, allowing course coordinators to upload their CSV and have it sent to the backend for processing. Additionally, a template CSV file is provided within the modal. However, the main implementation work for this feature lies within the backend.

To understand the backend implementation, it's essential to grasp the requirements of the CSV file. The CSV file consists of 6 columns: Name, Email, Password, Role, TeamName, and ProjectName. The following table provides a description of each column:

| Column    | Description                                                                                                                                                                                                                          |
|-----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Name      | Display name of the user                                                                                                                                                                                                             |
| Email     | Email of the user. If intending to link the user via SSO, the email must be the same as that used by SSO login.                                                                                                                     |
| Password  | Password is only compulsory for users not signing in via SSO.                                                                                                                                                                         |
| Role      | Role of the user, can be FACULTY or STUDENT.                                                                                                                                                                                        |
| TeamName  | Team that the user belongs to. All users with a STUDENT role must be assigned to a team.                                                                                                                                            |
| ProjectName | Name of the project to be created. If this field is blank, we make use of the TeamName instead.                                                                                                                                     |

The processing of the CSV file in the backend is divided into 3 steps: Validation, Transformation, and Processing. Each of these steps is detailed below.

### Validation

In this step, the aim is to validate the information in the CSV file. The `validateImportCourseData` function is responsible for this procedure. For each column in the CSV file, the following validations are performed:

- **Email:** Check if the email is valid using the `validate` function from the `email-validator` package.
- **Password:** Ensure that a password has been supplied if the email is not an SSO email.
- **Role:** Verify that the role supplied is valid and is either STUDENT or FACULTY.
- **TeamName:** Confirm that the team name is present if the user has a STUDENT role.

Any errors encountered during the validation of a single row are appended together and subsequently added to the global error message string for the entire CSV file. The format for appending errors to the global message string includes details about the location of the error, such as row number and reason.

### Transformation

Due to the limitations of CSV file parsing, data is streamed on a row-by-row basis, which poses challenges for processing actions that require data spread across the CSV file. To overcome this limitation, a transformation step is performed on the data to facilitate the processing step. The `transformImportCourseData` function is responsible for this transformation and utilizes three different hashmaps to aggregate the data. These hashmaps are described as follows:

- **userDetailsMap:** Associates the user's email with the rest of their user information.
- **groupDetailsMap:** Associates the team's name with the rest of the group information.
- **userGroupingMap:** Used as an association table for expressing relationships between userDetailsMap and groupDetailsMap.

