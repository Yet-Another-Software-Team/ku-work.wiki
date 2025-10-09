# **API Documentation**
## This Documentation is Outdated, Since [Swagger Implementation](https://github.com/Yet-Another-Software-Team/ku-work/pull/43). DO not use this documentation for reference.

Collection of Implemented APIs and their usage.

## Auth

### **POST** `/admin/login`

Used to login an admin user via username and password. 

**Request**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "username": string,
  "password": string
}
```
**Data example**
```json
{
  "username": "admin",
  "password": "1234"
}
```
**On Success**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "token": string,
  "username": string,
  "isStudent": boolean,
  "isCompany": boolean
}
```
**On Error**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "error": string
}
```
**Notes:**
 - On success, the refresh token will be put in cookie `refresh_token`.
 - On success, `isStudent` will always be `false`.
 - On success, `isCompany` will always be `false`.

**History:**
 - [09/09/2025] - Added in [PR-23](https://github.com/Yet-Another-Software-Team/ku-work/pull/23)


### **POST** `/company/register`

Used to register a company account with specified profile information.

**Request**  
**Content Type:** `form/multi-part`  
**Data constraints:**
```ts  
{  
  "username": string[0..256],
  "password": string[8..],
  "email":    string[0..100],
  "website":  string[0..100],
  "phone":    string[0..20],
  "address":  string[0..200],
  "city":     string[0..100],
  "country":  string[0..100],
  "photo":    File,
  "banner":   File,
  "about"     string[0..16384],
  "site":     string[0..100]
}
```
**Data example**
```js
const formData = new FormData();
formData.append("username", "Hartmann LLC");
formData.append("password", "rS1|Ke#R");
formData.append("email", "gtruggian4@nymag.com");
formData.append("website", "https://example.com");
formData.append("phone", "9499336375");
formData.append("address", "3910 Scofield Pass");
formData.append("city", "Bangkok");
formData.append("country", "Thailand");
formData.append("photo", photoFileInput.value);
formData.append("banner", bannerFileInput.value);
formData.append("about", "We do mining operations");
formData.append("site", "https://hartmannllc.co.th");
```
**On Success**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "token": string,
  "username": string,
  "isStudent": boolean,
  "isCompany": boolean
}
```
**On Error**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "error": string
}
```
**Notes:**
 - Photo and Banner must be image files (JPG, JPEG, PNG, WEBP). Max size: 5MB, Max dimensions: 4096x4096  
 - On success, the refresh token will be put in cookie `refresh_token`.
 - On success, `isStudent` will always be `false`.
 - On success, `isCompany` will always be `true`.

**History:**
 - [09/09/2025] - Added in [PR-23](https://github.com/Yet-Another-Software-Team/ku-work/pull/23)
 - [1/10/2025] - Added about and site in [PR-38](https://github.com/Yet-Another-Software-Team/ku-work/pull/38)

### **POST** `/company/login`

Used to login a company user via username and password. 

**Request**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "username": string,
  "password": string
}
```
**Data example**
```json
{
  "username": "Hartmann LLC",
  "password": "1234"
}
```
**On Success**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "token": string,
  "username": string,
  "isStudent": boolean,
  "isCompany": boolean
}
```
**On Error**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "error": string
}
```
**Notes:**
 - On success, the refresh token will be put in cookie `refresh_token`.
 - On success, `isStudent` will always be `false`.
 - On success, `isCompany` will always be `true`.

