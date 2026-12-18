# Ex.06 Book Front Cover Page Design
## Date:15-12-2026
## NAME: M RAMYA
## REG NO :26017329

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
~~~
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Book Front Cover Page Design</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        body {
            background-color: #e9ecef;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }
        .book-cover {
            width: 420px;
            height: 600px;
            background: linear-gradient(135deg, #0f2027, #203a43, #2c5364);
            color: #ffffff;
            padding: 35px 30px;
            border-radius: 8px;
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.35);
            border-left: 12px solid #f4a261;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            position: relative;
        }
        .top-tag {
            color: #f4a261;
            font-size: 13px;
            font-weight: bold;
            letter-spacing: 2px;
            text-transform: uppercase;
            border-bottom: 1px solid rgba(255, 255, 255, 0.2);
            padding-bottom: 10px;
        }
        .title-section {
            margin-top: 25px;
        }
        .title-section h1 {
            font-size: 34px;
            line-height: 1.2;
            font-weight: 800;
            margin-bottom: 12px;
        }
        .title-section p {
            font-size: 15px;
            color: #d8e2dc;
            line-height: 1.5;
        }
        .graphic-box {
            margin: 25px auto;
            width: 140px;
            height: 140px;
            border-radius: 50%;
            background: rgba(244, 162, 97, 0.15);
            border: 3px solid #f4a261;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            text-align: center;
        }
        .graphic-box span {
            font-size: 28px;
            font-weight: bold;
            color: #f4a261;
        }
        .graphic-box small {
            font-size: 11px;
            letter-spacing: 1px;
            color: #ffffff;
        }
        .bottom-section {
            display: flex;
            justify-content: space-between;
            align-items: flex-end;
            border-top: 1px solid rgba(255, 255, 255, 0.2);
            padding-top: 15px;
        }
        .author-info h4 {
            font-size: 16px;
            color: #f4a261;
            margin-bottom: 3px;
        }
        .author-info p {
            font-size: 13px;
            color: #ced4da;
        }
        .edition-badge {
            background-color: #f4a261;
            color: #0f2027;
            font-weight: bold;
            font-size: 12px;
            padding: 6px 10px;
            border-radius: 4px;
        }
    </style>
</head>
<body>

    <div class="book-cover">
        <div>
            <div class="top-tag">SEC &bull; Computer Science Edition</div>
            <div class="title-section">
                <h1>FUNDAMENTALS OF WEB APPLICATION DEVELOPMENT</h1>
                <p>A Practical Guide to HTML5, CSS3, Bootstrap, and Full-Stack Django Architecture</p>
            </div>
        </div>

        <div class="graphic-box">
            <span>&lt;/&gt;</span>
            <small>WEB STACK</small>
        </div>

        <div class="bottom-section">
            <div class="author-info">
                <h4>Ramyaa Mohan</h4>
                <p>Department of CSE &bull; 2026</p>
            </div>
            <div class="edition-badge">SECOND EDITION</div>
        </div>
    </div>

</body>
</html>
~~~


## OUTPUT:

![alt text](<Screenshot 2026-12-19 012723.png>)

## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
