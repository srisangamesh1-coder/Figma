# Ex08 Event Registration Web Application
## Date:

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
## Home Page

### index.html

```html
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css">
    <link rel="stylesheet" href="style.css">
  </head>
  <body>
    <div class="home-page">
      <div class="rectangle"></div>
      <div class="text-wrapper">SPORTS DAY EVENT</div>
      <img class="SEC-logo" src="img/SEC-logo-1-1.png" />
      <div class="div">LOGIN</div>
      <div class="rectangle-2"></div>
      <div class="text-wrapper-2">REGISTER</div>
      <img class="SAVEETHA-ENGINEERING" src="img/SAVEETHA-ENGINEERING-COLLEGE.png" />
    </div>
  </body>
</html>

```

### globals.css

```css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-SemiBold", "weight": "600", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-SemiBold";
  src: local("Inter-SemiBold");
}

```

### style.css

```css
.home-page {
  background-color: #ee9d9d;
  width: 100%;
  min-width: 440px;
  min-height: 956px;
  position: relative;
}

.home-page .rectangle {
  top: 620px;
  background-color: #ee9d9d;
  border: 1px solid;
  border-color: #757575;
  position: absolute;
  left: calc(50.00% - 184px);
  width: 368px;
  height: 54px;
  border-radius: 2px;
}

.home-page .text-wrapper {
  position: absolute;
  top: 128px;
  left: 36px;
  width: 368px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #161616;
  font-size: 36px;
  text-align: center;
  letter-spacing: 0;
  line-height: 44px;
}

.home-page .SEC-logo {
  position: absolute;
  top: 235px;
  left: 74px;
  width: 292px;
  height: 292px;
  aspect-ratio: 1;
}

.home-page .div {
  position: absolute;
  top: 635px;
  left: calc(50.00% - 184px);
  width: 368px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #161616;
  font-size: 16px;
  text-align: center;
  letter-spacing: 0;
  line-height: 24px;
}

.home-page .rectangle-2 {
  top: 688px;
  background-color: #161616;
  position: absolute;
  left: calc(50.00% - 184px);
  width: 368px;
  height: 54px;
  border-radius: 2px;
}

.home-page .text-wrapper-2 {
  position: absolute;
  top: 703px;
  left: calc(50.00% - 184px);
  width: 368px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #ee9d9d;
  font-size: 16px;
  text-align: center;
  letter-spacing: 0;
  line-height: 24px;
}

.home-page .SAVEETHA-ENGINEERING {
  position: absolute;
  top: 101px;
  left: 109px;
  width: 222px;
  height: 10px;
}

```

---

## Events Page

### index.html

```html
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css">
    <link rel="stylesheet" href="style.css">
  </head>
  <body>
    <div class="events-page">
      <div class="text-wrapper">Sports Day Events</div>
      <div class="CRICKET-BADMINTON">#CRICKET<br />#BADMINTON<br />#VOLLEY BALL<br />#100 MTS<br />#200MTS<br />#400MTS<br />#4-100 RELAY</div>
    </div>
  </body>
</html>

```

### globals.css

```css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Medium", "weight": "500", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-Medium";
  src: local("Inter-Medium");
}

```

### style.css

```css
.events-page {
  background-color: #8f9ee7;
  width: 100%;
  min-width: 440px;
  min-height: 956px;
  position: relative;
}

.events-page .text-wrapper {
  position: absolute;
  top: 98px;
  left: 36px;
  width: 368px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #161616;
  font-size: 34px;
  letter-spacing: 0;
  line-height: 42px;
}

.events-page .CRICKET-BADMINTON {
  position: absolute;
  top: calc(50.00% - 314px);
  left: 36px;
  width: 324px;
  font-family: "Inter-Medium", Helvetica;
  font-weight: 500;
  color: #161616;
  font-size: 16px;
  letter-spacing: 0;
  line-height: 36px;
}

```

---

## Registration Page

### index.html

```html
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css" />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="registration-page">
      <div class="text-wrapper">Event Registration Form</div>
      <div class="rectangle"></div>
      <div class="div"></div>
      <div class="text-wrapper-2">Register Number</div>
      <div class="rectangle-2"></div>
      <div class="text-wrapper-3">Full Name</div>
      <div class="text-wrapper-4">Events to Register</div>
      <div class="rectangle-3"></div>
      <div class="text-wrapper-5">REGISTER</div>
    </div>
  </body>
</html>

```

### globals.css

```css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-SemiBold", "weight": "600", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-SemiBold";
  src: local("Inter-SemiBold");
}

```

