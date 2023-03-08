# Sprint 4 - Getting LinkedIn Data

### Sprint Backlog

Below is a snapshot of this sprint's backlog:

<img src="https://user-images.githubusercontent.com/79529127/214028024-96c5ee8b-4957-4e51-833f-c7faf063c184.png" alt="backlog-4" width="500"/>

### Sprint Report

The goals set at the beginning of this sprint were to first retrieve data from a LinkedIn profile, data which will later be used to create a resume, and then to check whether a LinkedIn profile link provided by a user is valid.

The following items from the backlog were completed during this sprint:
* Finalise the backend code for LinkedIn data retrieval
* Finalise the frontend code for LinkedIn data retrieval
* Finalise the backend code for LinkedIn profile link validation

In terms of acceptance criteria, this sprint ensures that a user’s LinkedIn data is stored in the database, and that the provided link matches a real LinkedIn account.

In the following sprint, the aim is to work on the resumes portion of the project - specifically, generating a resume based on a chosen template and downloading that resume.

### Retrospective Outcome

In retrospect, this sprint was successful because we were able to finalise the backend portion of the project and therefore ensure that the main objective of a LinkedIn Crawler is completed - data retrieval for resume generation. In addition to this, it is important to validate a profile link to account for unexpected behaviour in the application, which was also completed during this sprint. Without a real LinkedIn profile, the application cannot generate a resume. 

As a takeaway for the following sprint, we will pay close attention to testing that the generated resumes display accurate information in the desired format.

### Review Session

### User Stories & Acceptance Criteria

User Stories:

* As a user, I want my public LinkedIn info to be stored in the app.
* As a business owner, I want to ensure that the provided link is adequate.

Acceptance Criteria:

GIVEN a guest is on the _My Profile_ page  
WHEN they complete the add LinkedIn profile flow  
THEN their data will be stored in the database.

GIVEN a guest is on the _My Profile_ page  
WHEN they enter a link  
THEN it must be ensured that the provided data is linked to a valid LinkedIn account.

<img width="667" alt="profile_link" src="https://user-images.githubusercontent.com/79061408/214527600-03cf76b3-a4c9-4cd5-a485-029f95163215.png">

# Sprint 5 - Resumes

### Sprint Backlog

Below is a snapshot of this sprint's backlog:

<img src="https://user-images.githubusercontent.com/79529127/214030367-7f23360b-abe5-4267-bf7a-761d02f27b8e.png" alt="backlog-5" width="500"/>

### Sprint Report

The goals set at the beginning of this sprint were to create three different resume templates that a user can choose from in order to obtain a generated CV, and to provide the user with the option to download that generated CV.

The following items from the backlog were completed during this sprint:
* Create a first resume template
* Create a second resume template
* Create a third resume template
* Add option to download the generated resume in PDF format

An issue that arose during this sprint was that when downloading the resume as a PDF, special characters were missing and the styling of the text was changed - we wanted the resume in PDF format to look the same as the one displayed in the browser. The decision was made to postpone the fix for this bug until the next sprint.

In terms of acceptance criteria, this sprint ensures that a user can choose a desired resume template from several options and that they can also download it as a PDF in order to potentially upload it for job applications. 

In the following sprint, the aim is to focus more on the look of the application rather than its functionality, and to include a customisable projects section for resumes.

### Retrospective Outcome

In retrospect, this sprint was successful because we made significant progress to the overall application by designing the resume templates and making a start to the download functionality. Additionally, the PDF bug was discovered, with a plan to fix it in the next sprint.

As a takeaway for the following sprint, the aim is to finalise the resume part of the project and then focus more on the design of the application. Furthermore, we plan to write and run user acceptance tests.

### Review Session

### User Stories & Acceptance Criteria

User Stories:
* As a user, I want to be able to choose from multiple resume templates.
* As a user, I want to be able to download my generated resume in PDF format.

Acceptance Criteria:

GIVEN a guest is on the _Generate Resume_ page  
WHEN they generate a resume  
THEN the user will choose from a variety of templates for the resume.

GIVEN a guest has completed the generate a resume flow  
WHEN they click on the “Download” button  
THEN the resume will be downloaded on their device in PDF format.

<img width="521" alt="resume1" src="https://user-images.githubusercontent.com/79061408/214544451-07e593e6-5642-423c-87bb-661669925cfb.png">

<img width="491" alt="resume2" src="https://user-images.githubusercontent.com/79061408/214544315-fdf308c8-6c99-43b8-8f4c-20dfd93ac85d.png">

<img width="547" alt="resume3" src="https://user-images.githubusercontent.com/79061408/214544330-37ca2808-ddd9-46dc-8f5e-7d6904e256b8.png">

# Sprint 6 - Resumes

### Sprint Backlog

Below is a snapshot of this sprint's backlog:

<img src="https://user-images.githubusercontent.com/79529127/214050436-b88e74f3-e690-422e-a602-6d56f496e39f.png" alt="backlog-6" width="500"/>

### Sprint Report

The goals set at the beginning of this sprint were to finish the resume generation part of the project by adding a projects section and fixing the PDF bug, and to spend some time working on the design of the application.

The following items from the backlog were completed during this sprint:
* Add section to resume for a user to input their own projects
* Fix the PDF bug
* Write and run user acceptance tests
* Redesign the _Login_ page
* Redesign the _Home_ page

Regarding the bug discovered in the previous sprint, it was resolved by fixing both the special characters and the styling for the second resume template.

In terms of acceptance criteria, this sprint ensures a smoother user experience, by creating a pleasant application design and offering more flexibility in terms of resume customisation. 

In the following sprint, which is the hardening sprint, the aim is to focus on finalising the project’s documentation, including updating the Wiki and the README file, and creating the demo for the application.

### Retrospective Outcome

In retrospect, this sprint was successful because we completed and fixed the download resume functionality, we wrapped up the resume design by adding an additional projects section and we focused on the stylisation of the application.

As a takeaway for the following sprint, the plan is to make sure that documentation is up to date.

### Review Session

### User Stories & Acceptance Criteria

User Stories:
* As a user, I want to be able to choose from multiple resume templates.
* As a user, I want to be able to manually add projects in a section on the resume, besides the data from my LinkedIn account.

Acceptance Criteria:

GIVEN a guest is on the Generate Resume page  
WHEN they generate a resume  
THEN the user will choose from a variety of templates for the resume.

GIVEN an user is going through the generate a resume flow  
WHEN they select “Add projects”  
THEN a new section will be added to the resume, where the user will be able to add their own text.

<img width="356" alt="projects" src="https://user-images.githubusercontent.com/79061408/214528131-7aa474ab-e410-42c0-9f70-fa17fac6aacb.png">
