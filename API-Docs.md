# **API Documentation**

Collection of Implemented API for easier team collaboration

## Auth

### `POST /register`

- **Date:** 21/08/2025  
- **Description:** Register User via Username and Password.  
- **Request Body:**
```  
  {  
    "username": "string",  
    "password": "string"  
  }
```

- **Notes:** None  
- **PR:** [PR-4](https://github.com/Yet-Another-Software-Team/ku-work/pull/4)

### `POST /login`

- **Date:** 21/08/2025  
- **Description:** Login User via Username and Password.  
- **Request Body:**
```  
  {  
    "username": "string",  
    "password": "string"  
  }
```
- **Notes:** None  
- **PR:** [PR-4](https://github.com/Yet-Another-Software-Team/ku-work/pull/4)

### `POST /google/login`

- **Date:** 21/08/2025  
- **Description:** Login User via Google OAuth Authentication Code.  
- **Request Body:**  
```
  {  
    "code": "string"  
  }
```

- **Notes:** None  
- **PR:** [PR-4](https://github.com/Yet-Another-Software-Team/ku-work/pull/4)

### `POST /refresh`

- **Date:** 21/08/2025  
- **Description:** Refresh User Token.  
- **Request Body:** None  
- **Notes:** Required: credentials cookies  
- **PR:** [PR-4](https://github.com/Yet-Another-Software-Team/ku-work/pull/4)

### `POST /logout`

- **Date:** 21/08/2025  
- **Description:** Logout User and remove saved refresh token.  
- **Request Body:** None  
- **Notes:** Required: credentials cookies  
- **PR:** [PR-4](https://github.com/Yet-Another-Software-Team/ku-work/pull/4)

### `POST /company/register`

- **Date:** 09/09/2025  
- **Description:** Register Company Account with Profile Information.  
- **Request Body:** As form/multi-part  
```  
  {  
    "username": "string[0..256]",  
    "password": "string[min=8]",  
    "email": "string[0..100]",  
    "phone": "string[0..20]",  
    "address": "string[0..200]",  
    "city": "string[0..100]",  
    "country": "string[0..100]",  
    "photo": "File",  
    "banner": "File"  
  }
```
- **Notes:** Photo and Banner must be image files (JPG, JPEG, PNG, WEBP). Max size: 5MB, Max dimensions: 4096x4096  
- **PR:** [PR-23](https://github.com/Yet-Another-Software-Team/ku-work/pull/23)

### `POST /company/login`

- **Date:** 09/09/2025  
- **Description:** Login Company User via Username and Password.  
- **Request Body:**
```  
  {  
    "username": "string",  
    "password": "string"  
  }
```

- **Notes:** None  
- **PR:** [PR-23](https://github.com/Yet-Another-Software-Team/ku-work/pull/23)

### `POST /admin/login`

- **Date:** 09/09/2025  
- **Description:** Login Admin User via Username and Password.  
- **Request Body:**  
```  
{  
    "username": "string",  
    "password": "string"  
}
```

- **Notes:** Only users with admin privileges can use this endpoint.  
- **PR:** [PR-23](https://github.com/Yet-Another-Software-Team/ku-work/pull/23)

## **Mock**

### `GET /protected`

- **Date:** 21/08/2025  
- **Description:** Mock Protected Route.  
- **Request Body:** None  
- **Notes:** Required: Authorization Headers  
- **PR:** [PR-4](https://github.com/Yet-Another-Software-Team/ku-work/pull/4)

### `GET /admin`

- **Date:** 22/08/2025  
- **Description:** Mock Admin Protected Route.  
- **Request Body:** None  
- **Notes:** Required: Authorization Headers  
- **PR:** [PR-4](https://github.com/Yet-Another-Software-Team/ku-work/pull/4)

## **Job**

### `POST /job`

- **Date:** 21/08/2025  
- **Description:** Create New Job Posting.  
- **Request Body:**  
```  
  {  
    "name": "string[0..128]",  
    "position": "string[0..128]",  
    "duration": "string[0..128]",  
    "description": "string[0..16384]",  
    "location": "string[0..128]",  
    "jobtype": "string('fulltime', 'parttime', 'contract', 'casual', 'internship')",  
    "experience": "string('newgrad','junior','senior','manager','internship')",  
    "minsalary": "uint",  
    "maxsalary": "unit"  
  }
```

- **Notes:** Required: Authorization Headers (Admin only)  
- **PR:** [PR-3](https://github.com/Yet-Another-Software-Team/ku-work/pull/3)

### `GET /job`

- **Date:** 23/08/2025  
- **Description:** Returns a list of jobs from the specified query.  
- **Query Parameters:**
    - limit: uint[0..=128],  
    - offset: uint[0..=128]  
    - location: string[0..128]  
    - keyword: string[0..256]  
    - jobtype: [0..5]string[0..32]  
    - experience: [0..5]string[0..32]  
    - minsalary: uint
    - maxsalary: uint

- **Example Response:**
```  
  {  
    "jobs": [  
      {  
        "id": 1,  
        "createdAt": "2025-08-23T18:17:51.746604+07:00",  
        "name": "IT",  
        "companyId": "2d7f403e-8831-4805-a15b-65d48f6db46e",  
        "position": "it",  
        "duration": "forever",  
        "description": "it position",  
        "location": "thailand",  
        "jobType": "casual",  
        "experienceType": "newgrad",  
        "minSalary": 1,  
        "maxSalary": 1,  
        "approved": false  
      }  
    ]  
  }
```

* **Notes:** None  
* **PR:** [PR-8](https://github.com/Yet-Another-Software-Team/ku-work/pull/8)

### `PATCH /job`

- **Date:** 23/08/2025  
- **Description:** Edit a job.  
- **Request Body:**  
```
  {  
    "id": "uint",  
    "name": "?string[0..128]",  
    "position": "?string[0..128]",  
    "duration": "?string[0..128]",  
    "description": "?string[0..16384]",  
    "location": "?string[0..128]",  
    "jobtype": "?string('fulltime', 'parttime', 'contract', 'casual', 'internship')",  
    "experience": "?string('newgrad', 'junior', 'senior', 'manager', 'internship')",  
    "minsalary": "?uint",  
    "maxsalary": "?uint",  
    "open": "?boolean"  
  }
```

* **Success Response:** {"message": "job updated successfully"}  
* **Notes:** Required: Authorization Headers  
* **PR:** [PR-19](https://github.com/Yet-Another-Software-Team/ku-work/pull/19)

## **Student**

### `POST /students/register`

- **Date:** 24/08/2025  
- **Description:** Creates a student instance.  
- **Request Body:** As form/multi-part  
```
  {  
    "phone": "?string[0..20]",  
    "birthDate": "?string[0..27]", // In RFC3339 format  
    "aboutMe": "?string[0..16384]",  
    "github": "?string[0..256]",  
    "linkedIn": "?string[0..256]",  
    "studentId": "string[10]",  
    "major": "string('Software and Knowledge Engineering', 'Computer Engineering')",  
    "studentStatus": "string('Graduated', 'Current Student')",  
    "photo": "File",  
    "statusPhoto": "File"  
  }
```

- **Success Response:** {"message": "ok"}  
- **Failure Response:** {"error": "[Error message]"}  
- **Notes:** Required: Authorization Headers  
- **PR:** [PR-9](https://github.com/Yet-Another-Software-Team/ku-work/pull/9)

### `GET /students`

- **Date:** 24/08/2025  
- **Description:** Gets student profile data.  
- **Query Parameters:** 
  - id: [UserID]  
- **Success Response:**
```  
  {  
    "profile": {  
      "id": "[UserID]",  
      "approved": false,  
      "created": "[Created Date]",  
      "phone": "[phone number]",  
      "photo": "[imageID]",  
      "birthDate": "[Birth Date]",  
      "aboutMe": ";)",  
      "github": "https://github.com/",  
      "linkedIn": "https://linkedin.com/"  
      "studentId": "6610293848",  
      "major": "Software and Knowledge Engineering",  
      "status": "Graduated",  
      "statusFile": "[imageID]"  
    }  
  }
```

- **Failure Response:** `{"error": "[Error message]"}`
- **Notes:** Required: Authorization Headers  
- **PR:** [PR-10](https://github.com/Yet-Another-Software-Team/ku-work/pull/10)

### `PATCH /students`

- **Date:** 24/08/2025  
- **Description:** Edits student profile data.  
- **Request Body:** As form/multi-part  
```
  {  
      "phone": "?string[0..20]",  
      "birthDate": "?string[0..27]", // In RFC3339 format  
      "aboutMe": "?string[0..16384]",  
      "github": "?string[0..256]",  
      "linkedIn": "?string[0..256]",  
      "studentStatus": "?string('Graduated', 'Current Student')",  
      "photo": "File"  
  }
```
- **Success Response:** (Returns the updated profile object, same as GET)  
- **Failure Response:** {"error": "[Error message]"}  
- **Notes:** Required: Authorization Headers  
- **PR:** [PR-10](https://github.com/Yet-Another-Software-Team/ku-work/pull/10)

### `POST /students/approve`

- **Date:** 24/08/2025  
- **Description:** Approves a student's profile.  
- **Request Body:**  
```
  {  
    "id": "string[0..128]"  
  }
```

- **Success Response:** {"message": "ok"}  
- **Failure Response:** {"error": "[Error message]"}  
- **Notes:** Required: Authorization Headers (Admin only)  
- **PR:** [PR-11](https://github.com/Yet-Another-Software-Team/ku-work/pull/11)

## **File**

### `GET /files/:fileID`

- **Date:** 09/09/2025  
- **Description:** Serves uploaded files by file ID. Returns the file with the appropriate Content-Type header.  
- **Request Body:** None  
- **Notes:** Supports images (JPG, JPEG, PNG, WEBP) and documents (PDF, DOC, DOCX). Includes path traversal protection.  
- **PR:** [PR-23](https://github.com/Yet-Another-Software-Team/ku-work/pull/23)

## **Company**

### `PATCH /company`

- **Date:** 15/09/2025  
- **Description:** Edit Company Profile.  
- **Request Body:** As form/multi-part
```  
  {  
    "phone": "?string[0..20]",  
    "address": "?string[0..512]",  
    "city": "?string[0..128]",  
    "country": "?string[0..128]",  
    "photo": "File",  
    "banner": "File"  
  }
```

- **Notes:** Required: Authorization Headers  
- **PR:** [PR-26](https://github.com/Yet-Another-Software-Team/ku-work/pull/26)

### `GET /company`

- **Date:** 15/09/2025  
- **Description:** Get Company Profile.  
- **Query Parameters:** 
  - id: string[0..64]  
- **Notes:** None  
- **PR:** [PR-26](https://github.com/Yet-Another-Software-Team/ku-work/pull/26)