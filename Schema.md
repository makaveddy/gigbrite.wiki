<!DOCTYPE html>
<html>
<head>

</head>
<body>

<h2>Users</h2>

<table>
  <tr>
    <th>Column</th>
    <th>Data Type</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>email</td>
    <td>string</td>
    <td>not null, indexed, unique</td>
  </tr>
  <tr>
    <td>password_digest</td>
    <td>string</td>
    <td>not null, indexed, unique</td>
  </tr>
  <tr>
    <td>session_token</td>
    <td>string</td>
    <td>not null, indexed, unique</td>
  </tr>

</table>

<h2>Events</h2>

<table>
  <tr>
    <th>Column</th>
    <th>Data Type</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>creator_id</td>
    <td>integer</td>
    <td>not null, indexed, foreign key</td>
  </tr>
  <tr>
    <td>title</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>description</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>location</td>
    <td>string</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>start_time</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
  <tr>
    <td>end_time</td>
    <td>datetime</td>
    <td>not null</td>
  </tr>
</table>

<h2>Event Registrations</h2>

<table>
  <tr>
    <th>Column</th>
    <th>Data Type</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>user_id</td>
    <td>integer</td>
    <td>not null, indexed, unique</td>
  </tr>
  <tr>
    <td>event_id</td>
    <td>integer</td>
    <td>not null, indexed, unique</td>
  </tr>
  

</table>

<h2>Categories</h2>

<table>
  <tr>
    <th>Column</th>
    <th>Data Type</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>category_name</td>
    <td>string</td>
    <td>not null, unique</td>
  </tr>


</table>

<h2>Event Category</h2>

<table>
  <tr>
    <th>Column</th>
    <th>Data Type</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>category_id</td>
    <td>integer</td>
    <td>not null, indexed, unique</td>
  </tr>
  <tr>
    <td>event_id</td>
    <td>integer</td>
    <td>not null, indexed, unique</td>
  </tr>
  

</table>

<h2>Bookmarks</h2>

<table>
  <tr>
    <th>Column</th>
    <th>Data Type</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>user_id</td>
    <td>integer</td>
    <td>not null, indexed, unique</td>
  </tr>
  <tr>
    <td>event_id</td>
    <td>integer</td>
    <td>not null, indexed, unique</td>
  </tr>
 

</table>

</body>
</html>
