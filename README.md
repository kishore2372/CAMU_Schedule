# Ex08 CAMU Schedule using Bootstrap
## Date:30.11.2026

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
<!DOCTYPE html>
<html>
<head>
    <title>SLOT TIMETABLE - G.KISHORE (26000590)</title>
</head>
<body>
    <img src="c:\Users\acer\Downloads\sec-logo-01as.png">
    <h2>SLOT TIMETABLE - G.KISHORE (26011490)</h2>
    
    <table>
        <tr>
            <th>Days</th>
            <th>08.00 AM - 09.29 AM</th>
            <th>09.45 AM - 11.14 AM</th>
            <th>11.15 AM - 01.14 PM</th>
            <th>01.15 PM - 02.44 PM</th>
            <th>03.00 PM - 04.29 PM</th>
        </tr>
        <tr>
            <td>MONDAY</td>
            <td>Fundamentals of web application</td>
            <td>python</td>
            <td rowspan="6" align="center">B<br>R<br>E<br>A<br>K</td>
            <td>No class</td>
            <td>No class</td>
        </tr>
        <tr>
            <td>TUESDAY</td>
            <td>Fundamentals of web application</td>
            <td>No class</td>
            <td>Calculus and matrix</td>
            <td>No class</td>
        </tr>
        <tr>
            <td>WEDNESDAY</td>
            <td>Calculus and matrix</td>
            <td>No class</td>
            <td>No class</td>
            <td>No class</td>
        </tr>
        <tr>
            <td>THURSDAY</td>
            <td>Python</td>
            <td>Japanese</td>
            <td>EDM</td>
            <td>No class</td>
        </tr>
        <tr>
            <td>FRIDAY</td>
            <td>Python</td>
            <td>No class</td>
            <td>No class</td>
            <td>CA</td>
        </tr>
        <tr>
            <td>SATURDAY</td>
            <td>CA</td>
            <td>EDM</td>
            <td>Fundamentals of web application</td>
            <td>Japanese</td>
        </tr>
    </table>

    <table class="white-table">
        <tr>
            <th>S.NO</th>
            <th>SUBJECT CODE</th>
            <th>NAME OF THE SUBJECT</th>
        </tr>
        <tr>
            <td>1.</td>
            <td>19AI414</td>
            <td>Fundamentals of Web Application Development</td>
        </tr>
        <tr>
            <td>2.</td>
            <td>19MA201</td>
            <td>Calculus and Matrix</td>
        </tr>
        <tr>
            <td>3.</td>
            <td>19AI302</td>
            <td>Engineering Design and Modelling</td>
        </tr>
        <tr>
            <td>4.</td>
            <td>19CS305</td>
            <td>Computer Architecture</td>
        </tr>
        <tr>
            <td>5.</td>
            <td>19AI301</td>
            <td>Python Programming</td>
        </tr>
        <tr>
            <td>6.</td>
            <td>19GE624</td>
            <td>Japanese</td>
        </tr>
    </table>

    <script>
        document.body.style.backgroundImage = "url('C:/Users/acer/Downloads/slide1.png')";
        document.body.style.backgroundSize = "cover";
        document.body.style.backgroundRepeat = "no-repeat";
        document.body.style.backgroundPosition = "center";
        document.querySelectorAll("h2").forEach(h2 => {
            h2.style.textAlign = "center";
        });
        document.querySelectorAll("img").forEach(img => {
            img.style.width = "60%";
            img.style.maxWidth = "600px";
            img.style.height = "auto";
            img.style.margin = "10px auto";
            img.style.display = "block";
        });
        document.querySelectorAll("table").forEach(table => {
            table.style.fontFamily = "sans-serif";
            table.style.textAlign = "center";
            table.style.fontWeight = "bold";
            table.style.borderCollapse = "collapse";
            table.style.margin = "20px auto";
            table.style.width = "90%";
        });
        document.querySelectorAll("table, th, td").forEach(el => {
            el.style.border = "1px solid black";
            el.style.padding = "8px";
        });
        document.querySelectorAll("td").forEach(td => {
            td.style.backgroundColor = "#e0f2fe";
        });
        document.querySelectorAll("th:first-child, td:first-child").forEach(el => {
            el.style.backgroundColor = "#fde68a";
        });
        document.querySelectorAll(".white-table th, .white-table td").forEach(el => {
            el.style.backgroundColor = "white";
        });
        document.querySelectorAll("table:first-of-type tr:first-child th").forEach(th => {
            th.style.backgroundColor = "#fef3c7"; 
        });
        document.querySelectorAll("h1,h2,h3,h4").forEach(heading => {
            heading.style.color = "white";
            heading.style.textshadow = "1px 1px 4px rgba(0,0,0,0.8)" 
        });

    </script>
</body>
</html>
```

## OUTPUT:

![alt text](<Screenshot 2026-12-12 210749.png>)


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
