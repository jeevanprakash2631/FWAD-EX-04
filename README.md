EX-04 Slot Time Table using CSS and HTML

AIM

To write a html webpage page to display your slot timetable.

ALGORITHM

STEP 1
Create a Django-admin Interface.

STEP 2
Create an App inside the Django project.

STEP 2
Create a static folder uder the created App and insert HTML code.

STEP 3
Create a simple table using <table> tag in html with the relevant attributes.

STEP 4
Add rows using table row tag.

STEP 5
Add your course schedule using table tag.

STEP 6
Execute the program using runserver command.

PROGRAM:

inner.html:
```
<!DOCTYPE html>
<html>
<head>
    <title>Slot Time Table</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <!-- College Header -->
    <div class="header">
        <img src="college-header.png" alt="Saveetha Engineering College">
    </div>

    <h2>SLOT TIME TABLE - SAI SATHYA V (22008626)</h2>

    <!-- Slot Time Table -->
    <table class="timetable">
        <tr>
            <th>Day/Time</th>
            <th>Monday</th>
            <th>Tuesday</th>
            <th>Wednesday</th>
            <th>Thursday</th>
            <th>Friday</th>
        </tr>

        <tr>
            <th>8-10</th>
            <td colspan="3">FREE SLOT</td>
            <td>PHY</td>
            <td>CHE</td>
        </tr>

        <tr>
            <th>10-12</th>
            <td>GER</td>
            <td>FREE SLOT</td>
            <td>FWAD</td>
            <td>FWAD</td>
            <td>PHY</td>
        </tr>

        <tr>
            <th>12-1</th>
            <td colspan="5">L U N C H</td>
        </tr>

        <tr>
            <th>1-3</th>
            <td colspan="2">FREE SLOT</td>
            <td>MAT</td>
            <td>MAT</td>
            <td>SS</td>
        </tr>

        <tr>
            <th>3-5</th>
            <td colspan="2">FREE SLOT</td>
            <td>GER</td>
            <td>CHE</td>
            <td>FWAD</td>
        </tr>
    </table>

    <br><br>

    <!-- Subject Details -->
    <table class="subjects">
        <tr>
            <th>S. No.</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
        </tr>

        <tr>
            <td>1.</td>
            <td>19AI414</td>
            <td>Fundamentals of Web Application Development (FWAD)</td>
        </tr>

        <tr>
            <td>2.</td>
            <td>19EN612</td>
            <td>German Basic (GER)</td>
        </tr>

        <tr>
            <td>3.</td>
            <td>19PH206</td>
            <td>Physics for Information Technology (PHY)</td>
        </tr>

        <tr>
            <td>4.</td>
            <td>19CY205</td>
            <td>Principles of Chemistry in Engineering (CHE)</td>
        </tr>

        <tr>
            <td>5.</td>
            <td>19MA201</td>
            <td>Calculus and Matrix Algebra (MAT)</td>
        </tr>

        <tr>
            <td>6.</td>
            <td>19EY701</td>
            <td>Soft Skills (SS)</td>
        </tr>
    </table>

</body>
</html>
```
style.css:
```

body {
    font-family: "Times New Roman", serif;
    margin: 20px;
    text-align: center;
}

/* College Header */
.header img {
    width: 100%;
    height: auto;
    margin-bottom: 30px;
}

/* Heading */
h2 {
    font-size: 24px;
    margin-bottom: 10px;
}

/* Timetable */
.timetable {
    width: 100%;
    border: 5px solid gray;
    border-collapse: collapse;
}

.timetable th {
    background-color: yellow;
    border: 3px solid #00baba;
    padding: 15px;
    font-size: 20px;
}

.timetable td {
    background-color: #00d5d5;
    border: 2px solid #00aaaa;
    padding: 15px;
    font-size: 20px;
    font-weight: bold;
    color: teal;
}

/* Subject Table */
.subjects {
    width: 100%;
    border: 3px solid gray;
    border-collapse: collapse;
    margin-top: 10px;
}

.subjects th,
.subjects td {
    border: 2px solid #cccccc;
    padding: 12px;
    font-size: 18px;
}

.subjects th {
    background-color: #eeeeee;
    font-size: 22px;
}

.subjects td {
    text-align: center;
}

.subjects td:last-child {
    text-align: left;
}
```
OUTPUT
<img width="937" height="637" alt="image" src="https://github.com/user-attachments/assets/4febe72f-09ac-405a-801e-24efec80591e" />


RESULT

The program for creating slot timetable using basic HTML tags is executed successfully.


