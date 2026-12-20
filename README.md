# Ex08 CAMU Schedule using Bootstrap
## Date:20-12-2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
camu.html
<html>
    <head>
        <title>SLOT TIME TABLE</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
       <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
       <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    <head>
    <body>
        <center>
            <h1>SLOT TIME TABLE-DHAARANI S(26019313)</h1>
        <center>
            <table class="table table-stripped table-bordered">
              <tr class="bg-primary">
                     <th>Day/Time</th>           
                     <th>Monday</th>
                     <th>Tuesday</th>
                     <th>Wednesday</th>
                     <th>Thursday</th>
                     <th>Friday</th>
                     <th>Saturday</th>
            </tr>
            <tr class="bg-warning">
                    <th>8.00-9.30</th>
                    <td>EDM</td>
                    <td>FREE SLOT</td>
                    <td>EDM</td>
                    <td>PY</td>
                    <td>SE</td>
                    <td>PY</td>
            </tr>
            <tr calss="bg-danger">
                    <th>9.45-11.15</th>
                    <td>EDM</td>
                    <td>SE</td>
                    <td>FREE SLOT</td>
                    <td>FREE SLOT</td>
                    <td>FREE SLOT</td>
                    <td>FWAD</td>
            </tr>
            <tr class="bg-success">
                    <th>11.15-1.00</th>
                     <td colspan="7" align="center">LUNCH</td>
            </tr>
            <tr class="bg-light">
                    <th>1.00-2.45</th>
                    <td>FREE SLOT</td>
                    <td>MAT</td>
                    <td>FREE SLOT</td>
                    <td>CDS</td>
                    <td>FWAD</td>
                    <td>FWAD</td>
            </tr >
        
            <tr class="bg-warning">
                    <th>3.00-4.30</th>
                    <td>MAT</td>
                    <td>FREE SLOT</td>
                    <td>CA</td>
                    <td>FREE SLOT</td>
                    <td>CA</td>
                    <td>FREE SLOT</td>
            </tr>
            </table>
    </body>
</html>



```

## OUTPUT:
```
<img width="1827" height="861" alt="Sasikala’s Weekly Slot Timetable" src="https://github.com/user-attachments/assets/6dbf5a92-9428-4f2f-8d16-dabb819a2c85" />



```

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
