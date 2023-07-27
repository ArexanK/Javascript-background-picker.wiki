## HTML code
```js
<!DOCTYPE html>
<html lang="eng">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Background Picker</title>
    <link rel="stylesheet" href="style.css" />
  </head>

  <h2>Background remote</h2>
  <body>
    <ul>
      <li id="purple"></li>
      <li id="green"></li>
      <li id="blue"></li>
      <li id="red"></li>
    </ul>

    <script src="script.js"></script>
  </body>
</html>
```

## Javascript

```js // These are eventListeners = listening to clicks below
// document = is the page rendering of HTML & CSS
// getElementById = get elements in the document that have a Id label
// onclick = when you click on it run the set of instructions (partyPurple, partyGreen, partyBlue functions below)

document.getElementById('purple').onclick = partyPurple
document.getElementById('green').onclick = partyGreen
document.getElementById('blue').onclick = partyBlue
document.getElementById('red').onclick = partyRed

// write instructions to make the elements above work (functions)
//document.querySelector('body') = go back to document(htm&css) and find(querySelector) the body(HTML page)
// style.backgroundcolor= give it a background color. 
// same above but find(querySelector) in the body(HTML page ) and style.color= make font white
function partyPurple() {
    document.querySelector('body').style.backgroundColor = 'rgba(241, 63, 247, 1)' //color purple background
    document.querySelector('body').style.color = 'white' // color font white
}

function partyGreen() {
    document.querySelector('body').style.backgroundColor = 'rgba(0, 253, 81, 1)' //color green background
    document.querySelector('body').style.color = 'white' // color font white
}

function partyBlue() {
    document.querySelector('body').style.backgroundColor = 'rgba(0, 254, 255)' //color blue background
    document.querySelector('body').style.color = 'white' // color font white
}

function partyRed() {
    document.querySelector('body').style.backgroundColor = 'rgba(255, 0, 0)' //color background red
    document.querySelector('body').style.color = 'white' // color font white

}
```
<img width="1166" alt="Screenshot 2023-07-27 at 14 17 54" src="https://github.com/ArexanK/Javascript-mini-practice-projects/assets/94745953/5bf47726-3c98-4d9b-bdfd-16ff6e59ec02">

<img width="1006" alt="Screenshot 2023-07-27 at 14 18 40" src="https://github.com/ArexanK/Javascript-mini-practice-projects/assets/94745953/7c0510f1-ec7f-44c8-8e67-c74f0d7a88d4">

<img width="1020" alt="Screenshot 2023-07-27 at 14 18 23" src="https://github.com/ArexanK/Javascript-mini-practice-projects/assets/94745953/4bb9e838-8716-48ec-b647-c6b7b8e3b93a">

<img width="1060" alt="Screenshot 2023-07-27 at 14 19 00" src="https://github.com/ArexanK/Javascript-mini-practice-projects/assets/94745953/732512e7-c9c9-4cdf-a86f-01cdb1073992">
