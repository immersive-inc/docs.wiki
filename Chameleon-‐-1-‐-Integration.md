# Introduction

Chameleon is very easy to integrate with any web application or website. Easiest way is to use the <iframe> tag. Just add iframe-tag to body of your html:

```html
<iframe id="app" src="https://ch.im.inc"></iframe>
```

## Customization

Use any of the query parameters and commands to customize it to your needs. You can save all the settings to your reserved app using the app parameter. Read more from the next chapter: [Query Parameters](https://github.com/immersive-inc/docs/wiki/Chameleon-2-Query-Parameters)

```html
<iframe id="app" title="My Custom Studio" src="https://ch.im.inc?app=custom"></iframe>
```

## Placement

If you want to show your own navigation menu or banner, you might want to use div around to control the size of the element.

```html
<div style="position:absolute;top:64px;left:0px;right:0px;bottom:0px">
  <iframe id="app" title="My Custom Studio" src="https://ch.im.inc?app=studio"></iframe>
</div>
```

Tip: You might want to modify the iframe element styles to fit the parent div without any borders or margins. 

```css
iframe { width:100%; height:100%; margin:0; padding:0; border:0; vertical-align:bottom; display:block; }
```

## Query parameters

[Query parameters](https://github.com/immersive-inc/docs/wiki/Chameleon-2-Query-Parameters) allow you to initialize the application with your own settings. You can change how the app looks, which tools are available, what are the default values, change the image parameters and much more.

[See complete list of query parameters](https://github.com/immersive-inc/docs/wiki/Chameleon-2-Query-Parameters)

## Commands

With [commands](https://github.com/immersive-inc/docs/wiki/Chameleon-3-Commands), you can send messages to app run time. Command is a postMessage call with Javascript from another window, tab or document, to tell the app to perform actions. You can control the image, layers, effects, undo history and almost everything that is inside your app.

[See complete list of commands](https://github.com/immersive-inc/docs/wiki/Chameleon-3-Commands)

## Messages

[Messages](https://github.com/immersive-inc/docs/wiki/Chameleon-4-Messages) are calls from the app to outside listeners, like the parent document.

[See complete list of messages](https://github.com/immersive-inc/docs/wiki/Chameleon-4-Messages)

## Examples

Check out our [examples](https://github.com/immersive-inc/docs/wiki/Chameleon-5-Examples) how to get started with the integration.