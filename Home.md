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