Welcome to the scriptKGS wiki!

## Ideas for future scripts
Chris [3d]I would like a script that instantly declines all undo attempts without even notifying me, and messages my opponent that I am running a modified client that will not even allow undos

cronin [-]aha! a worthy idea. thanks!

ericj [2k]I wish it was in the game setup. Undo policy: none, one, unlimited, whatever other ideas we could come up with

Chris [3d]I believe the first time I asked for that was like when this server was 6 months old

ericj [2k]Never, ask once, always ask maybe?

Chris [3d]would have saved a lot bad feelings and wasted games over the years
Chris [3d]"never" would be enough for me, but sure

hoesay [-]Create another option. One that will result in a popup window for the one requesting an undo. "Are you sure?". If they click "yes", it asks "Are you really sure?" etc.
hoesay [-]"You"re about to ask for an undo. This will give your opponent a popup window, which might be annoying. Are you sure you want to inconvenience them to correct for a mistake that was clearly your fault?"

```javascript
/* crappy alternate button - best would be to intercept the onclick of d[0]
but d[0].onclick = function(){var t...  already triggers the event */
var d = document.getElementsByClassName('GamePlayActions-undo');
d[0].style.width='1px';
d[0].innerText='';
/* d[0].parentElement.parentElement holds the buttons */
var b2 = document.createElement('button')
d[0].parentElement.parentElement.appendChild(b2)
b2.style.marginLeft = '-230px';
b2.textContent = 'Undo';
b2.style.background='yellow'; /* this looks crappy and unlike the other buttons */
var b2.onclick = function(){var t = confirm("Are you sure?");
if(t)t = confirm("Are you really sure?");
if(t)t = confirm("You're about to ask for an undo. This will give your opponent a popup window, which might be annoying. Are you sure you want to inconvenience them to correct for a mistake that was clearly your fault?");if(t){d[0].click()}else{return false}}
```

```javascript
var bs = document.getElementsByClassName('GameUndoPrompt-buttons');if(bs.length > 0)bs[0].getElementsByClassName('Button')[1].click();

var cs= document.getElementsByClassName('ChatMessageBar-input');
cs[0].parentElement.submit() // leads to site error
```

+

cumulative amount of undos for a given player

+

notification/alert when specified user(s) come online


+

~~probably not possible, but a small image preview after image links, like in Wikipedia~~
actually done... `expandimg.js`

+

keepalive script draft
```javascript
javascript:(function(){
function clickaway(){
if(document.getElementsByClassName('MainNav-account-trigger').length > 0)document.getElementsByClassName('MainNav-account-trigger')[0].click();
if(document.getElementsByClassName('MainNav-item').length > 0)document.getElementsByClassName('MainNav-item')[2].click();
};
setInterval( clickaway, 99000 );})();
```

+

sortable chat messages - make it possible to rearrange chat items by drag and drop

+

color picker for board background - see `https://www.w3schools.com/colors/colors_picker.asp`
```HTML
 <input type="color" id="html5colorpicker" onchange="clickColor(0, -1, -1, 5)" value="#ff0000" style="width:85%;">
```

```javascript
////////////////////////////////////////////////////////////////
var mt = document.getElementsByClassName('MainNav-tabs')[0]
gg = Object.assign(document.createElement('div'),{id:'myModal',innerText:""});
gg.style.position='fixed';
gg.style.zIndex ='1';
gg.style.left = '300px';
gg.style.top = '100px';
gg.style.backgroundColor = 'gray';
gg.style.width = '500px';
gg.style.height = '150px';
hh = Object.assign(document.createElement('input'),{type:'color',id:'html5colorpicker',value:'#ff00ff',style:'width:99%'});
hh.onchange="alert('changed');";
gg.appendChild(hh);
var bb = document.createElement('button');
gg.appendChild(bb);
gg.style.display = 'none';
mt.appendChild(gg);

/* var gsp = document.getElementsByClassName('GameScreen-players')[0];
gsp.onclick = function() {  gg.style.display = "block"; } */
var gb = document.getElementsByClassName('GameScreen-board')[0];
window.onclick = function(ev) { if (ev.target == gb.parentElement) gg.style.display = "block"; }
gg.onclick = function(ev) { gg.style.display = "none"; }

h2h = document.createElement('h2');
h2h.innerText= 'Pick a new board colour!';
h2h.align = 'center';
gg.appendChild(h2h);

/* actually setting the colour */
hh.addEventListener("change", function(ev){console.log(ev.target.value);document.getElementsByClassName('Board')[0].style.background=ev.target.value})

/* maybe do without the modal dialog? */
///////////////////////
```