**History:**
 - [09/09/2025] - Added in [PR-23](https://github.com/Yet-Another-Software-Team/ku-work/pull/23)

### **POST** `/google/login`

Used to login via Google OAuth.

**Request**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "code": string
}
```
**Data example**
```json
{
  "code": "XBzatkH+DeKAw6vatp9ZJfw5XrWCbb1CDu2UKY2E7Ow="
}
```
**On Error**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "error": string
}
```
**On Success**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "token":        string,
  "username":     string,
  "isCompany":    boolean,
  "isStudent":    boolean,
  "isRegistered": boolean
}
```
**Notes:**
 - On success, the refresh token will be put in cookie `refresh_token`.
 - On success, `isCompany` will always be `false`.

**History:**
 - [21/08/2025] - Added in [PR-4](https://github.com/Yet-Another-Software-Team/ku-work/pull/4)

### **POST** `/refresh`

Used to refresh the tokens with a refresh token.

**On Error**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "error": string
}
```
**On Success**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "token":         string,
  "username":      string,
  "isStudent":     boolean,
  "isCompany":     boolean,
}
```
**Notes:**
 - A valid refresh token must be present in a cookie called `refresh_token`.
 - On success, a new refresh token will be put in cookie `refresh_token`.

**History:**
 - [21/08/2025] - Added in [PR-4](https://github.com/Yet-Another-Software-Team/ku-work/pull/4)

### **POST** `/logout`

Used to logout and invalidate a refresh token.

**On Error**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "error": string
}
```
**On Success**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "message": string,
}
```
**Notes:**
 - A valid refresh token must be present in a cookie called `refresh_token`.
 - On success, the refresh token specified in cookie `refresh_token` is invalidated.
 - On success, the cookie `refresh_token` is removed.
 - On success, the message will always be `Logged out successfully`

**History:**
 - [21/08/2025] - Added in [PR-4](https://github.com/Yet-Another-Software-Team/ku-work/pull/4)

## Files

### **GET** `/files/:fileID`

Used to retrieve the content of the file specified by fileID in the path.

**On Error**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "error": string
}
```
**On Success**  
**Content-Type:** Depends on file content  
**History:**
 - [09/09/2025] - Added in [PR-23](https://github.com/Yet-Another-Software-Team/ku-work/pull/23)

## Mock

### **[DEPRECATED]** **GET** `/protected` 

Used test authenticated users only endpoints.

**On Error**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "error": string
}
```
**On Success**  
**Content-Type:** `application/json`  
```ts  
{  
  "message": string
}
```
**Notes:**
 - The `Authorization` header must be present in the following format `Bearer [Token]`.
 - On success, the message will always be `Protected route`.

**History:**
 - [21/08/2025] - Added in [PR-4](https://github.com/Yet-Another-Software-Team/ku-work/pull/4)
 - [06/10/2025] - Removed in [PR-40](https://github.com/Yet-Another-Software-Team/ku-work/pull/40)

### **[DEPRECATED]** **GET** `/admin` 

Used test admin-only endpoints.

**On Error**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "error": string
}
```
**On Success**  
**Content-Type:** `application/json`  
```ts  
{  
  "message": string
}
```
**Notes:**
 - The `Authorization` header must be present in the following format `Bearer [Token]`.
 - The user the token corresponds to must be an admin.
 - On success, the message will always be `Admin route`.

