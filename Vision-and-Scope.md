# Vision and Scope Document

## 1. Problem Statement

### 1.1 Background
The objective of this project is to develop a job board website to bridge the gap between Kasetsart University's (KU) students and alumni in the fields of Software and Knowledge Engineering (SKE) and Computer Engineering (CPE) and relevant companies. The current lack of a centralized platform weakens this connection, limiting student access to job opportunities. This application will serve as a dedicated recruitment channel, enhancing the job-seeking experience for KU students and alumni while providing companies with a direct opportunity to recruit talent from these specific programs.

### 1.2 Stakeholders and Their Needs

| Stakeholder   | Major Interests                                     | Value                                              |
|---------------|-----------------------------------------------------|----------------------------------------------------|
| Companies     | Access to KU talent, centralized application process| Ability to post jobs, manage applications, and hire talent quickly |
| KU Students/Alumni | Find relevant job and internship opportunities | Access to job postings and an easy application process targeted at KU talent    |
| KU Staff      | Look into job posted by companies                   | Ability to evaluate current job market                             |
| System Admins | Maintain quality and relevance of job postings      | Control over job posts, user verification, and spam prevention     |

### 1.3 Users
- **Companies**: Looking to post job openings and internships.
- **KU Students/Alumni**: Specifically, software and knowledge engineering and computer engineering students/alumni who want to find job opportunities.
- **KU Staff**: Exploring the job postings by companies and assessing the needs of the job market.
- **System Admins**: Manage the platform, ensuring that only appropriate job postings are visible.

### 1.4 Existing Solutions and Opportunity
Current job boards like JobsDB do not filter opportunities specifically for KU students, especially for SKE and CPE students/alumni, leading to missed connections. This platform provides an opportunity to create a tailored job board that meets the specific needs of SKE and CPE students, while also allowing companies to target their job postings effectively.

## 2. Vision of the Solution

### 2.1 Vision Statement
To create a user-friendly job board specifically for KU students that connects them with internship and job opportunities, while providing companies with a centralized process for posting jobs and managing applications.

### 2.2 Features
- Job posting and post management for companies.
- An Admin must manually approve all job posts before they are published.
- Job searching and filtering (Type, Location, Experience Level).
- Dashboard for companies' HR to manage applications for jobs posted on the site.
- Email notification for new applications (companies).
- Company branding (Company logo, Company Banner, description, emails, etc.) and Job post customization (Job description, qualification, type, etc.).
- Admin approval process for student and staff registration.
- Admin dashboard for verifying accounts and approving/disapproving job posts.
- Student/Alumni job application with essential document attachment.
- Student/Alumni profile (stored essential data including Name, Picture, Occupation, Contacts, Social Account (i.e., LinkedIn, GitHub)).
- Email notification for students for application status update (reject/approve).
- University Staff Account (with @ku.th Gmail) with minimal profile details.
- Google OAuth2 to register Student and University Staff (requires manual data input to fully register).
- Account registration form for KU student/alumnus/staff.
- Bot/Spamming Prevention Mechanics.

### 2.3 Features That Will Not Be Developed
- Chat functionality between students and companies.
- Custom application forms beyond standard submission.
- Verification for companies posting jobs.
- Automatic verification for companies posting jobs (all posts are subject to admin approval).

### 2.4 Assumptions and Risks
- Assumption: The Admin team will have the capacity to manually review and approve all job posts and user registrations in a timely manner.
- Risk and Mitigation:
    1. Risk 1
        - Risk:Potential for spam and inappropriate job postings.
        - Mitigation: Admin must approve all post manually and have mechanics to prevent spamming.
    2. Risk 2
        - Risk: Potential for impersonation of the company.
        - Mitigation: Admin must approve company account creation.

## 3. User Stories