+

rank stats for the current room (override "Contribute" or "Feedback" buttons?)

`mt.appendChild(bb);`

`👤[-][?]21k+ 20-19 18-17 16-15 14-13 12-11 10-9 8-7 6-5 4-3 2-1`

+

cronin [-]what do you think of this, eric - a "spoiler" feature in the chat-script? like <spoiler>the film ends with such and such scene!</spoiler>

ericj [2k]so you"d, say, click on it and reveal the text?

cronin [-]to be displayed like ████████ like in reddit

ericj [2k]high on the easy to implement side, pretty low value for kgs, honestly :)

cronin [-]earlier"s chat in the ECR contained some spoilers about the new show, and I thought wait a minute...

cronin [-]but it could be useful in a game chat, when posting a sequence (e.g. S1 S2 T1 T2 ...) it would allow other spectators to think about it

kindred [?]spoiler tag would be neat, but it wasn"t spoiler for me to point out the politics behind the show

ericj [2k]haha cue the argument. I see what you mean.
ericj [2k]suggesting a next move could be considered a spoiler

alfalfa [4k]or a wager

cronin [-]omg! or posting a move in chat and play a success! audio tune if it was the right guess

guess-the-move
play sound:
https://freesound.org/people/Mativve/sounds/391540/ (better)
https://freesound.org/people/Kastenfrosch/sounds/521949/
https://freesound.org/people/MattLeschuck/sounds/511484/ (subtle)

+

reorder userlist alphabetically (might be broken by an entering new user, though)

+

```
function givedonut(){var mt = document.getElementsByClassName('MainNav-tabs')[0];gg = Object.assign(document.createElement('div'));gg.style.position='fixed';gg.style.zIndex ='1';
gg.style.left = '100px';gg.style.top = '50px';gg.style.width = '500px';gg.style.height = '15px';hh = Object.assign(document.createElement('img'),{src:'https://thumbs.gfycat.com/BonyZealousCockatiel-small.gif',style:'width:99%'});hh.onclick=function(ev){mt.removeChild(gg);};gg.appendChild(hh);mt.appendChild(gg);}
```
```
javascript:(function(){function givedonut(){var mt = document.getElementsByClassName('MainNav-tabs')[0];gg = Object.assign(document.createElement('div'));gg.style.position='fixed';gg.style.zIndex ='1';
gg.style.left = '100px';gg.style.top = '50px';gg.style.width = '500px';gg.style.height = '15px';hh = Object.assign(document.createElement('img'),{src:'https://thumbs.gfycat.com/BonyZealousCockatiel-small.gif',style:'width:99%'});hh.onclick=function(ev){mt.removeChild(gg);};gg.appendChild(hh);mt.appendChild(gg);}window.kgs = {donut:0};d=function(){var li = document.getElementsByClassName('ChatMessages-item');
for(il2 = window.kgs.donut; il2 < li.length ; il2++){if(li[il2].children[0].children[1].innerText.includes('donut'))givedonut();};window.kgs = {donut: li.length-1};}d();setInterval(d, 1000);})();
```
```
li[il2].onmouseover=(function(qx,qy){return function(){crosshair(qx,qy);}})(qx,qy);
```

Agronski [8k]~'ALERT: Your opponent has escaped. Please remain calm.'

mongo [2k]and carry on playing

cronin [-]maybe with a nice siren :D

mongo [2k]flashing would be good

cronin [-]https://freesound.org/people/robpnicholson/sounds/511597

alfalfa [4k]could you make it so that the escaper's computer makes a fart sound,, so as to embarass him?

+

Michaelmas [-]cronin, make a plugin that reformats all chats into iambic pentameter!

AmyTS [?]make it happen, cronin.

AmyTS [?]we need you