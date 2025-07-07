# Introduction

Use these examples to get started with the integration and understanding the logic behind commands and messages.

# Integration

Integrating Chameleon is very easy. See [Integration](https://github.com/immersive-inc/docs/wiki/Chameleon-1-Integration/) chapter for more info.

## Basic setup

Use this template for adding support for commands and messages.

```html
<!DOCTYPE html>
<html lang="en">

  <head>

    <meta charset="utf-8" />
    <title>Chameleon Example</title>
    <script src="https://c.im.inc/scripts/postmessage.js"></script>

    <style>
    * { margin:0; padding:0; border:0; }
    #custom { position: absolute; top: 0px; bottom:0px; left:0px; right:0px; }
    #app { width:100%; height:100%; }
    </style>

  </head>

  <body>

    <div id="custom">
      <iframe id="app" src="https://ch.im.inc/?target=parent&app=custom"></iframe>
    </div>

    <script>

      // get messages
      function message(m,d={}) {
        // show layers panel when the app is loaded
        if(m==='app-ready') command('panel-layers')
      }

      // send commands
      function command(c) {
        // send command to app using post message method
        document.getElementById('app').contentWindow.postMessage({'command': c }, "*");
      }

    </script>

  </body>

</html>
```

## All inclusive

Use this template for custom header and own event listeners for commands and messages.

```html
<!DOCTYPE html>
<html lang="en">

  <head>

    <meta charset="utf-8" />
    <title>Chameleon Example</title>
    <meta name="description" content="Example how to use Chameleon" />
    <link rel="icon" type="image/png" href="https://c.im.inc/icon.png"/>
    <!--<script src="https://c.im.inc/scripts/postmessage.js"></script>-->

    <style>
    * { margin:0; padding:0; border:0; }
    button { padding: 5px; margin: 5px; }
    #header { display:flex; align-items:center; margin:5px; }
    #custom { position: absolute; top: 45px; bottom:0px; left:0px; right:0px; }
    #app { width:100%; height:100%; }
    </style>

  </head>

  <body>

    <div id="header">
      <img src="https://c.im.inc/icon.png" width="30">
      <button onclick="command('layer-add')">Add Layer</button>
      <button onclick="command('panel-layers')">Show Layers</button>
      <button onclick="command('tool-gradient')">Gradient Tool</button>
      <button onclick="command('image-canvas:1024:512')">Resize Canvas</button>
      <button onclick="command('app-style:apisave:background:black')">Style Save button</button>
    </div>

    <div id="custom">
      <iframe id="app" src="https://ch.im.inc/?target=parent&mode=dev"></iframe>
    </div>

    <script>

      // next 20 lines can be removed if you don't use messages, only commands
      // you can also remove the next 12 lines if you uncomment script tag above

      // add event listener for listening messages from chameleon
      if(window.addEventListener) window.addEventListener("message", onMessage, false);
      else if (window.attachEvent) window.attachEvent("onmessage", onMessage);

      // message receiver for chameleon, will pass it to message function
      function onMessage(e) {
        if (typeof(window[e.data.f]) == "function") {
          if(e.data.d) window[e.data.f].call(null, e.data.m, e.data.d);
          else window[e.data.f].call(null, e.data.m);
        }
      }

      // get messages from chameleon
      function message(m,d={}) {
        if(m==='app-ready') console.log('Chameleon is ready')
        else console.log(m,d);
      }

      // send commands to chameleon
      function command(c) {
        document.getElementById('app').contentWindow.postMessage({'command': c }, "*");
      }

    </script>

  </body>

</html>
```

As you can see, you can add any [Query Parameters](https://github.com/immersive-inc/docs/wiki/Chameleon-3-Query-Parameters) to the iframe url.

# Sending and receiving events in Chameleon

Here's a quick summary how Chameleon handles the messages and commands.

Chameleon is full of window.parent.postMessage calls, where it sends the message and the data to parent document.

Here is an example what is sends when the new layer is added: (it will also send the modified layers array with all the layer objects.

```javascript
window.parent.postMessage({ 'f': 'message', 'm': 'layer-add', 'd': { layers:[{...},{...}] } }, '*')
```

You can find the complete list of messages from [Messages](https://github.com/immersive-inc/docs/wiki/Chameleon-4-Messages) page.

Chameleon is also listening the messages received from your parent document and performing actions when it receives them:

```javascript
window.addEventListener('message', (e) => {
  if(e.data.command) {
    switch (e.data.command) {
      case 'layer-add': addNewLayer(); break
    }
  }
})
```

In some cases it will get the command parameters and send it to the method. Command "layer-add" doesn't have any parameters. It will always just add a new layer on top of the layer stack, that you can select, move or modify with other commands. But for ex. "layer-add-color:hex" has the hex color as parameter, so you can add a new layer with red color using "layer-add-color:ff0000" command. Read more from [Commands](https://github.com/immersive-inc/docs/wiki/Chameleon-3-Commands) page.