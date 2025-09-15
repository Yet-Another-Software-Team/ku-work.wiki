# API Documentation
Collection of Implemented API for easier team collaboration

<table><thead>
  <tr>
    <th>Date</th>
    <th>Category</th>
    <th>Request Path</th>
    <th>Request Type</th>
    <th>Request Body</th>
    <th>Description</th>
    <th>Notes</th>
    <th>PR</th>
  </tr></thead>
<tbody>
  <tr>
    <td>21/08/2025</td>
    <td>Auth</td>
    <td>/register</td>
    <td>POST</td>
    <td>{ username: string, password: string }</td>
    <td>Register User via Username and Password</td>
    <td></td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/4"> PR-4 </a></td>
  </tr>
  <tr>
    <td>21/08/2025</td>
    <td>Auth</td>
    <td>/login</td>
    <td>POST</td>
    <td>{ username: string, password: string }</td>
    <td>Login User via Username and Password</td>
    <td></td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/4"> PR-4 </a></td>
  </tr>
  <tr>
    <td>21/08/2025</td>
    <td>Auth</td>
    <td>/google/login</td>
    <td>POST</td>
    <td>{ code: string}</td>
    <td>Login User via Google OAuth Authentication Code</td>
    <td></td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/4"> PR-4 </a></td>
  </tr>
  <tr>
    <td>21/08/2025</td>
    <td>Auth</td>
    <td>/refresh</td>
    <td>POST</td>
    <td></td>
    <td>Refresh User Token</td>
    <td>Required: credentials cookies </td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/4"> PR-4 </a></td>
  </tr>
  <tr>
    <td>21/08/2025</td>
    <td>Auth</td>
    <td>/logout</td>
    <td>POST</td>
    <td></td>
    <td>Logout User and remove saved refresh token</td>
    <td>Required: credentials cookies</td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/4"> PR-4 </a></td>
  </tr>
  <tr>
    <td>09/09/2025</td>
    <td>Auth</td>
    <td>/company/register</td>
    <td>POST</td>
    <td>As form/multi-part<br><br>{<br>&emsp;username: string[0..256],<br>&emsp;password: string[min=8],<br>&emsp;email: string[0..100],<br>&emsp;phone: string[0..20],<br>&emsp;address: string[0..200],<br>&emsp;city: string[0..100],<br>&emsp;country: string[0..100],<br>&emsp;photo: File,<br>&emsp;banner: File<br>}</td>
    <td>Register Company Account with Profile Information</td>
    <td>Photo and Banner must be image files (JPG, JPEG, PNG, WEBP). Max size: 5MB, Max dimensions: 4096x4096</td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/23"> PR-23 </a></td>
  </tr>
  <tr>
    <td>09/09/2025</td>
    <td>Auth</td>
    <td>/company/login</td>
    <td>POST</td>
    <td>{ username: string, password: string }</td>
    <td>Login Company User via Username and Password</td>
    <td></td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/23"> PR-23 </a></td>
  </tr>
  <tr>
    <td>09/09/2025</td>
    <td>Auth</td>
    <td>/admin/login</td>
    <td>POST</td>
    <td>{ username: string, password: string }</td>
    <td>Login Admin User via Username and Password</td>
    <td>Only users with admin privileges can use this endpoint</td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/23"> PR-23 </a></td>
  </tr>
  <tr>
    <td>21/08/2025</td>
    <td>Mock</td>
    <td>/protected</td>
    <td>GET</td>
    <td></td>
    <td>Mock Protected Route</td>
    <td>Required: Authorization Headers</td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/4"> PR-4 </a></td>
  </tr>  
  <tr>
    <td>22/08/2025</td>
    <td>Mock</td>
    <td>/admin</td>
    <td>GET</td>
    <td></td>
    <td>Mock Admin Protected Route</td>
    <td>Required: Authorization Headers</td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/4"> PR-4 </a></td>
  </tr>
  <tr>
    <td>21/08/2025</td>
    <td>Job</td>
    <td>/job</td>
    <td>POST</td>
    <td>{<br>&emsp;name: string[0..128],<br>&emsp;position: string[0..128], <br>&emsp;duration: string[0..128], <br>&emsp;description: string[0..16384], <br>&emsp;location: string[0..128], <br>&emsp;jobtype: string('fulltime', 'parttime', 'contract', 'casual', 'internship'), <br>&emsp;experience: string('newgrad','junior','senior','manager','internship'), <br>&emsp;minsalary: uint, <br>&emsp;maxsalary: uint<br>}</td>
    <td>Create New Job Posting</td>
    <td>Required: Authorization Headers (Admin only)</td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/3"> PR-3 </a></td>
  </tr>
  <tr>
    <td>23/08/2025</td>
    <td>Job</td>
    <td>/job</td>
    <td>GET</td>
    <td>{<br>&emsp;limit: uint[0..=128],<br>&emsp;offset: uint[0..=128],<br>&emsp;location: string[0..128],<br>&emsp;keyword: string[0..256],<br>&emsp;jobtype: [0..5]string[0..32],<br>&emsp;experience: [0..5]string[0..32],<br>&emsp;minsalary: uint,<br>&emsp;maxsalary: uint<br>}</td>
    <td>Returns a list of jobs from the specified query<br><br>Example:<br>{<br>&emsp;"jobs": [<br>&emsp;&emsp;{<br>&emsp;&emsp;&emsp;"id": 1,<br>&emsp;&emsp;&emsp;"createdAt": "2025-08-23T18:17:51.746604+07:00",<br>&emsp;&emsp;&emsp;"name": "IT",<br>&emsp;&emsp;&emsp;"companyId": "2d7f403e-8831-4805-a15b-65d48f6db46e",<br>&emsp;&emsp;&emsp;"position": "it",<br>&emsp;&emsp;&emsp;"duration": "forever",<br>&emsp;&emsp;&emsp;"description": "it position",<br>&emsp;&emsp;&emsp;"location": "thailand",<br>&emsp;&emsp;&emsp;"jobType": "casual",<br>&emsp;&emsp;&emsp;"experienceType": "newgrad",<br>&emsp;&emsp;&emsp;"minSalary": 1,<br>&emsp;&emsp;&emsp;"maxSalary": 1,<br>&emsp;&emsp;&emsp;"approved": false<br>&emsp;&emsp;}<br>&emsp;]<br>}<br></td>
    <td></td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/8"> PR-8 </a></td>
  </tr>
  <tr>
    <td>23/08/2025</td>
    <td>Job</td>
    <td>/job</td>
    <td>PATCH</td>
    <td>{<br>&emsp;"name": ?string[0..128],<br>&emsp;"id": uint,<br>&emsp;"position": ?string[0..128],<br>&emsp;"duration": ?string[0..128],<br>&emsp;"description": ?string[0..16384],<br>&emsp;"location": ?string[0..128],<br>&emsp;"jobtype": ?string('fulltime', 'parttime', 'contract', 'casual', 'internship'),<br>&emsp;"experience": ?string('newgrad', 'junior', 'senior', 'manager', 'internship'),<br>&emsp;"minsalary": uint,<br>&emsp;"maxsalary": uint,<br>&emsp;"open": boolean<br>}<br></td>
    <td>Create edit a job<br><br>On success:<br>{"message": "job updated successfully"}</td>
    <td>Required: Authorization Headers</td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/19"> PR-19 </a></td>
  </tr>
  <tr>
    <td>24/08/2025</td>
    <td>Student</td>
    <td>/students/register</td>
    <td>POST</td>
    <td>As form/multi-part<br><br>{<br>&emsp;phone: ?string[0..20],<br>&emsp;birthDate: ?string[0..27], // In RFC3339 format<br>&emsp;aboutMe: ?string[0..16384],<br>&emsp;github: ?string[0..256],<br>&emsp;linkedIn: ?string[0..256],<br>&emsp;studentId: string[10],<br>&emsp;major: string('Software and Knowledge Engineering', 'Computer Engineering'),<br>&emsp;studentStatus: string('Graduated', 'Current Student'),<br>&emsp;photo: File,<br>&emsp;statusPhoto File<br>}</td>
    <td>Creates a student instance.<br><br>On success:<br>{"message": "ok"}<br><br>On failure:<br>{"error": "[Error message]"}</td>
    <td>Required: Authorization Headers</td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/9"> PR-9 </a></td>
  </tr>
  <tr>
    <td>24/08/2025</td>
    <td>Student</td>
    <td>/students</td>
    <td>GET</td>
    <td>?id=[UserID]</td>
    <td>Gets student profile data.<br><br>On success:<br>{<br>&emsp;"profile": {<br>&emsp;&emsp;"id": "[UserID]",<br>&emsp;&emsp;"approved": false,<br>&emsp;&emsp;"created": "[Created Date]",<br>&emsp;&emsp;"phone": "[phone number]",<br>&emsp;&emsp;"photo": "/files/student_photo/[UserID]",<br>&emsp;&emsp;"birthDate": "[Birth Date]",<br>&emsp;&emsp;"aboutMe": ";)",<br>&emsp;&emsp;"github": "https://github.com/",<br>&emsp;&emsp;"linkedIn": "https://linkedin.com/",<br>&emsp;&emsp;"studentId": "6610293848",<br>&emsp;&emsp;"major": "Software and Knowledge Engineering",<br>&emsp;&emsp;"status": "Graduated",<br>&emsp;&emsp;"statusFile": "/files/status_photo/[UserID]"<br>&emsp;}<br>}<br><br><br>On failure:<br>{"error": "[Error message]"}</td>
    <td>Required: Authorization Headers</td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/10"> PR-10 </a></td>
  </tr>
  <tr>
    <td>24/08/2025</td>
    <td>Student</td>
    <td>/students</td>
    <td>PATCH</td>
    <td>As form/multi-part<br><br>{<br>&emsp;phone: ?string[0..20],<br>&emsp;birthDate: ?string[0..27], // In RFC3339 format<br>&emsp;aboutMe: ?string[0..16384],<br>&emsp;github: ?string[0..256],<br>&emsp;linkedIn: ?string[0..256],<br>&emsp;studentStatus: string('Graduated', 'Current Student'),<br>&emsp;photo: File}</td>
    <td>Gets student profile data.<br><br>On success:<br>{<br>&emsp;"profile": {<br>&emsp;&emsp;"id": "[UserID]",<br>&emsp;&emsp;"approved": false,<br>&emsp;&emsp;"created": "[Created Date]",<br>&emsp;&emsp;"phone": "[phone number]",<br>&emsp;&emsp;"photo": "/files/student_photo/[UserID]",<br>&emsp;&emsp;"birthDate": "[Birth Date]",<br>&emsp;&emsp;"aboutMe": ";)",<br>&emsp;&emsp;"github": "https://github.com/",<br>&emsp;&emsp;"linkedIn": "https://linkedin.com/",<br>&emsp;&emsp;"studentId": "6610293848",<br>&emsp;&emsp;"major": "Software and Knowledge Engineering",<br>&emsp;&emsp;"status": "Graduated",<br>&emsp;&emsp;"statusFile": "/files/status_photo/[UserID]"<br>&emsp;}<br>}<br><br><br>On failure:<br>{"error": "[Error message]"}</td>
    <td>Required: Authorization Headers</td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/10"> PR-10 </a></td>
  </tr>
  <tr>
    <td>24/08/2025</td>
    <td>Student</td>
    <td>/students/approve</td>
    <td>POST</td>
    <td>{<br>&emsp;id: string[0..128]<br>}</td>
    <td>Gets student profile data.<br><br>On success:<br>{"message": "ok"}<br><br><br>On failure:<br>{"error": "[Error message]"}</td>
    <td>Required: Authorization Headers (Admin only)</td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/11"> PR-11 </a></td>
  </tr>
  <tr>
    <td>09/09/2025</td>
    <td>File</td>
    <td>/files/:fileID</td>
    <td>GET</td>
    <td></td>
    <td>Serves uploaded files by file ID<br><br>Returns the file with appropriate Content-Type header</td>
    <td>Supports images (JPG, JPEG, PNG, WEBP) and documents (PDF, DOC, DOCX). Includes path traversal protection.</td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/23"> PR-23 </a></td>
  </tr>
  <tr>
    <td>15/09/2025</td>
    <td>Company</td>
    <td>/company</td>
    <td>PATCH</td>
    <td>As form/multi-part:<br>{<br>&emsp;phone: ?string[0..20],<br>&emsp;address: ?string[0..512], <br>&emsp;city: ?string[0..128], <br>&emsp;country: ?string[0..128], <br>&emsp;photo: File, <br>&emsp;banner: File<br>}</td>
    <td>Edit Company Profile</td>
    <td>Required: Authorization Headers</td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/26"> PR-26 </a></td>
  </tr>
  <tr>
    <td>15/09/2025</td>
    <td>Company</td>
    <td>/company</td>
    <td>GET</td>
    <td>{<br>&emsp;id: string[0..64]<br>}</td>
    <td>Get Company Profile</td>
    <td></td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/26"> PR-26 </a></td>
  </tr>
</tbody></table>