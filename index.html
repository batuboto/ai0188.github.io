<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8" />
<title>PICK 3 Key Number</title>
<style>
  body {
    background-color: #000000;
    color: #ffffff;
    font-family: Arial, sans-serif;
  }
  h1 {
    color: red;
    text-align: center;
    font-size: 22px;
  }
  fieldset {
    border: 1px solid #888888;
    border-radius: 6px;
    margin: 10px auto;
    padding: 10px 15px;
    width: 90%;
    max-width: 650px;
    background-color: #111111;
  }
  legend {
    color: #ffcc00;
    font-weight: bold;
    padding: 0 6px;
  }
  .darkmtext { color: #dddddd; }
  input[type="text"], textarea {
    background-color: #222222;
    color: #00ff00;
    border: 1px solid #555555;
    border-radius: 4px;
    padding: 4px;
    font-family: monospace;
  }
  input[type="button"] {
    background-color: #333333;
    color: #ffffff;
    border: 1px solid #777777;
    border-radius: 4px;
    padding: 4px 10px;
    margin: 3px;
    cursor: pointer;
  }
  input[type="button"]:hover { background-color: #555555; }
  input[type="checkbox"] { margin-right: 4px; }
</style>
</head>
<body>

<h1>PICK 3 Key Number Wheel straight</h1>

<form name="LSForm">

  <fieldset>
    <legend>Key Number Entry</legend>
    <span class="darkmtext">Up to ten keys can be entered. You can use digits only once.</span><br><br>
    <span class="darkmtext">Keys:</span><br>
    <input type="text" name="Keys" size="21"><br>
    <input type="button" value="Clear Keys" onclick="LSClearField('Keys')">
    <input type="button" value="Paste Keys" onclick="LSPaste('Keys')">
  </fieldset>

  <fieldset>
    <legend>Number of Keys per selection</legend>
    <input type="checkbox" name="None">None
    <input type="checkbox" name="One" checked>One
    <input type="checkbox" name="Two" checked>Two
    <input type="checkbox" name="Three" checked>Three
  </fieldset>

  <fieldset>
    <legend>Number Type Selection</legend>
    <input type="checkbox" name="Singles" checked>Include Singles
    <input type="checkbox" name="Doubles">Include Doubles
    <input type="checkbox" name="Triples">Include Triples
  </fieldset>

  <fieldset>
    <legend>Wheel Results</legend>
    <textarea name="Output" rows="15" cols="61"></textarea><br>
    <input type="button" value="Clear Output" onclick="LSClearField('Output')">
    <input type="button" value="Copy Output" onclick="LSCopy('Output')">
    <input type="button" value="System Output" onclick="LSSystem()">
  </fieldset>

</form>

<script>
var LSSoftwareName = "PICK 3 Key Number Wheel straight";
var LSAllowed = "0123456789ABCDEFGIJKLMNOPQRSTUVWXYZ";
var LSKeys = "";
var LSKeysText = "";

function LSGet(name) { return document.LSForm.elements[name].value; }
function LSSet(name, val) { document.LSForm.elements[name].value = val; }
function LSClearField(name) { document.LSForm.elements[name].value = ""; }
function LSCheck(name) { return document.LSForm.elements[name].checked ? 1 : 0; }

function LSCopy(name) {
  var f = document.LSForm.elements[name];
  f.focus();
  f.select();
  try { document.execCommand("copy"); } catch(e) {}
}

function LSPaste(name) {
  var f = document.LSForm.elements[name];
  f.focus();
  try { document.execCommand("paste"); } catch(e) {
    alert("Paste tidak didukung browser. Silakan tekan Ctrl+V di kolom Keys.");
  }
}

function LSWheel() {
  var LSWork = LSSoftwareName + "\n";
  LSWork += "Input Information\n";
  LSWork += LSKeys.length + " Key(s): " + LSKeysText.replace(/, $/, "") + "\n";
  LSWork += "Filter Settings\n";

  var temp = "";
  ["None","One","Two","Three"].forEach(function(n){
    if (LSCheck(n)) temp += n + ", ";
  });
  LSWork += "Number of Keys per selection: " + temp.replace(/, $/, "") + "\n";

  temp = "";
  ["Singles","Doubles","Triples"].forEach(function(n){
    if (LSCheck(n)) temp += n + ", ";
  });
  LSWork += "Number type : " + temp.replace(/, $/, "") + "\n";
  LSWork += "Output Information\n";

  var counter = 0;
  var results = [];

  for (var i1=0; i1<10; i1++) {
    for (var i2=0; i2<10; i2++) {
      for (var i3=0; i3<10; i3++) {

        var type = 0;
        if (i2 === i1) type++;
        if (i3 === i1) type++;
        if (i3 === i2) type++;

        var num = 0;
        if (LSKeys.indexOf(i1) !== -1) num++;
        if (LSKeys.indexOf(i2) !== -1) num++;
        if (LSKeys.indexOf(i3) !== -1) num++;

        var typeOK =
          (type === 0 && LSCheck("Singles")) ||
          (type === 1 && LSCheck("Doubles")) ||
          (type === 3 && LSCheck("Triples"));

        var numOK =
          (num === 0 && LSCheck("None")) ||
          (num === 1 && LSCheck("One")) ||
          (num === 2 && LSCheck("Two")) ||
          (num === 3 && LSCheck("Three"));

        if (typeOK && numOK) {
          results.push("" + i1 + i2 + i3);
          counter++;
        }
      }
    }
  }

  LSWork += results.join(", ");
  LSWork += "\nNumbers [" + counter + "]\n2005-2008 WH";

  LSSet("Output", LSWork);
}

function LSSystem() {
  var data = LSGet("Keys");
  LSKeys = "";
  LSKeysText = "";
  var err = "";

  for (var i=0; i<data.length; i++) {
    var ch = data.substr(i,1);
    if (LSAllowed.indexOf(ch) > -1) {
      if (LSKeys.indexOf(ch) < 0) {
        LSKeys += ch;
        LSKeysText += ch + ", ";
      } else {
        err += "You entered " + ch + " more than once. ";
      }
    }
  }

  if (LSKeys.length < 1) err += "You did not enter any keys. ";
  if (LSKeys.length > 10) err += "You entered too many keys. ";

  if (err === "") {
    LSWheel();
  } else {
    alert(err + "Try again!");
  }
}
</script>

</body>
</html>
