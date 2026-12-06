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
  <title>Restaurant</title>
  <link rel="stylesheet" href="home.css">
</head>
<body>
    <header>
    <div class="nav">
        <a href="Home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </div>
    </header>

    <h1>KMS HAKKIM</h1>
    <h2>Welcome to KMS HAKKIM RESTAURANT</h2>
    <p class="quote"><b>Where Every Bite Tells a Story.</b></p>
    <p>A Place Where Taste Meets Tradition.</p>

    <div class="pics">
        <img src="tining.jpg">
        <img src="rest inter.jpg">
    </div>

    <div class="footer">&copy; JOHN RYAN A 26008446 </div>
</body>
</html>

home.css

body 
{
    margin: 0;
    background-image: url("background.jpg");
    background-size: cover;  
    color: rgb(0, 251, 255); 
}
.nav
{
    background-color: rgb(192, 226, 255);
    border: 5px;
    width: 100%;
    padding: 10px;
    display: flex;
    justify-content: flex-end;
    align-items: center;
}
.nav a 
{ 
    color: rgb(139, 0, 32); 
    margin: 0 20px; 
}
.footer 
{ 
    background-color: rgb(191, 80, 255); 
    color: black; 
    width: 100%; 
    text-align: center; 
    padding: 3px; 
    position: fixed; 
    bottom: 0; 
}
h1 
{ 
    color: rgb(239, 4, 4); 
    font-size: 80px; 
    margin: 80px  20px; 
}
h2 
{ 
    font-weight: normal; 
    font-size: 35px; 
    margin:25px; 
}
p 
{ 
    text-align: center; 
    font-size: 18px; 
}
.pics 
{ 
    text-align: center; 
}
.pics img 
{ 
    width: 400px; 
    height: 200px; 
    margin: 20px; 
}


menu.html


<html>
<head>
  <title>Menu</title>
  <link rel="stylesheet" href="menu.css">
</head>
<body>
  <div class="nav">
    <a href="Home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </div>
  <h1>MENU</h1>

  <div class="menu-items">
    <div class="card">
        <img src="Fish fry.jpg">
        <h2>Fish Fry</h2>
        <p>Rs.220</p>
    </div>
    <div class="card">
        <img src="Gobi 65.jpg">
        <h2>Gobi 65</h2>
        <p>Rs.160</p>
    </div>
    <div class="card">
        <img src="nandu fry.jpg">
        <h2>Nandu Gravy</h2>
        <p>Rs.170</p>
    </div>
    <div class="card">
        <img src="prawns Curry.jpg">
        <h2>Prawn Curry</h2>
        <p>Rs. 120</p>
    </div>
    <div class="card">
        <img src="Egg.jpg">
        <h2>Egg Biriyani</h2>
        <p>Rs.170</p>
    </div>
  </div>

  <div class="footer">&copy; JOHN RYAN A 26008446</div>
</body>
</html>

menu.css

body 
{
    margin: 0;
    background-image: url("background.jpg");
    background-size: cover;  
    color: rgb(0, 30, 255);
} 
.nav 
{  
    background-color: rgb(192, 226, 255);
    border: 5px;
    width: 100%;
    padding: 10px;
    display: flex;
    justify-content: flex-end;
    align-items: center;
}
.nav a 
{ 
    color: rgb(139, 0, 109); 
    margin: 0 20px; 
}
.footer 
{ 
    background-color: rgb(255, 80, 121); 
    color: black; 
    width: 100%; 
    text-align: center; 
    padding: 3px; 
    position: fixed; 
    bottom: 0; 
}
h1 
{ 
    color: rgb(10, 205, 212); 
    font-size: 80px; 
    margin: 80px 20px; 
}
h2 
{ 
    font-weight: normal; 
    font-size: 35px; 
    margin:25px;
}
p 
{ 
    text-align: center; 
    font-size: 18px;
}
.menu-items
{
    display: flex;;
    justify-content: space-around;
    gap: 15px;
    margin-top: 100px;
}
.card img
{
    width: 150px; 
    height: 170px; 
    margin: 10px;
    border-radius: 10px;   
}
.card
{
    background: rgb(43, 226, 43);
    text-align: center;
    font-size: 18px;
    border-radius: 10px;
    padding: 20px;
    width: 150px;
    border: 3px rgb(17, 187, 230);
}

admin.html

<html>
<head>
  <title>Admin</title>
  <link rel="stylesheet" href="admin.css">
</head>
<body>
  <div class="nav">
    <a href="Home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </div>
