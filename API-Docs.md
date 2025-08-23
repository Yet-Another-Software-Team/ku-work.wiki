## API Documentation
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
    <td>Register User via Username and Passowrd</td>
    <td></td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/4"> PR-4 </a></td>
  </tr>
  <tr>
    <td>21/08/2025</td>
    <td>Auth</td>
    <td>/login</td>
    <td>POST</td>
    <td>{ username: string, password: string }</td>
    <td>Login User via Username and Passowrd</td>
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
    <td>/create_job</td>
    <td>POST</td>
    <td>{<br>&emsp;name: string[0..128],<br>&emsp;position: string[0..128], <br>&emsp;duration: string[0..128], <br>&emsp;description: string[0..16384], <br>&emsp;location: string[0..128], <br>&emsp;jobtype: string('fulltime', 'parttime', 'contract', 'casual', 'internship'), <br>&emsp;experience: string('newgrad','junior','senior','manager','internship'), <br>&emsp;minsalary: uint, <br>&emsp;maxsalary: uint<br>}</td>
    <td></td>
    <td>Required: credentials cookies</td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/3"> PR-3 </a></td>
  </tr>
  <tr>
    <td>23/08/2025</td>
    <td>Mock</td>
    <td>/student/&lt;uuid&gt;</td>
    <td>GET</td>
    <td></td>
    <td>Mock Student Data</td>
    <td>Required: Authorization Headers</td>
    <td>Not yet implemented</td>
  </tr>
</tbody></table>
***