<table>
  <thead>
    <tr>
      <th>ID</th>
      <th>User Story</th>
      <th>Acceptance Criteria</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>US1</td>
      <td>As a company HR representative, I want to post and manage job openings easily, so that I can attract and receive applications from KU students.</td>
      <td>Job is posted and visible after admin approval. HR can edit and remove their job posts.</td>
    </tr>
    <tr>
      <td>US2</td>
      <td>As a KU student/alumnus, I want to search and apply for job and internship opportunities so that I can secure a position that fits my career goals.</td>
      <td>Student/Alumnus can apply to job posts with the required documents and receive status update notifications.</td>
    </tr>
    <tr>
      <td>US3</td>
      <td>As a company HR representative, I want to view and manage applications for my job posting so that I can track and/or contact each candidate.</td>
      <td>HR can access a dashboard showing applications for their jobs and can update the application status (approve/reject).</td>
    </tr>
    <tr>
      <td>US4</td>
      <td>As a company HR representative, I want to see the essential details of student applicants, so that I can make informed decisions.</td>
      <td>HR can view the applied student's profile, attached documents (i.e., Resume, Transcript), and contact information from their application dashboard.</td>
    </tr>
    <tr>
      <td>US5</td>
      <td>As a KU staff member, I want to browse available job postings, so that I can assess current industry needs and better advise students on their career path.</td>
      <td>KU staff with a @ku.th email can register and view job postings without the ability to apply.</td>
    </tr>
    <tr>
      <td>US6</td>
      <td>As a KU student/alumnus, I want to register and create a profile so that the Company I apply for knows who I am.</td>
      <td>Student/Alumnus can register using Google OAuth2 with a @ku.th email and input additional profile details.</td>
    </tr>
    <tr>
      <td>US7</td>
      <td>As a KU student/alumnus, I want to be notified of application status changes, so that I am aware of the outcome of my applications.</td>
      <td>Student/Alumnus receives an email notification when their application status is updated by the company (approved, rejected).</td>
    </tr>
    <tr>
      <td>US8</td>
      <td>As a KU student/alumnus, I want to filter job listings by criteria such as type, location, and/or experience level so I can find jobs that fit me.</td>
      <td>Search results can be filtered by job type (Full-time, Part-time, Internship), location (Onsite, Work from Home, Hybrid), and experience level.</td>
    </tr>
    <tr>
      <td>US9</td>
      <td>As a system admin, I want to verify student and staff accounts, so that I can ensure only authorized users with correct information can access the platform's features.</td>
      <td>System admin can view a list of newly registered users and approve or reject their accounts after reviewing their details.</td>
    </tr>
    <tr>
      <td>US10</td>
      <td>As a system admin, I want to review and approve new job postings, so that I can ensure the quality and relevance of the jobs displayed on the platform.</td>
      <td>System admin can approve or disapprove a job posting, and the status is updated on the platform.</td>
    </tr>
    <tr>
       <td>US11</td>
       <td> As a Company HR representative, I want to be notified when a new application is submitted, so I am aware of a new candidate </td>
       <td> Company will get email notification via email linked to the company account when a new application is submitted by a talented </td>
  </tbody>
</table>


## 4. Basic Domain Model
- **Users**: Companies, KU Students/Alumni, Admins.
- **Jobs**: Job postings including details like title, description, and company branding.
- **Applications**: Submissions by students, including their transcripts and contact information.

## 5. Design Diagram
### Domain Design Diagram
![Domain Design Diagram](./figures/domain-design-diagram.png)
### Use Case Diagram
![Use Case Diagram](./figures/usecase-diagram.png)

## 6. Estimated Timeline and Pricing
- **Phase 1**: Understanding Needs & Designing the Website (2 weeks) - ฿200,000
  - Determine and understand each side's goals.
  - Plan the site structure and user journey.
  - Create visual mockups showing exactly how key pages will look.
- **Phase 2**: Development of Core Features (8 weeks) - ฿600,000
  - Develop the main pages and integrate essential features for the website, such as job posting, search, filtering, and applications.
  - Make the site work smoothly on computers, tablets, and smartphones.
  - Connect the system to email notifications and admin approval tools.
- **Phase 3**: Testing and Deployment (2 weeks) - ฿200,000
  - Test every feature to ensure it works correctly.
  - Apply strong security measures to prevent spam and malicious activity.
  - Launch the site and provide a training guide.
- **Total Estimated Cost**: ฿1,000,000
- **Total Estimated Timeline**: 12 weeks.


## 7.Framework
- Frontend: Vite + Nuxt
- Backend: Gin + Golang
- Database System: PostgreSQL