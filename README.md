# Ex.06 Book Front Cover Page Design
## Date:09-12-2026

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
### book.index
```<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Book Cover Design</title>

<style>

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: #eeeeee;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    font-family: Arial, sans-serif;
    padding: 20px;
}

/* Book Cover */

.book-cover {
    width: 600px;
    height: 850px;
    background: #303030;
    color: white;
    position: relative;
    overflow: hidden;
    padding: 45px;
    box-shadow: 0 5px 20px #999;
}

/* Top Heading */

.top-text {
    font-size: 20px;
    font-weight: bold;
    letter-spacing: 1px;
}

/* Orange Line */

.orange-line {
    width: 250px;
    height: 5px;
    background: #e77c45;
    margin-top: 12px;
}

/* Main Title */

h1 {
    font-size: 48px;
    line-height: 1.35;
    margin-top: 35px;
    font-weight: bold;
}

/* Description */

.description {
    font-size: 19px;
    line-height: 1.6;
    font-weight: bold;
    margin-top: 28px;
}

/* Wave Design */

.waves {
    position: absolute;
    top: 350px;
    left: 0;
    width: 100%;
    height: 250px;
}

/* Edition */

.edition {
    position: absolute;
    bottom: 55px;
    left: 45px;
    color: #e77c45;
    font-size: 23px;
    font-weight: bold;
}

/* Author Image */

.author {
    position: absolute;
    bottom: 20px;
    right: 15px;
    width: 165px;
    height: 155px;
    object-fit: cover;
    object-position: center;
    filter: grayscale(100%);
}

/* Bottom Orange Line */

.bottom-line {
    position: absolute;
    bottom: 15px;
    left: 0;
    width: 100%;
    height: 5px;
    background: #e77c45;
}

/* Responsive Design */

@media (max-width: 650px) {

    .book-cover {
        width: 100%;
        height: 750px;
        padding: 30px;
    }

    h1 {
        font-size: 36px;
    }

    .description {
        font-size: 16px;
    }

    .edition {
        left: 30px;
    }

    .author {
        width: 125px;
        height: 125px;
    }
}

</style>
</head>

<body>

<div class="book-cover">

    <div class="top-text">
        EXPERT INSIGHT
    </div>

    <div class="orange-line"></div>

    <h1>
        Responsive Web<br>
        Design with HTML5<br>
        and CSS
    </h1>

    <p class="description">
        Develop future-proof responsive websites using the
        latest HTML5 and CSS techniques
    </p>

    <!-- Wave Design -->

    <svg class="waves" viewBox="0 0 600 250"
         preserveAspectRatio="none">

        <path d="M0 145 C100 30,150 230,280 140 S450 60,600 30"
              fill="none" stroke="#789b99" stroke-width="3"/>

        <path d="M0 175 C100 65,150 240,300 160 S450 80,600 65"
              fill="none" stroke="#aaaaaa" stroke-width="2"/>

        <path d="M0 195 C100 95,170 245,310 180 S470 100,600 90"
              fill="none" stroke="#789b99" stroke-width="2"/>

        <path d="M0 220 C100 120,170 250,330 195 S470 130,600 115"
              fill="none" stroke="#aaaaaa" stroke-width="2"/>

    </svg>

    <!-- Edition -->

    <div class="edition">
        Third Edition
    </div>

    <!-- Author Photo -->

    <img src="author.jpeg"
         class="author"
         alt="Author Photo">

    <!-- Bottom Line -->

    <div class="bottom-line"></div>

</div>

</body>
</html>
```

## OUTPUT:
<img width="1482" height="927" alt="Screenshot 2026-12-09 014329" src="https://github.com/user-attachments/assets/7f79e99b-f35e-4b3b-b5d5-8bea7dd99340" />


## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
