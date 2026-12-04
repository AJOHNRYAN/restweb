# Ex.05 Complex Problem: Restaurant Website
## Date:04-12-2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in Localhost.

## PROGRAM:

```

Home.html

<html>
<head>
    <title>KMS Hakkim</title>
</head>
<style> 
    body
    {
        background-image: url("background.jpg");
        background-size: 100% 400px;
        background-repeat: no-repeat;
        background-size: cover;
    }  
.navbar {
    background-color: beige;
    text-align: right;
    padding: 15px;
}
.navbar a {
    color: brown;
    margin: 15px;
}
</style>
<body>
       <div class="navbar">
        <a href="Home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ABOUT US</a>
        <a href="contact.html">CONTACT</a>
    </div>
    <div class="heading">   
    <h1>KMS HAKKIM</h1>
    <h2>Welcome to Our Restaurant</h2>
    <p>Best Taste & Traditional Flavors </p>
    </div>
    <div class="gallery">
        <div class="interior">
            <img src="tining.jpg">
        </div>
        <div class="interior">
            <img src="rest inter.jpg">
        </div>
    </div>  
    <div class="footer">
        &copy; JOHN RYAN A - 26008446
    </div>
</body>
<style>
    .heading
    {
        text-align: left;
        padding:20px;
        margin:auto;
        width:auto;
        
    }
    h1
    {
        text-align: left;
        color: rgb(12, 229, 207);;
        font-size: 40px;
        font-family: Georgia, serif ;
    }
    h2
    {
        text-align: left;
        color: peachpuff;
        font-size: 30px;
        font-family: 'Trebuchet MS', serif ;
    }
    .heading p {
        text-align: center;
        color: rgb(208, 8, 8);
        }
</style>
<style>
    .gallery
    {
        text-align: center;
    }
    .interior{
        background-color: rgb(255, 251, 0);
        width: 300px;
        padding: 15px;
        margin: 20px;
        display: inline-block;
    }
    .interior img{
        width: 300px;
        height: 200px;
    }
</style>
<style>
    body
    {
        margin: 0;
        min-height: 100vh;
        display: flex;
        flex-direction: column;
    }
        .footer
    {
        text-align: center;
        background-color: rgb(220, 18, 18);
        color: black;
        padding: 10px;
        font-size: 14px;
        margin-top: auto;
        width: 100%;
        box-sizing: border-box;
    }
</style>
</html>

menu.html

<html>
<head>
    <title>KMS Hakkim-Menu</title>
</head>
<style> 
    body
    {
        background-image: url("background.jpg");
        background-size: 100% 400px;
        background-repeat: no-repeat;
        background-size: cover;
    }
body {
    margin: 0;
    min-height: 100vh;
    display: flex;
    flex-direction: column;

}
.navbar {
    background-color: beige;
    text-align: right;
    padding: 15px;
}
.navbar a {
    color: brown;
    margin: 15px;
}
h1 {
    color: rgb(0, 200, 255);
    font-size: 45px;
}
.menu {
    text-align: center;
}
.food {
    background-color: beige;
    width: 200px;
    height: 350px;
    padding: 10px;
    margin: 10px;
    display: inline-block;
    text-align: center;
    box-sizing: border-box;
    vertical-align: top;
   
}
.food img {
    width: 180px;
    height: 200px;
}
.food h2 {
    color: brown;
}
    {
        margin: 0;
        min-height: 100vh;
        display:flex;
        flex-direction:column;
    }
  .footer
    {
        text-align: center;
        background-color: grey;
        color: black;
        padding: 10px;
        font-size: 14px;
        margin-top: auto;
        width: 100%;
        box-sizing: border-box;
    }
</style>
<body>
    <div class="navbar">
        <a href="Home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ABOUT US</a>
        <a href="contact.html">CONTACT</a>
    </div>
    <h1>OUR MENU</h1>
    <div class="menu">
        <div class="food">
            <img src="Egg.jpg">
            <h2>Egg Biriyani</h2>
            <p>Rs. 180</p>
        </div>
        <div class="food">
            <img src="nandu fry.jpg">
            <h2>Nandu Curry</h2>
            <p>Rs. 40</p>
        </div>
        <div class="food">
            <img src="mushroom dum biryani.jpg">
            <h2>Mushroom Biriyani</h2>
            <p>Rs. 250</p>
        </div>
        <div class="food">
            <img src="Spicy Noodle.jpg">
            <h2>Spicy Noodle</h2>
            <p>Rs. 50</p>
        </div>
        <div class="food">
            <img src="Gobi 65.jpg">
            <h2>Gobi 65</h2>
            <p>Rs. 30</p>
        </div>
        <div class="food">
            <img src="Fish fry.jpg">
            <h2>Fish Fry</h2>
            <p>Rs. 160</p>
        </div>
    </div>
    <div class="footer">
        &copy;JOHN RYAN A - 26008446
    </div>
</body>
</html>

admin.html

<html>
<head>
    <title>KMS Hakkim - Administration</title>
    <style>
    body
    {
        background-image: url("background.jpg");
        background-size: 100% 400px;
        background-repeat: no-repeat;
        background-size: cover;
    }
        .navbar {
            background-color: rgb(104, 9, 236);
            text-align: right;
            padding: 15px;
        }
        .navbar a {
            color: rgb(6, 228, 172);
            margin: 15px;
        }
        h1 {
            color: lightblue;
            font-size: 55px;
            margin-left: 25px;
        }
        .team {
            text-align: center;
        }
        .person {
            background-color: rgb(251, 247, 9);
            width: 250px;
            height: 360px;
            padding: 15px;
            margin: 10px;
            display: inline-block;
            text-align: center;
            border: 2px solid rgb(10, 234, 234);
            box-sizing: border-box;
            vertical-align: top;
        }
        .person img {
            width: 200px;
            height: 200px;
            border-radius: 0;
        }
        .person h2 {
            color: brown;
        }
        .person p {
            color: black;
        }
        body {
            margin: 0;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }
        .footer{
            text-align: center;
            background-color: rgb(7, 181, 239);
            color: black;
            padding: 10px;
            font-size: 14px;
            margin-top: auto;
            width: 100%;
            box-sizing: border-box;
        }
    </style>
</head>
<body>
    <div class="navbar">
        <a href="Home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ABOUT US</a>
        <a href="contact.html">CONTACT</a>
    </div>
    <h1>ADMINISTRATION TEAM</h1>
    <div class="team">
        <div class="person">
            <img src="profile.jpg">
            <h2>NO-1 JOHN RYAN A</h2>
            <p>owner</p>
        </div>
        <div class="person">
            <img src="CM.jpeg">
            <h2>CM Vijay</h2>
            <p>Chief Executive Officer</p>
        </div>
        <div class="person">
            <img src="Thakur.jpeg">
            <h2>Mrunal Thakur</h2>
            <p>Assistant Manager</p>
        </div>
        <div class="person">
            <img src="Yash.jpeg">
            <h2>Rocking Star:Yash</h2>
            <p>Operations Manager</p>
        </div>
        <div class="person">
            <img src="Sai.jpeg">
            <h2>Sai Pallavi</h2>
            <p>Managing Director</p>
        </div>
    </div>
    <div class="footer">
        &copy; JOHN RYAN A - 26008446
    </div>
</body>
</html>

Contact.html

<html>
<head>
    <title>KMS Hakkim - Contact</title>
</head>
<style>
    body {
        margin: 0;
        background-image: url("background.jpg");
        background-size: cover;
        background-repeat: no-repeat;
        font-family: Georgia;
        color: rgb(6, 86, 235);
        }
body {
    margin: 0;
    min-height: 100vh;
    display: flex;
    flex-direction: column;

}
.navbar {
    background-color: rgb(5, 239, 102);
    text-align: right;
    padding: 15px;
        }
.navbar a {
    color: brown;
    margin: 15px;
        }
h1 {
    color: lightblue;
    font-size: 55px;
    margin-left: 30px;
        }
.contact {
    margin-left: 70px;
    margin-top: 30px;
        }
.contact h2 {
    color: rgb(0, 26, 255);
    font-size: 25px;
        }
.contact p {
    color: rgb(11, 242, 200);
    font-size: 18px;
        }
.footer
    {
        text-align: center;
        background-color: rgb(7, 181, 239);
        color: black;
        padding: 10px;
        font-size: 14px;
        margin-top: auto;
        width: 100%;
        box-sizing: border-box;
    }
</style>
<body>
    <div class="navbar">
        <a href="Home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ABOUT US</a>
        <a href="contact.html">CONTACT</a>
    </div>
    <h1>CONTACT</h1>
    <div class="contact">
        <h2>Visit us at:</h2>
        <p>
            KMS Hakkim<br>
            Anna Nagar,<br>
            Pudukkottai,<br>
            Tamil Nadu, India
        </p>
        <h2>Phone:</h2>
        <p>+91 9127473747</p>
        <h2>EMAIL ID:</h2>
        <p>Kmshakkim@gmail.com</p>
    </div>
    <div class="footer">
        &copy; JOHN RYAN A - 26008446
    </div>
</body>
</html>

```
## OUTPUT:

![alt text](home.png)
![alt text](menu.png)

![alt text](Admin.png)

![alt text](contact.png)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