**History:**
 - [21/08/2025] - Added in [PR-4](https://github.com/Yet-Another-Software-Team/ku-work/pull/4)
 - [06/10/2025] - Removed in [PR-40](https://github.com/Yet-Another-Software-Team/ku-work/pull/40)

## Student

### **POST** `/students/register`

Used to apply for student account using an existing user account with specified profile information.

**Request**  
**Content Type:** `form/multi-part`  
**Data constraints:**
```ts  
{  
  "phone":         ?string[0..20],
  "birthDate":     ?string[0..27],
  "aboutMe":       ?string[0..16384],
  "github":        ?string[0..256],
  "linkedIn":      ?string[0..256],
  "studentId":     string[10],
  "major":         string('Software and Knowledge Engineering', 'Computer Engineering'),
  "studentStatus": string('Graduated', 'Current Student'),
  "photo":         File,
  "statusPhoto":   File
}
```
**Data example**
```js
const formData = new FormData();
formData.append("phone", "9499336375");
formData.append("birthDate", "2025-09-27T04:39:32Z");
formData.append("aboutMe", "I love C");
formData.append("github", "https://github.com/me");
formData.append("linkedIn", "https://linkedin.com/me");
formData.append("studentId", "6612345678");
formData.append("major", "Software and Knowledge Engineering");
formData.append("studentStatus", "Graduated");
formData.append("photo", photoFileInput.value);
formData.append("banner", bannerFileInput.value);
```
**On Success**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "message": string,
}
```
**On Error**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "error": string
}
```
**Notes:**
 - User must be [authenticated](#get-protected).
 - On success, `message` will always be `ok`.

**History:**
 - [24/08/2025] - Added in [PR-9](https://github.com/Yet-Another-Software-Team/ku-work/pull/9)

### **PATCH** `/students`

Used to edit for student profile information.

**Request**  
**Content Type:** `form/multi-part`  
**Data constraints:**
```ts  
{  
  "phone":         ?string[0..20],
  "birthDate":     ?string[0..27],
  "aboutMe":       ?string[0..16384],
  "github":        ?string[0..256],
  "linkedIn":      ?string[0..256],
  "studentStatus": string('Graduated', 'Current Student'),
  "photo":         File
}
```
**Data example**
```js
const formData = new FormData();
formData.append("phone", "9499336375");
formData.append("birthDate", "2025-09-27T04:39:32Z");
formData.append("aboutMe", "I love C");
formData.append("github", "https://github.com/me");
formData.append("linkedIn", "https://linkedin.com/me");
formData.append("studentStatus", "Graduated");
formData.append("photo", photoFileInput.value);
```
**On Success**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "message": string,
}
```
**On Error**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "error": string
}
```
**Notes:**
 - User must be [authenticated](#get-protected).
 - User must be a student.
 - On success, `message` will always be `ok`.

**History:**
 - [24/08/2025] - Added in [PR-10](https://github.com/Yet-Another-Software-Team/ku-work/pull/10)

### **GET** `/students`

Used to get profile information for a student.

**Request**  
**Content Type:** `application/x-www-form-urlencoded`  
**Data constraints:**
```ts  
{  
  "id": ?string[0..128],
}
```
**Data example**
```js
new URLSearchParams({
  "id": "626f96aa-7397-401a-b419-3fabd4b81445"
});
```
**On Success**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "profile": {
    "id": string,
    "approvalStatus": string,
    "createdAt": string,
    "phone": string,
    "photoId": string,
    "birthDate": string,
    "aboutMe": string,
    "github": string,
    "linkedIn": string,
    "studentId": string,
    "major": string,
    "status": string,
    "statusFileId": string,
    "firstName": string,
    "lastName": string,
    "email": string
  },
}
```
**On Error**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "error": string
}
```
**Notes:**
 - User must be [authenticated](#get-protected).
 - If id is not specified in the request, the returned information will be of the current user.
 - The id, if specified, must be the user id of a student.
 - if the id is not specified, the current user must be a student.

**History:**
 - [24/08/2025] - Added in [PR-10](https://github.com/Yet-Another-Software-Team/ku-work/pull/10)
 - [1/10/2025] - Added first name, last name, and email in [PR-38](https://github.com/Yet-Another-Software-Team/ku-work/pull/38)
 - [5/10/2025] - Approved changed to Approval Status in [PR-36](https://github.com/Yet-Another-Software-Team/ku-work/pull/36)

### **POST** `/students/approve`

Used to approve a student.

**Request**  
**Content Type:** `application/json`  
**Data constraints:**
```ts  
{  
  "id":      string[0..128],
  "approve": boolean,
}
```
**Data example**
```json
{
  "id": "626f96aa-7397-401a-b419-3fabd4b81445"
}
```
**On Success**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "message": string
}
```
**On Error**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "error": string
}
```
**Notes:**
 - Current user must be an [admin](#get-admin).
 - The user id in the request must be of a student user.
 - On success, `message` will always be `ok`.

**History:**
 - [24/08/2025] - Added in [PR-11](https://github.com/Yet-Another-Software-Team/ku-work/pull/11)
 - [5/10/2025] - Added `approve` parameter in [PR-36](https://github.com/Yet-Another-Software-Team/ku-work/pull/36)

## Job

### **GET** `/job`

Used to retrieve jobs.

**Request**  
**Content Type:** `application/x-www-form-urlencoded`  
**Data constraints:**
```ts  
{  
  "limit":          uint[0..=128] = 32,
  "offset":         uint = 0,
  "keyword":        ?string[0..256],
  "jobtype":        ?string[0..32][0..5],
  "experience":     ?string[0..32][0..5],
  "minsalary":      uint = 0,
  "maxsalary":      uint = 2147483647,
  "open":           ?boolean,
  "id":             ?uint,
  "companyId":      ?string[0..64],
  "approvalStatus": string[0..64]
}
```
**Data example**
```js
new URLSearchParams({
  "keyword": "nice"
})
```
**On Success**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "jobs": [
    {
      "id":             uint,
      "createdAt":      string,
      "name":           string,
      "companyId":      string,
      "position":       string,
      "duration":       string,
      "description":    string,
      "location":       string,
      "jobType":        string,
      "experienceType": string,
      "minSalary":      uint,
      "maxSalary":      uint,
      "approvalStatus": string,
      "open":           boolean,
      "companyName"     string,

      // Extra statistics, see notes
      "pending":        int,
      "accepted":       int,
      "rejected":       int
    }
  ]
}
```
**On Error**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "error": string
}
```
**Notes:**
 - If `companyId` is not specified in the request, `open` will be treated as `true`.
 - `companyId` can be specified as `self`, which means `companyId` is set to the current user's id.
 - Unless current user is an admin or `companyId` is set to `self` or the current user id, only returns approved jobs
 - If current user is an admin or `companyId` is set to `self` or the current user id, `approvalStatus` may be specified to filter for specific approval status
 - If user is a company, extra statistics are returned.

**History:**
 - [23/08/2025] - Added in [PR-8](https://github.com/Yet-Another-Software-Team/ku-work/pull/8)
 - [29/09/2025] - Added extra statistics for company in [PR-32](https://github.com/Yet-Another-Software-Team/ku-work/pull/32)
 - [1/10/2025] - Added company name in [PR-38](https://github.com/Yet-Another-Software-Team/ku-work/pull/38)
 - [5/10/2025] - Approved changed to Approval Status, admin or same company can fetch unapproved jobs in [PR-36](https://github.com/Yet-Another-Software-Team/ku-work/pull/36)

### **POST** `/job`

Used to create a job.

**Request**  
**Content Type:** `application/json`  
**Data constraints:**
```ts  
{
  "name":         string[0..128],
  "position":     string[0..128],
  "duration":     string[0..128],
  "description":  string[0..16384],
  "location":     string[0..128],
  "jobtype":      string('fulltime', 'parttime', 'contract', 'casual', 'internship'),
  "experience":   string('newgrad', 'junior', 'senior', 'manager', 'internship'),
  "minsalary":    uint = 0,
  "maxsalary":    uint = 0,
  "open":         boolean = false
}
```
**Data example**
```json
{  
  "name": "IT",  
  "position": "it",  
  "duration": "forever",  
  "description": "it position",  
  "location": "thailand",  
  "jobType": "casual",  
  "experienceType": "newgrad",  
  "minSalary": 1,  
  "maxSalary": 1,  
  "open": false  
}
```
**On Success**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "id": string
}
```
**On Error**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "error": string
}
```
**Notes:**
 - User must be [authenticated](#get-protected).
 - Current user must be a company.

**History:**
 - [21/08/2025] - Added in [PR-3](https://github.com/Yet-Another-Software-Team/ku-work/pull/3)

### **PATCH** `/job`

Used to edit a job.

**Request**  
**Content Type:** `application/json`  
**Data constraints:**
```ts  
{
  "id":           uint,
  "name":         ?string[0..128],
  "position":     ?string[0..128],
  "duration":     ?string[0..128],
  "description":  ?string[0..16384],
  "location":     ?string[0..128],
  "jobtype":      ?string('fulltime', 'parttime', 'contract', 'casual', 'internship'),
  "experience":   ?string('newgrad', 'junior', 'senior', 'manager', 'internship'),
  "minsalary":    ?uint,
  "maxsalary":    ?uint,
  "open":         ?boolean
}
```
**Data example**
```json
{
  "id": 1,
  "name": "IT",  
  "position": "it",  
  "duration": "forever",  
  "description": "it position",  
  "location": "thailand",  
  "jobType": "casual",  
  "experienceType": "newgrad",  
  "minSalary": 1,  
  "maxSalary": 1,  
  "open": false  
}
```
**On Success**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "message": string
}
```
**On Error**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "error": string
}
```
**Notes:**
 - User must be [authenticated](#get-protected).
 - Current user must be the creator of the job whoose job id is the same as the one provided.
 - On success, message will always be `job updated successfully`.

**History:**
 - [23/08/2025] - Added in [PR-19](https://github.com/Yet-Another-Software-Team/ku-work/pull/19)


### **POST** `/job/approve`

Used to approve a job.

**Request**  
**Content Type:** `application/json`  
**Data constraints:**
```ts  
{
  "id":      uint,
  "approve": boolean
}
```
**Data example**
```json
{
  "id": 1
}
```
**On Success**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "message": string
}
```
**On Error**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "error": string
}
```
**Notes:**
 - Current user must be an [admin](#get-admin).
 - On success, message will always be `ok`.

**History:**
 - [23/08/2025] - Added in [PR-19](https://github.com/Yet-Another-Software-Team/ku-work/pull/19)
 - [5/10/2025] - Added `approve` parameter in [PR-36](https://github.com/Yet-Another-Software-Team/ku-work/pull/36)


### **POST** `/job/apply`

Used to apply to a job.

**Request**  
**Content Type:** `form/multi-part`  
**Data constraints:**
```ts  
{
  "id": uint,
  "phone": ?string[0..20],
  "email": ?string[0..128],
  "files": File[0..2]
}
```
**Data example**
```js
const formData = new FormData();
formData.append("id", 1);
formData.append("email", "gtruggian4@nymag.com");
formData.append("phone", "9499336375");
formData.append("files", firstFileInput.value);
formData.append("files", secondFileInput.value);
```
**On Success**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "id": uint
}
```
**On Error**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "error": string
}
```
**Notes:**
 - User must be [authenticated](#get-protected).
 - User must be a student.

**History:**
 - [6/09/2025] - Added in [PR-21](https://github.com/Yet-Another-Software-Team/ku-work/pull/21)

### **GET** `/job/application`

Used to retrieve job applications.

**Request**  
**Content Type:** `application/x-www-form-urlencoded`  
**Data constraints:**
```ts  
{  
  "limit":  uint[0..=64] = 0,
  "offset": uint = 0,
  "jobId":  ?uint,
  "id":     ?uint
}
```
**Data example**
```js
new URLSearchParams({
  "limit": 64
})
```
**On Success**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
[
  {
    "id":        uint,
    "createdAt": string,
    "jobId":     uint,
    "userId":    string,
    "phone":     string,
    "email":     string,
    "status":    string,
    "username":  string,
    "files":    [
      "id":        string,
      "createdAt": string,
      "userId":    string,
      "fileType":  string,
      "category":  string
    ]
  }
]
```
**On Error**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "error": string
}
```
**Notes:**
 - User must be [authenticated](#get-protected).
 - If `id` is given, all other parameters will be ignored and it will return the info for the job application whoose id is `id`.
 - If `jobId` is given, the list of job applications for the job whoose id is `jobId` will be returned.
 - If `jobId` is not given and the user is a company, the list of applications made for jobs posted by the company will be returned.
 - If `jobId` is not given and the user is a student, the list of job applications submitted by that student will be returned.

**History:**
 - [29/09/2025] - Added in [PR-32](https://github.com/Yet-Another-Software-Team/ku-work/pull/32)

## Company


### **PATCH** `/company`

Used to edit company profile.

**Request**  
**Content Type:** `form/multi-part`  
**Data constraints:**
```ts  
{
  "phone":   ?string[0..20],
  "address": ?string[0..512],
  "city":    ?string[0..128],
  "country": ?string[0..128],
  "photo":   ?File,
  "banner":  ?File
}
```
**Data example**
```js
const formData = new FormData();
formData.append("phone", "9499336375");
formData.append("banner", bannerInput.value);
```
**On Success**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "message": string
}
```
**On Error**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "error": string
}
```
**Notes:**
 - User must be [authenticated](#get-protected).
 - User must be a company.
 - On success, message will always be `ok`.

**History:**
 - [13/09/2025] - Added in [PR-26](https://github.com/Yet-Another-Software-Team/ku-work/pull/26)


### **GET** `/company`

Used retrieve company profile.

**Request**  
**Content Type:** `application/x-www-form-urlencoded`  
**Data constraints:**
```ts  
{
  "id": ?string[0..64],
}
```
**Data example**
```js
new URLSearchParams({
  "id": "626f96aa-7397-401a-b419-3fabd4b81445"
});
```
**On Success**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{
  "id":        string,
  "createdAt": string,
  "email":     string,
  "phone":     string,
  "photoId":   string,
  "bannerId":  string,
  "address":   string,
  "city":      string,
  "country":   string
  "name":      string
}
```
**On Error**  
**Content-Type:** `application/json`  
**Data constraints:**  
```ts  
{  
  "error": string
}
```
**Notes:**
 - User must be [authenticated](#get-protected).
 - If the id is specified in the request, it will return the company information corresponding to the specified id.
   Otherwise, it will return the company information of the current user.
 

**History:**
 - [13/09/2025] - Added in [PR-26](https://github.com/Yet-Another-Software-Team/ku-work/pull/26)
 - [1/10/2025] - Added name in [PR-38](https://github.com/Yet-Another-Software-Team/ku-work/pull/38)
