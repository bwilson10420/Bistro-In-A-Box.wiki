<html lang="en" style="
    background-image: linear-gradient(45deg, green, transparent);
"><head>
  <title>Bistro in A Box</title>
  <!--
         Brandi Wilson Independent Web Page
         Filename: about us.html

         Author:   Brandi Wilson
         Date:     11/24/2020
         HTML5 and CSS3 Illustrated, Independent Project
      -->
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <script src="modernizr.custom.62074.js"></script>
  <link rel="stylesheet" href="about us.css">
    </head>
   <body>
      <div class="container">
         <p class="topnav" id="myTopnav"><a href="#contentstart">About Us</a></p><div id="div1"> Feel the wonderful Bernie culture!</div><br>
  <p>
  Video courtesy of
  <a href="https://www.BerniesBistro.org/" target="_blank">Bernie's Bistro</a>.
</p>
<button onclick="getPlaySpeed()" type="button">What is the playback speed?</button>
<button onclick="setPlaySpeed()" type="button">Set video to be play in slow motion</button><br>

<video id="myVideo" width="320" height="176" controls="">
  <source src="mov_bbb.mp4" type="video/mp4">
  <source src="mov_bbb.ogg" type="video/ogg">
  Your browser does not support HTML5 video.
</video>
<audio controls="">
  <source id="mySource" src="horse.mp3" type="audio/mpeg">
  <source src="horse.ogg" type="audio/ogg">
Your browser does not support the audio element.
</audio>
<button type="button" onclick="myFunction()">Let's chat!</button>
<p id="demo1"></p>
<p id="demo2"></p>
<button id="myBtn">What is the date and time for today?</button>
<p id="p1">What are thinking about getting?</p>
<p id="p2">I can't choose!</p>


<p id="demo"></p></body></html>