## API Documentation
Collection of Implemented API for easier team collaboration
<table><thead>
  <tr>
    <th>Date</th>
    <th>Category</th>
    <th>Request Path</th>
    <th>Request Type</th>
    <th>Request Body</th>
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
    <td></td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/4"> PR-4 </a></td>
  </tr>
  <tr>
    <td>21/08/2025</td>
    <td>Auth</td>
    <td>/login</td>
    <td>POST</td>
    <td>{ username: string, password: string }</td>
    <td></td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/4"> PR-4 </a></td>
  </tr>
  <tr>
    <td>21/08/2025</td>
    <td>Auth</td>
    <td>/google/login</td>
    <td>POST</td>
    <td>{ code: string}</td>
    <td></td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/4"> PR-4 </a></td>
  </tr>
  <tr>
    <td>21/08/2025</td>
    <td>Auth</td>
    <td>/refresh</td>
    <td>POST</td>
    <td></td>
    <td>Required: credentials cookies </td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/4"> PR-4 </a></td>
  </tr>
  <tr>
    <td>21/08/2025</td>
    <td>Auth</td>
    <td>/logout</td>
    <td>POST</td>
    <td></td>
    <td>Required: credentials cookies</td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/4"> PR-4 </a></td>
  </tr>
  <tr>
    <td>21/08/2025</td>
    <td>Mock</td>
    <td>/protected</td>
    <td>GET</td>
    <td></td>
    <td>Required: Authorization Headers</td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/4"> PR-4 </a></td>
  </tr>
  <tr>
    <td>21/08/2025</td>
    <td>Job</td>
    <td>/create_job</td>
    <td>POST</td>
    <td>{<br>&emsp;name: string[0..128],<br>&emsp;position: string[0..128], <br>&emsp;duration: string[0..128], <br>&emsp;description: string[0..16384], <br>&emsp;location: string[0..128], <br>&emsp;jobtype: string('fulltime', 'parttime', 'contract', 'casual', 'internship'), <br>&emsp;experience: string('newgrad','junior','senior','manager','internship'), <br>&emsp;minsalary: uint, <br>&emsp;maxsalary: uint<br>}</td>
    <td>Required: credentials cookies</td>
    <td><a href="https://github.com/Yet-Another-Software-Team/ku-work/pull/3"> PR-3 </a></td>
  </tr>
</tbody></table>