### style.css

```css
.registration-page {
  background-color: #d6a0e8;
  width: 100%;
  min-width: 440px;
  min-height: 956px;
  position: relative;
}

.registration-page .text-wrapper {
  position: absolute;
  top: 98px;
  left: 36px;
  width: 368px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #161616;
  font-size: 30px;
  letter-spacing: 0;
  line-height: 40px;
}

.registration-page .rectangle {
  top: 208px;
  left: 36px;
  height: 52px;
  background-color: #d6a0e8;
  border: 1px solid;
  border-color: #757575;
  position: absolute;
  width: 368px;
  border-radius: 2px;
}

.registration-page .div {
  top: 310px;
  left: 36px;
  height: 52px;
  background-color: #d6a0e8;
  border: 1px solid;
  border-color: #757575;
  position: absolute;
  width: 368px;
  border-radius: 2px;
}

.registration-page .text-wrapper-2 {
  position: absolute;
  top: 280px;
  left: 36px;
  width: 368px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #161616;
  font-size: 15px;
  letter-spacing: 0;
  line-height: 22px;
}

.registration-page .rectangle-2 {
  top: 412px;
  left: 36px;
  height: 52px;
  background-color: #d6a0e8;
  border: 1px solid;
  border-color: #757575;
  position: absolute;
  width: 368px;
  border-radius: 2px;
}

.registration-page .text-wrapper-3 {
  position: absolute;
  top: 178px;
  left: 36px;
  width: 368px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #161616;
  font-size: 15px;
  letter-spacing: 0;
  line-height: 22px;
}

.registration-page .text-wrapper-4 {
  position: absolute;
  top: 382px;
  left: 36px;
  width: 368px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #161616;
  font-size: 15px;
  letter-spacing: 0;
  line-height: 22px;
}

.registration-page .rectangle-3 {
  top: 504px;
  left: calc(50.00% - 184px);
  height: 54px;
  background-color: #161616;
  position: absolute;
  width: 368px;
  border-radius: 2px;
}

.registration-page .text-wrapper-5 {
  position: absolute;
  top: 519px;
  left: calc(50.00% - 184px);
  width: 368px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #d6a0e8;
  font-size: 16px;
  text-align: center;
  letter-spacing: 0;
  line-height: 24px;
}

```

---

## Contact Page

### index.html

```html
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css" >
    <link rel="stylesheet" href="style.css" >
  </head>
  <body>
    <div class="contact-page"><div class="text-wrapper">Thank You</div>
<p class="div">We are all eagerly waiting for your participation in the sports events</p>
<div class="text-wrapper-2">Contact us</div>
<p class="email-id"><span class="span">Email-Id<br /></span>
<span class="text-wrapper-3">srisangavesh@studentinsaveetha.ac.in<br /><br /></span>
<span class="span">Phone no.<br /></span>
<span class="text-wrapper-3">9999999999</span></p></div>
  </body>
</html>

```

### globals.css

```css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-SemiBold", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-SemiBold";
  src: local("Inter-SemiBold");
}

```

### style.css

```css
.contact-page {
  background-color: #a1dd95;
  width: 100%;
  min-width: 440px;
  min-height: 956px;
  display: flex;
  flex-direction: column;
}

.contact-page .text-wrapper {
  margin-left: 36px;
  width: 368px;
  height: 42px;
  margin-top: 98px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #161616;
  font-size: 34px;
  letter-spacing: 0;
  line-height: 42px;
}

.contact-page .div {
  height: 56px;
  width: 368px;
  align-self: center;
  margin-top: 14px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #161616;
  font-size: 19px;
  letter-spacing: 0;
  line-height: 28px;
}

.contact-page .text-wrapper-2 {
  margin-left: 36px;
  width: 324px;
  height: 30px;
  margin-top: 46px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #161616;
  font-size: 22px;
  letter-spacing: 0;
  line-height: 30px;
}

.contact-page .email-id {
  margin-left: 36px;
  width: 368px;
  height: 115px;
  margin-top: 15px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 400;
  color: #161616;
  font-size: 16px;
  letter-spacing: 0;
  line-height: 23px;
}

.contact-page .span {
  font-weight: 600;
}

.contact-page .text-wrapper-3 {
  font-family: "Inter-Regular", Helvetica;
}

```

## OUTPUT:
<img width="987" height="555" alt="WhatsApp Image 2026-12-19 at 10 31 41 PM" src="https://github.com/user-attachments/assets/2c2edd5a-e6a7-4b43-ab34-3accf51ad203" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
