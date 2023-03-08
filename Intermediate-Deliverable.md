# 1. Problem statement

Ever since the Covid breakout took place, all recruitment processes began to take place in the online environment, and because of this, a need for an app that easily creates a resume based on a LinkedIn profile arose. Even though LinkedIn has this feature already implemented, the app that we developed lets the user bring a personal touch to their resume, by allowing them to customize it. Also, small startups would benefit from this app because it gives them an easier and less bureaucratic process, because they could generate standardized resumes for potential candidates in a much simpler way than using the LinkedIn feature (which requires a subscription).

# 2. Functional decomposition

- Login/Register
- Possibility to generate a standardized resume by putting your LinkedIn profile link and taking the general information from there
- Possibility to add a "projects" section on the resume (which is not available on LinkedIn)
- Option to store the already generated resumes as pdfs in your account
- Possibility to choose from different templates (colors, fonts, e.g.)

# 3. Non-functional requirements list

### Security
- it has a login/register system, so people without accounts cannot access the application
- it has access only to the public data available on LinkedIn
### Utility
- it is useful because it has extra features than the LinkedIn tool (the projects feature, which is useful especially for beginners who do not have so much experience)
### Accessibility
- the app can be used at any time of the day, regardless of location
### Compatibility
-   because our project is a web app, it can be used from any operating system or hardware; the only requirement is having a web browser

# 4. State diagram

![State Diagram](https://user-images.githubusercontent.com/77334927/203769410-d5502379-85e9-4b65-b3fa-9dabaa282214.jpeg)

# 5. Prioritized product backlog (stories identified) 

You can view the backlog [here](https://github.com/orgs/inginerie-software-22-23/projects/39/views/1)

# 6. Project charter document
The project charter consists of the following aspects:

### Project Objective

Develop a fully functional app that takes a LinkedIn profile link and generates customized resumes.

### Scope

Facilitate the process of creating customizable resumes.

### Vision

The app should:
- be accessible for everyone 
- be easy to use
- give inexperienced users the possibility to have an adequate resume that stands out, by allowing them to add a Personal Projects section

### Team

- 1 Backend Developer (also acts as QA)
- 2 Frontend Developers (also act as QA)
- 1 Project Manager (also acts as scrum master)
- 1 Business Analyst

### Responsibilities

* Backend Developer:
   * develop necessary APIs for the frontend
* Frontend Developer:
   * create pages for all the functionalities
* Project Manager:
   * communicate with the client
   * create tasks and organize the team
* Business Analyst:
   * analyze how much all the services involved in the development of the app cost
   * create the budget for the project based on the analysis described above

### Stakeholders

* Backend Developer
* Frontend Developer
* Project Manager
* Business Analyst
* Users (of the app)
* Customers (businesses)

### Budget

Employees work for 8h/day.

Sprint: 2 weeks - 10 days

* Daily: 20 min (BA, Devs, PM)
* Planning:  1 h (per week) (BA, Devs, PM)
* Refinement: 1 h (per week) (BA, Devs)
* Review: 1 h (per week) (BA, Devs)

1 BA - 1 x 10 days = 10 days

3 Devs - 3 x 10 days = 30 days

1 PM - 1 x 10 days = 10 days

—------------------------------

=> 50 days

Daily: 5 persons * 3.33 h = 16.65 h => 16.65/8 ~ 2 days

Planning: 5 persons * 2 h = 10 h => 10/8 = 1.2 days

Refinement: 4 persons * 2 h = 8h => 8/8 = 1 day

Review: 4 persons * 2 = 8 h => 8/8 = 1 day

—-------------------------------------------------------

=> 5.2 days

Per sprint, the team needs 50 - 5.2 = 44.8 days for actual work on the project.

Salary for each person per day:
* BA - 125€

* Devs - 100€

* PM - 150€

10 days * 125€ + 30 days * 100€ + 10 days * 150€ = 1250 + 3000 + 1500 = 5750€

The budget for the project is 5750€/sprint.

The project will be completed in 6 sprints.

### Risk Register

* Scope creep
   * Probability: 20%
   * Impact: 80%
   * Planned response: extra meetings
* Project design and deliverable definition is incomplete
   * Probability: 10%
   * Impact: 90%
   * Planned response: extra meetings, in order to make the requirements more clear
* Project schedule is not clearly defined or understood
   * Probability: 5%
   * Impact: 60%
   * Planned response: one extra meeting in which the project manager discusses with the devs about their availability
* Delays and difficulties in obtaining opinions
   * Probability: 40%
   * Impact: 80%
   * Planned response: keep contacting the client/the PM until receiving a response
* Underestimation of design budget
   * Probability: 20%
   * Impact: 50%
   * Planned response: recalculate the budget 
* Health risk for the employees
   * Probability: 5%
   * Impact: 90%
   * Planned response: replacing the employees and recalculate the budget based on their performance/experience

# 7. Roadmap: High level (epic/ feature level)
![Runtime Terror - Roadmap_page-0001](https://user-images.githubusercontent.com/79568914/204097961-7f3caca1-ecb8-43a9-8a24-4d967adf9e93.jpg)

# 8. Definition of Done 
* The implementation is completed and the code is merged in the corresponding branches
* The unit testing has been performed and all the tests have passed
* The code review has been done
* The bugs are reported as issues in GitHub


# 9. Definition of ready
The application is considered ready, when:
* All of the user stories are defined, clear and testable.
* All of the user stories acceptance criteria are defined.
* For each user story, there is at least one developer assigned to it.
* The team has a good idea about how to demo the user stories.