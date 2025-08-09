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

### 1.3 Users or Customers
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

| ID  | User Story                                                                  | Acceptance Criteria                                               |
|-----|-----------------------------------------------------------------------------|-------------------------------------------------------------------|
| US1 | As a company, I want to post job openings so that KU students can apply.   | Job is posted and visible to students after admin approval.        |
| US2 | As a KU student, I want to apply for jobs so that I can find internships.  | Application submitted successfully, and confirmation received.     |
| US3 | As an admin, I want to approve job postings so that only relevant jobs are shown. | Admin can approve or disapprove job postings.               |
| US4 | As an HR, I want to manage applications so that I can track candidates easily. | Applications appear in the HR dashboard with notifications.    |
| US5 | As a KU Staff, I want to see the current job trends to see actual needs in the industry. | Allow KU Staff to register and explore the job post. |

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