<h1>Administration Team</h1>
  <div class="cards">
    <div class="card" align="center"><img src="profile.jpg" ><h3>JOHN RYAN A</h3><p>FOUNDER</p></div>
    <div class="card" align="center"><img src="sheru.jpeg" ><h3>SHERU BHAI</h3><p>CEO</p></div>
    <div class="card" align="center"><img src="Sai.jpeg" ><h3>SAI PALLAVI</h3><p>Manager</p></div>
    <div class="card" align="center"><img src="Yash.jpeg" ><h3>Yash </h3><p>Executive Chef</p></div>
    <div class="card" align="center"><img src="CM.jpeg" ><h3>CM VIJAY</h3><p>Assistant Manager</p></div>
  </div>
<div class="footer">&copy; JOHN RYAN A 26008446</div>
</body>
</html>

admin.css

body 
{
    margin: 0;
    background-image: url("background.jpg");
    background-size: cover;  
    color: rgb(0, 72, 255); 
}
.nav 
{ 
    background-color: rgb(192, 255, 194); 
    border: 5px; 
    width: 100%; 
    padding: 10px; 
    display: flex;
    justify-content: flex-end; 
    top: 0;
}
.nav a 
{ 
    color: darkblue; 
    margin: 0 20px; 
}
.footer 
{ 
    background-color: rgb(80, 133, 255); 
    color: black; 
    width: 100%; 
    text-align: center; 
    padding: 3px; 
    position: fixed; 
    bottom: 0; 
}
h1 
{ 
    color: rgb(6, 230, 163); 
    font-size: 80px; 
    margin: 20px; 
}
h2 
{ 
    font-weight: normal; 
    font-size: 35px; 
    margin: 25px; 
}
p 
{ 
    text-align: center; 
    font-size: 18px; 
}
.cards {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 30px;
    padding-bottom: 60px;
}
.card {
    background: rgb(43, 226, 153);
    text-align: center;
    font-size: 18px;
    border-radius: 10px;
    padding: 20px;
    width: 150px;
    border: 3px rgb(18, 188, 218);
}
.card img {
    width: 150px;
    height: 300px;
    object-fit: cover;
    border-radius: 10px;
}
.pics 
{ 
    text-align: center; 
}
.pics img 
{ 
    width: 400px; 
    height: 200px; 
    margin: 20px; 
}

Contact.html


<html>
<head>
  <title>Contact</title>
  <link rel="stylesheet" href="contact.css">
</head>
<body>
  <div class="nav">
    <a href="Home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </div>
  <h1>CONTACT</h1>
  <div class="info">
    <h2>Visit us at:</h2>
    <p>KMS HAKKIM<br>Anna Nagar,Alangudi road,<br>Pudukkottai.</p>
    <h2>Phone:</h2>
    <p>+91 9282827456</p>
    <h2>Email ID:</h2>
    <p>kmshakkim@gmail.com</p>
  </div>

  <div class="footer">&copy; JOHN RYAN A 26008446</div>
</body>
</html>

contact.css

body 
{
    margin: 0;
    background-image: url("background.jpg");
    background-size: cover; 
    background-attachment: fixed;  
    color: rgb(132, 255, 0); 
}
.nav 
{ 
    background-color: rgb(234, 8, 8); 
    border: 5px; 
    width: 100%; 
    padding: 10px; 
    display: flex; 
    justify-content: flex-end;
    top: 0;
}
.nav a 
{ 
    color: rgb(8, 200, 177); 
    margin: 0 20px; 
}
.footer 
{ 
    background-color: rgb(255, 80, 80); 
    color: black; 
    width: 100%; 
    text-align: center; 
    padding: 3px; 
    position: fixed; 
    bottom: 0; 
}


h1 
{ 
    color: rgb(11, 233, 218); 
    font-size: 80px; 
    margin: 20px; 
}
h2 
{ 
    font-weight: normal; 
    font-size: 35px; 
    margin: 25px; 
}
p 
{ 
    text-align: left; 
    font-size: 30px; 
}
.pics 
{ 
    text-align: center; 
}
.pics img 
{ 
    width: 400px; 
    height: 200px; 
    margin: 20px; 
}

```
## OUTPUT:

![alt text](KMSHakkim/restweb/static/home.png)
![alt text](KMSHakkim/restweb/static/menu.png)
![alt text](KMSHakkim/restweb/static/Admin.png)
![alt text](KMSHakkim/restweb/static/Contact.png)
## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
