# Vision and Scope Document

## 1. Problem Statement

### 1.1 Background
This project aims to create a centralized job board website that facilitates job postings from companies specifically for Kasetsart University (KU) students, particularly in the software and computer engineering fields. Currently, the connection between companies and students is fragmented, limiting students' access to internship and job opportunities. This platform will streamline the job application process and enhance visibility for companies seeking to tap into KU talent.

### 1.2 Stakeholders and Their Needs

| Stakeholder   | Major Interests                                     | Value                                              |
|---------------|-----------------------------------------------------|----------------------------------------------------|
| Companies     | Access to KU talent, streamline application process | Ability to post jobs, manage applications, and hire talent quickly |
| KU Students   | Find relevant job and internship opportunities      | Centralized access to job postings and easy application process    |
| KU Staff      | Look into job posted by companies                   | Ability to evaluate current job market                             |
| Admins        | Maintain quality and relevance of job postings      | Control over job posts, user verification, and spam prevention     |

### 1.3 Users
- **Companies**: Looking to post job openings and internships.
- **KU Students**: Specifically software and computer engineering students who want to find job opportunities.
- **KU Staff**: Exploring the job posted by companies and assessing the needs of job market.
- **Admins**: Manage the platform, ensuring that only appropriate job postings are visible.

### 1.4 Existing Solutions and Opportunity
Current job boards like JobsDB do not filter opportunities specifically for KU students, leading to missed connections. This platform provides an opportunity to create a tailored job board that meets the specific needs of KU students, while also allowing companies to target their job postings effectively.

## 2. Vision of the Solution

### 2.1 Vision Statement
To create a user-friendly job board specifically for KU students that connects them with internship and job opportunities, while providing companies with a streamlined process for posting jobs and managing applications.

### 2.2 Major Features
- Job posting and post management for companies.
- Job searching and filtering(Type, Location, Experience Level).
- Dashboard for companies' HR to manage applications for jobs posted on the site.
- Email notification for new applications (companies).
- Company branding and Job post customization (Logo and Job banner).
- Account verification process for students and University Staff.
- Admin dashboard for account verification and managing job posts.
- Student job application with essential document attachment.
- Student profile (stored essential data including Name, Picture, Occupation, Contacts, Social Account(i.e., LinkedIn, GitHub))
- Email notification for students for application status update (reject/approve)
- University Staff Account (with @ku.th Gmail) with minimal profile details
- Google OAuth2 to register Student and University Staff (requires manual data input to fully register)

### 2.3 Features That Will Not Be Developed
- Chat functionality between students and companies.
- Custom application forms beyond standard submission.
- Verification for companies posting jobs.

### 2.4 Assumptions and Risks
- Assumption: All companies will be willing to post jobs without verification.
- Risk: Potential for spam and inappropriate job postings if not adequately filtered by admins.

## 3. User Stories

| ID  | User Story                                                                  
      | Acceptance Criteria                                               |
|-----|-----------------------------------------------------------------------------|-------------------------------------------------------------------|
|US1  | As a company HR representative, I want to post and manage job openings easily, so that I can attract and receive applications from KU students. 
      | Job is posted and visible after admin approval. HR can edit and remove their job posts. |
|US2  | As a KU student, I want to search and apply for job and internship opportunities so that I can secure a position that fits my career goals.
      | Student can apply to job posts with the required documents and receive status update notifications. |
|US3  | As a company HR representative, I want to view and manage applications for my job posting so that I can track and/or contact each candidate.
      | HR can access a dashboard showing applications for their jobs and can update the application status (approve/reject). |
|US4 | As a company HR representative, I want to see the essential details of student applicants, so that I can make informed decisions. 
      | HR can view the applied student's profile, attached documents (i.e., Resume, Transcript), and contact information from their application dashboard. |
|US5  | As a KU staff member, I want to browse available job postings, so that I can assess current industry needs and better advise students on their career path.
      | KU staff with a @ku.th email can register and view job postings without the ability to apply. |
|US6 | As a KU student, I want to register and create a profile so that the Company I apply for knows who I am. 
      | Student can register using Google OAuth2 with a @ku.th email and input additional profile details. |
|US7 | As a KU student, I want to be notified of application status changes, so that I am aware of the outcome of my applications. 
      | Student receives an email notification when their application status is updated by the company (approved, rejected). |
|US8 | As a KU student, I want to filter job listing by criteria such as type, location, and/or experience level so I can find jobs that are fit to me.|
      | Search results can be filtered by job type(Full-time, Part-time, Internship), location (Onsite, Work from Home, Hybrid), and experience level | 
|US9| As a system admin, I want to verify student and staff accounts, so that I can ensure only authorized users with correct information can access the platform's features. |
      | System admin can view list of newly registered users and approve or reject their accounts after reviewing their details. |
|US10  | As a system admin, I want to review and approve new job postings, so that I can ensure the quality and relevance of the jobs displayed on the platform.
      | System admin can approve or disapprove a job posting, and the status is updated on the platform. |

## 4. Basic Domain Model
- **Users**: Companies, KU Students, Admins
- **Jobs**: Job postings including details like title, description, and company branding.
- **Applications**: Submissions by students, including their transcripts and contact information.

## 5. Estimated Timeline and Pricing
- **Phase 1**: Requirements Gathering and Design (0.5 month) - ฿200,000
- **Phase 2**: Development of Core Features (2 months) - ฿600,000
- **Phase 3**: Testing and Deployment (0.5 month) - ฿200,000
- **Total Estimated Cost**: ฿1,000,000
- **Total Estimated Timeline**: 3 months.