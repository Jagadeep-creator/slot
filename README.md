# Ex04 SLOT Time Table
## Date:30-10-26

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<!DOCTYPE html>
<html>
<head>
    <title>My College Timetable</title>

    <style>
        body {
            font-family: Arial;
            padding: 25px;
            background-color: white;
        }

        h2 {
            text-align: center;
        }

        table {
            width: 90%;
            margin: auto;
            border-collapse: collapse;
        }

        th {
            background-color: blue;
            color: white;
            padding: 15px;
        }

        td {
            border: 1px solid black;
            padding: 12px;
            text-align: center;
        }

        .day {
            background-color: yellow;
            font-weight: bold;
            border-bottom: 3px solid blue;
        }

        .day-end td {
            border-bottom: 3px solid blue;
        }

    </style>
</head>

<body>
<center>
    <img src="/static/logo.png" alt="Logo" width="500" height="100">
</center>
<br>
    <h2>MY COLLEGE SLOT TIMETABLE</h2>

    <table>

        <tr>
            <th>Day</th>
            <th>Slot Timing</th>
            <th>Subject</th>
        </tr>

        <tr>
            <td class="day" rowspan="3">Monday</td>
            <td>9:45 AM - 11:15 AM</td>
            <td>Digital Electronics</td>
        </tr>
        <tr>
            <td>12:15 PM - 1:00 PM</td>
            <td>Mentor Meet</td>
        </tr>
        <tr class="day-end">
            <td>3:00 PM - 4:30 PM</td>
            <td>Fundamentals of Web Application</td>
        </tr>

        <tr>
            <td class="day" rowspan="2">Tuesday</td>
            <td>9:45 AM - 11:15 AM</td>
            <td>Python Programming</td>
        </tr>
        <tr class="day-end">
            <td>1:15 PM - 2:45 PM</td>
            <td>BEEE</td>
        </tr>

        <tr>
            <td class="day" rowspan="3">Wednesday</td>
            <td>8:00 AM - 9:30 AM</td>
            <td>Web Application</td>
        </tr>
        <tr>
            <td>12:15 PM - 1:00 PM</td>
            <td>Mentor Meet</td>
        </tr>
        <tr class="day-end">
            <td>3:00 PM - 4:30 PM</td>
            <td>Computer Architecture</td>
        </tr>

        <tr>
            <td class="day" rowspan="4">Thursday</td>
            <td>8:00 AM - 9:30 AM</td>
            <td>Digital Electronics</td>
        </tr>
        <tr>
            <td>9:45 AM - 11:15 AM</td>
            <td>Python Programming</td>
        </tr>
        <tr>
            <td>12:15 PM - 1:00 PM</td>
            <td>Mentor Meet</td>
        </tr>
        <tr class="day-end">
            <td>1:15 PM - 3:00 PM</td>
            <td>Maths (Calculus)</td>
        </tr>

        <tr>
            <td class="day" rowspan="3">Friday</td>
            <td>8:00 AM - 9:30 AM</td>
            <td>Web Application</td>
        </tr>
        <tr>
            <td>12:15 PM - 1:00 PM</td>
            <td>Mentor Meet</td>
        </tr>
        <tr class="day-end">
            <td>3:00 PM - 4:30 PM</td>
            <td>Computer Architecture</td>
        </tr>

        <tr>
            <td class="day" rowspan="4">Saturday</td>
            <td>8:00 AM - 9:30 AM</td>
            <td>Maths (Calculus)</td>
        </tr>
        <tr>
            <td>9:45 AM - 11:15 AM</td>
            <td>Python Programming</td>
        </tr>
        <tr>
            <td>12:15 PM - 1:00 PM</td>
            <td>Mentor Meet</td>
        </tr>
        <tr class="day-end">
            <td>1:15 PM - 2:45 PM</td>
            <td>Career Development</td>
        </tr>

    </table>

</body>
</html>
  </table>
        <br>
        <br>
        <table border="3" class="sub">
        <tr class="Sec">
                <th>S.NO</th>
                <th>SUBJECT CODE</th>
                <th>SUBJECT NAME</th>
            </tr>
            <tr >
                <th>1</th>
                <td>19AI414</td>
                <td>Fundamentals of Web Application Development (FWAD)</td>
            </tr>
            <tr>
                <th>2</th>
                <td>19CS305</td>
                <td>Computer Architecture</td>
            </tr>
            <tr>
                <th>3</th>
                <td>19AI301</td>
                <td>Python Programming (PYTHON)</td>
            </tr>
            <tr>
                <th>4</th>
                <td>19MA201</td>
                <td>Calculus and Matrix Algebra (CALCULUS)</td>
            </tr>
            <tr>
                <th>5</th>
                <td> ODJ031</td>
                <td>Career development program</td>
            </tr>
            <tr>
                <th>6</th>
                <td>19EE305</td>
                <td>Basic Electrical, Electronics and Measurement Engineering (B.EEE)</td>
            </tr>
            <tr>
                <th>7</th>
                <td>19EE404</td>
                <td>Digital Electronics (D.E)</td>
            </tr>
        </table>
    </center>
</body>
</html>
```

## OUTPUT
![alt text](<Screenshot 2026-11-26 105920.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
