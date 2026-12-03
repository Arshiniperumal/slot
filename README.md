# Ex03 Time Table
## Date:03.12.2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
'''
<!DOCTYPE html>
<html>
<head>
    <title>Timetable</title>
    <style>
        body {
            background-color: #F5F2EB;
            font-family: Arial, sans-serif;
            color: #444444;
        }

        h2, h3 {
            text-align: center;
            color: #59636A;
        }

        table {
            margin: auto;
            border-collapse: collapse;
            border: 2px solid #9B9B90;
            text-align: center;
        }

        th, td {
            padding: 12px;
            border: 1px solid #B8B5AA;
        }

        .heading {
            background-color: #D9E1E2;
        }

        .cream {
            background-color: #EAE3D8;
        }

        .sage {
            background-color: #DCE5DC;
        }

        .time {
            background-color: #E4DED3;
        }

        .subject-heading {
            background-color: #D9E1E2;
        }

        .subject {
            background-color: #EAEDE7;
        }
    </style>
</head>

<body>

    <center>
        <h2>
            <img src="/static/logo.png" width="780" height="100">
        </h2>
    </center>

    <h3>Timetable: Arshini P</h3>

    <table cellpadding="7" cellspacing="3">

        <tr class="heading">
            <th>Day/Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
            <th>Saturday</th>
        </tr>

        <tr>
            <th class="time">8-9.30</th>
            <th class="cream">PYTN</th>
            <th class="cream">PYTN</th>
            <th class="cream">FREE</th>
            <th class="cream">COM ENG</th>
            <th class="cream">COM ENG</th>
            <th class="cream">CA</th>
        </tr>

        <tr>
            <th class="time">9.45-11.15</th>
            <th class="sage">MATHS</th>
            <th class="sage">EDM</th>
            <th class="sage">FREE</th>
            <th class="sage">CA</th>
            <th class="sage">FREE</th>
            <th class="sage">FREE</th>
        </tr>

        <tr>
            <th class="time">11.30-12.15</th>
            <th colspan="6" class="cream">MENTOR MEET</th>
        </tr>

        <tr>
            <th class="time">1.15-2.45</th>
            <th class="sage">FREE</th>
            <th class="sage">MATHS</th>
            <th class="sage">PYTN</th>
            <th class="sage">WEB</th>
            <th class="sage">FREE</th>
            <th class="sage">WEB</th>
        </tr>

        <tr>
            <th class="time">3.00-4.30</th>
            <th class="cream">WEB</th>
            <th class="cream">FREE</th>
            <th class="cream">BEEE</th>
            <th class="cream">EDM</th>
            <th class="cream">FREE</th>
            <th class="cream">FREE</th>
        </tr>

    </table>

    <br><br>

    <table cellpadding="8" cellspacing="3">

        <tr class="subject-heading">
            <th>S. No.</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
        </tr>

        <tr class="subject">
            <th>1.</th>
            <th>19AI301</th>
            <th>PYTHON PROGRAMMING (PYTN)</th>
        </tr>

        <tr class="subject">
            <th>2.</th>
            <th>19AI302</th>
            <th>ENGINEERING DESIGN AND MODELLING (EDM)</th>
        </tr>

        <tr class="subject">
            <th>3.</th>
            <th>19EE305</th>
            <th>BASIC ELECTRICAL, ELECTRONICS AND MEASUREMENT ENGINEERING (BEEE)</th>
        </tr>

        <tr class="subject">
            <th>4.</th>
            <th>19MA201</th>
            <th>CALCULUS AND MATRIX ALGEBRA (MATHS)</th>
        </tr>

        <tr class="subject">
            <th>5.</th>
            <th>19CS305</th>
            <th>COMPUTER ARCHITECTURE (CA)</th>
        </tr>

        <tr class="subject">
            <th>6.</th>
            <th>19AI414</th>
            <th>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT (WEB)</th>
        </tr>

        <tr class="subject">
            <th>7.</th>
            <th>19EN101</th>
            <th>COMMUNICATIVE ENGLISH (CE)</th>
        </tr>

    </table>

</body>
</html>
'''

## OUTPUT
![alt text](<Screenshot 2026-12-03 123846.png>)
![alt text](<Screenshot 2026-12-03 123910.png>)
## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
