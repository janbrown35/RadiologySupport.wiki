http://janmountain.centralus.cloudapp.azure.com/mod5/index.html
<!DOCTYPE html>
<html>
  <head>
    <title>Radiology Support Unite Home Page</title>
    <meta charset=utf-8>
    <link href="style-3dh.css" rel="stylesheet" type="text/css">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style type="text/css">

figure {float:left; margin:15 20px 0 0;}
</style>
    <!--[if lte IE 8]>
		<script src="html5.js">
    </script>
		<![endif]-->
  </head>
  <body>

    <div id="wrapper">
      <div id="logo">
        <img src="RSA logo.JPG"  alt="RSA logo"></div>
    <div id="header">
      <div id="headertext"><h1>Radiology Support Unite</h1></div>
    </div>
      <div id="content">
      <nav>
          <ul>
              <li class="btn"><a href="page2.html">Tips Blogs and Forums</a></li>
              <li class="btn"><a href="page3.php">Events and Education</a></li>
              <li class="btn"><a href="page4.html">Student</a></li>
              <li class="btn">Search</li>
              <li class="btn">Contact Us</li>
            </ul>
        </nav>
        </div>
      </div>
<br class="clear">
          <figure>
            <img src="RSA%20team.jpg" alt="RSA Team" width="250" height="307">
          </figure>
<br class="clear">
<div id="midcol-left"><p>Radiology support is a team effort.  It is information
  technology and radiology working together. teams consisting of Radiolog Support  Analysts,
  PACS Administrators and Health Technology Management working with Radiology Technologists and
  Radiologists to care for the patient.</p>

</div>
          <figure>
              <img src="digitalimage.jpg" alt="digital image" width="250" height="280">
            </figure>
            <br class="clear">
            <figure>
              <img src="PACS.JPG" alt="PACS diagram" width="250" height="280">
            </figure>

            <br class="clear">
              </div>
          <div id="right-column">
            </div>

      </div>
      </div><!--end of content div-->
      <br class="clear">

      <div id="footer"></div>
      <div id="footer=text"></div>
    <div id="bottom-nav">
      <div class="nav-btn"><a href="index.html">Home Page</a></div>
      <div class="nav-btn">Copyright</div>
      <div class="nav-btn">Privacy</div>
      <div class="nav-btn">Legal</div>
            </div>
  </div>

    </body>
  </html>
linked to CSS Stylesheet
/*Make images responsive*/
img {max-width: 100%;}
/*set basic styles for all viewports*/
body {background:#cdbfeb;}
#wrapper {margin:auto; max-width:1200px; min-width:980px; background:#a988ec;
border:10px white solid; font-size:medium;}
header,nav,article,section,figure,footer { display:block;}
header {margin-top:-5px; border-bottom:5px white solid; height:50px;}
h1 {margin-top:15px; text-align: center; font-size:250%; color:black;
font-weight:bold; min-width:320px;}
h2 {font-size:150%; text-align:center; margin-left: 30px; min-width: 320px;}
h3 {font-size:150%; text-align:left;}
#right-header-text {
  font-size: 200%;
  text-align: right;
  font-weight: bold;
  padding-bottom: 5px;
  padding-right: 15px;
  }
p {font-size:120%; text-align:center;}
a {font-size:120%; text-decoration: none;}
/*add a left col*/
#leftcol {float:left; width:150px;}
#rightcol {float:right; width:150px; height:190px;}
#midcol {margin-left:155px; margin-right:155px;}
br.clear {clear:both}
#midcol-left {float:left; width:46%; font-weight:bold;}
#midcol-right {float:right; width:50%; font-weight:bold;}
/*set horizontal button menu*/
nav ul {float:left; width:1000px; height:40px; margin-left:100px;
text-align:center; padding-left:0;list-style-type:none;}
/*set general horizontal menu button styles*/
nav ul li {display:inline-flex;}
li.btn {width:150px; line-height:1; margin-bottom:10px; margin-right:10px;
text-align:left; padding: 10px 10px;}
/* set general access (anchor) styles */
li.btn a {display:inline-flex; width:130px; color:black; font-family:arial;
font-size:100%; font-weight:bold; text-decoration:none;}

/* mouseout (default) */
li.btn a {background: #a988ec; border:4px outset white;}
/* mouseover */
li.btn a:hover {background:#0A4ADF; border:4px outset #8ABAFF;}
/* mousedown */
li.btn a:active {background:#AECBFF; border:4px inset #AECBFF; }

#footer {
  min-height: 100px;
  display:inline;
  }
#footer-text {
  font-size: 28px;
}
#bottom-nav {
  display:flex;
  background-color: gray;
  justify-content: space-around;
}
.nav-btn {
   display:inline-flex; width:115px; color:black; font-family:arial;
  font-size:100%; font-weight:bold; text-decoration:none; text-align: center;
}
@media only screen and (max-width: 768px) {
#header {
    min-width: 400px;
      }
  #header-text {
  min-width: 400px;
  }
  #right-head-text {
    min-width: 400px;
  }
  ul {margin-left:0px; font-size: x-large;}
  li {margin-bottom: 2px;}
  #top-nav {
    min-width: 240px;
  }
  #nav-btn {
    font-size: 11px;
    display flex;
}
p {font-size: 200%}
img {
  diplay: 100%;
  padding: 0;
}
#midcol-left {float:left;
width:150%; font-weight: bold; font-size: large;}
#midcol-right {float:right; width:80%; font-weight:bold;}
#right-column {
  display:inline;
}
#left-column {
  display: inline;
}

#bottom-nav {
  display: none;
}
#footer {
  display: none;
}
#footer-text {
  display: none;
}


