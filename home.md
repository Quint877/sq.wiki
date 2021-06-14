![](https://quint4.webnode.nl/_files/200000049-1a79d1a79f/quint-1.PNG)
# welkom bij studio quint
## hier vind u alles van de studio
### zelfs de downloads
`<head>
<style>
.particle { width:8px; height:8px; background-color:red; }
</style>

<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.7.1/jquery.min.js"></script>
<script>
/**
*  Explosion plugin for jQuery. Originally developed by Emanuele Feronato, (c) 2014
*  Adapted and improved by Ben's Hobbyhoekje -- Ben Boukes (c) 2016
**/

(function($){
  $.fn.explosion = function(options){
    var settings = $.extend({              
      particleClass: "particle",
      origin: {x:0,y:0},
      particles: 100,
      radius: 200,
      complete: function() {}
    },options);

    return this.each(function() {
      for(i=0;i<settings.particles;i++){
        var particle = $("<div />").addClass(settings.particleClass);
        $(particle).css("position","absolute");
        $(this).append($(particle));
        $(particle).offset({
          top:settings.origin.y-$(particle).height()/2,
          left:settings.origin.x-$(particle).width()/2
        });
        $(particle).animate({
          "margin-top": (Math.floor(Math.random()*settings.radius)-settings.radius/2)+"px",
          "margin-left": (Math.floor(Math.random()*settings.radius)-settings.radius/2)+"px",
          "opacity": 0 },
          { "duration": Math.floor(Math.random()*1000)+1000,
            "complete": function (){
              $(this).remove();
            }
          }
        );
      }
      settings.complete.call(this);
    });
  };
}(jQuery));</script>
</head>
<body>
<script>
$(document).ready(function() {
  $(document).click(function(e) {
    var xClick = e.clientX + window.pageXOffset;
    var yClick = e.clientY + window.pageYOffset;
    $("body").explosion({
      origin:{
        x:xClick,
        y:yClick
      },
      particleClass:"particle"
    });
  });
});
</script>
</body>
<head>
   <style>
[data-player] {
  width: 80%;
  font-size: 1em;
  padding:20px 10px;
  border:3px inset cyan;
  background:#dfd;
}
[data-player] > * {
  padding: .5em;
  border: 2px outset red;
  cursor: pointer;
  font-size: 1.2em;
  font-weight:bold;
}
[data-player] > *:last-child {
  display: inline;
  border: 0;
  width: 100%;
  font-size:1em;
  font-weight:bold;
  cursor: default;
}
.info {
  font-weight: normal;
  font-size: 1em;
  padding-left:10px;
  border:0;
  cursor: default;
}
</style>
<script>
var playlist = [
  {"title":"Sultan + Shepard feat. Nadia Ali IRO","url":"Almost_Home_60.mp3"},
  {"title":"Mariah Care","url":"Anitas_Dance_60.mp3"},
     {"title":"Ben Böhmer & Koelle","url":"Mountain_Rain_60.mp3"},
  {"title":"Patrice Rushen","url":"Dixie Jubilee_60.mp3"},
  {"title":"bonfire","url":"Say_Goodbye_60.mp3"},
  {"title":"Stephen Bishop","url":"Winding_Stream_60.mp3"}
];
</script>
<script>
var audio = new Audio(playlist[0].url);
audio.loop = true; // Muziek wordt steeds herhaald

var playing = 0;   // index van het nummer dat wordt gespeeld

window.addEventListener("load", function(){
//  document.querySelector("[data-player] *:last-child").innerText = playlist[ playing ].title;

  document.querySelector("#play").addEventListener("click", function(){
    document.querySelector("[data-player] *:last-child").innerText = playlist[ playing ].title;
    audio.play();
  });

  document.querySelector("#pause").addEventListener("click", function(){
    // Deze knop werkt alleen als de speler aan staat
    if (document.querySelector("[data-player] *:last-child").innerText == "--") return;

    if (audio.paused) return;  // Pauzeknop meer dan 1x indrukken heeft geen zin
    audio.pause();
    document.querySelector("[data-player] *:last-child").innerText = "(Afspelen is gepauzeerd)";
  });

  document.querySelector("#back").addEventListener("click", function(){
    // Deze knop werkt alleen als de speler aan staat
    if (document.querySelector("[data-player] *:last-child").innerText == "--") return;

    if (playing > 0) playing--
    else playing = playlist.length-1;
    audio.src = playlist[ playing ].url;
    this.parentNode.querySelector("*:last-child").innerText = playlist[ playing ].title;
    audio.play()
  });

  document.querySelector("#next").addEventListener("click", function(){
    // Deze knop werkt alleen als de speler aan staat
    if (document.querySelector("[data-player] *:last-child").innerText == "--") return;

    if (playing < playlist.length-1) playing++
    else playing = 0;
    audio.src = playlist[ playing ].url;
    this.parentNode.querySelector("*:last-child").innerText = playlist[ playing ].title;
    audio.play()
  });
});</script>
</head>
<body>
   <div data-player="music">
  <span id="back" title="Vorige">&laquo;</span>
  <span id="pause" title="Pauze">||</span>
  <span id="play" title="Afspelen">&gt;</span>
  <span id="next" title="Volgende">&raquo;</span>
  <span class="info">Track titel: </span><span id="title">--</span>
</div>
<ol t�pe="1">De playlist bevat onderstaande nummers:
  <li>Sultan + Shepard feat. Nadia Ali IRO</li>
  <li>Mariah Care</li>
  <li>Ben Böhmer & Koelle</li>
  <li>Patrice Rushen</li>
  <li>
Bonfire</li>
  <li>Stephen Bishop</li>
</ol>


</body>`