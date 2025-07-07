# Introduction

Query parameters allow you to initialize the application with your own settings. You can change how the app looks, which tools are available, what are the default values, change the image parameters and much more.

Using query parameters is very easy. You will just add the options for the url using question mark (?) and following the parameters and values you want to use separated with equal sign (=). You can combine different parameters, separating them with ampersand symbol (&).

If you want to open the default tool with HD sized (1920x1080 pixels) image with a transparent background, use width height and bg parameters.

Example: https://ch.im.inc/?width=1920&height=1080&bg=00000000

Example: https://ch.im.inc/?width=1920&height=1080&bg=00000000

![Using query parameters](https://c.im.inc/images/chameleon/query-parameters.png)

# Parameters

## app

The easiest way to get started is to create your own app and use our wysiwyg (what you see is what you get) editor to pick the parameters. You can create as many apps you want and you will get an unique id for all the apps.

Then, just use your app id to load all the query parameters and other settings directly from the cloud.

Example: https://ch.im.inc/?app=kuusamo

Example: https://ch.im.inc/?app=kuusamo

## assist

Default drawing assists to be on at start separated with semicolon (;).

Possible values: spinner, gravity, symmetry, perspective and livestroke.

Example: https://ch.im.inc/?assist=spinner;gravity

Example: https://ch.im.inc/?assist=spinner;gravity

## backup

Application takes a backup after 3 seconds when there are no actions from the user.

Backup defaults to true, so you can disable it by setting it to false.

Example: https://ch.im.inc/?mode=dev&backup=false

Example: https://ch.im.inc/?mode=dev&backup=false

## beta

Use beta=true for accessing all the latest features that are available for testing.

Don’t use beta=true for production, we might test new features that are not tested properly.

[Contact us](mailto:support@immersive.inc) for new feature ideas. 

Example: https://ch.im.inc/?mode=dev&beta=true

Example: https://ch.im.inc/?mode=dev&beta=true

## bg

Background color of the image. Hex value without hash (#).

Supports 8-digit RRGGBBAA values with alpha transparency.

Example: https://ch.im.inc/?mode=dev&bg=FF3333AA

Example: https://ch.im.inc/?mode=dev&bg=FF3333AA

## blend

Blending mode for the active layer at start. Default value “normal”.

Possible values: [normal](https://ch.im.inc/?mode=dev&blend=default), [screen](https://ch.im.inc/?mode=dev&blend=screen), [add](https://ch.im.inc/?mode=dev&blend=add), [overlay](https://ch.im.inc/?mode=dev&blend=overlay), [darken](https://ch.im.inc/?mode=dev&blend=darken), [lighten](https://ch.im.inc/?mode=dev&blend=lighten), [difference](https://ch.im.inc/?mode=dev&blend=difference),
[negate](https://ch.im.inc/?mode=dev&blend=negate), [multiply](https://ch.im.inc/?mode=dev&blend=multiply), [exclude](https://ch.im.inc/?mode=dev&blend=exclude), [hardlight](https://ch.im.inc/?mode=dev&blend=hardlight), [softlight](https://ch.im.inc/?mode=dev&blend=softlight), [pinlight](https://ch.im.inc/?mode=dev&blend=pinlight) and [layermask](https://ch.im.inc/?mode=dev&blend=layermask).

Example: https://ch.im.inc/?mode=dev&blend=multiply

Example: https://ch.im.inc/?mode=dev&blend=multiply

## brush

Default (starting) brush id. Default value is 1001 (pencil).

Possible values: [1001](https://c.im.inc/images/brushes/pencils/pencil.png), [1002](https://c.im.inc/images/brushes/pencils/sharp_pencil.png), [1003](https://c.im.inc/images/brushes/pencils/ballpoint.png), [1004](https://c.im.inc/images/brushes/pencils/dirtypen.png), [1005](https://c.im.inc/images/brushes/pencils/marker.png), [1006](https://c.im.inc/images/brushes/pencils/felttip.png), [1007](https://c.im.inc/images/brushes/pencils/ink.png), [2001](https://c.im.inc/images/brushes/brushes/classic_brush.png), [2002](https://c.im.inc/images/brushes/brushes/oil.png), [2003](https://c.im.inc/images/brushes/brushes/charcoal.png), [2004](https://c.im.inc/images/brushes/brushes/zensand.png), [2005](https://c.im.inc/images/brushes/brushes/plain_sharp.png), [2006](https://c.im.inc/images/brushes/brushes/plain_soft.png), [2007](https://c.im.inc/images/brushes/brushes/airbrush.png), [2008](https://c.im.inc/images/brushes/brushes/reflections.png), [3001](https://c.im.inc/images/brushes/multicolor/red.png), [3002](https://c.im.inc/images/brushes/multicolor/green.png), [3003](https://c.im.inc/images/brushes/multicolor/blue.png), [3004](https://c.im.inc/images/brushes/multicolor/orange.png), [3005](https://c.im.inc/images/brushes/multicolor/oceanic.png), [3006](https://c.im.inc/images/brushes/multicolor/lime.png), [3007](https://c.im.inc/images/brushes/multicolor/dusk.png), [3008](https://c.im.inc/images/brushes/multicolor/dawn.png), [3009](https://c.im.inc/images/brushes/multicolor/over_the_rainbow.png), [3010](https://c.im.inc/images/brushes/multicolor/fire_stripes.png), [3011](https://c.im.inc/images/brushes/multicolor/licorice.png), [3012](https://c.im.inc/images/brushes/multicolor/soft_rubber.png), [3013](https://c.im.inc/images/brushes/multicolor/sunflower.png), [3014](https://c.im.inc/images/brushes/multicolor/rose.png), [3015](https://c.im.inc/images/brushes/multicolor/bluebird.png), [4001](https://c.im.inc/images/brushes/texture/gut_feel.png), [4002](https://c.im.inc/images/brushes/texture/tissue.png), [4003](https://c.im.inc/images/brushes/texture/sponge.png), [4004](https://c.im.inc/images/brushes/texture/smoky_plasma.png), [4005](https://c.im.inc/images/brushes/texture/mosaic_tile.jpg), [4006](https://c.im.inc/images/brushes/texture/grass.jpg), [4007](https://c.im.inc/images/brushes/texture/pool.jpg) and [4008](https://c.im.inc/images/brushes/texture/roots.jpg).

Example: https://ch.im.inc/?mode=dev&brush=1007

Example: https://ch.im.inc/?mode=dev&brush=1007

## brushsize

Brush size at start. Default value is 15. Minimum size is 1 and maximum is 512. New Tatami minimum 1, maximum 100.

Example: https://ch.im.inc/?mode=dev&brushsize=100

Example: https://ch.im.inc/?mode=dev&brushsize=50

## buttons

Landing page buttons if the welcome screen is in use (see [welcome](https://docs.google.com/document/d/1ne3OScYnI2Aadeh35VKTCRSqZ7m3XSJtNLe7GWvPIgc/edit#heading=h.y3qcskpmvink) parameter).

Default value is “Start Painting;Open Image:image;Try Coloring:color”.

The maximum amount for landing page buttons is 3 and the buttons should be separated with a semicolon (;). Not defined buttons will be hidden.

If you want to add a special action, you can do that by separating the button name and action with colon (:). Possible values for the action are link (starting with http or https), image (imports image to layer), color (opens coloring landing) or any supported app command (see commands sections from this document).

Example: https://ch.im.inc/?welcome=true&buttons=Custom%20Button

Example: https://ch.im.inc/?welcome=true&buttons=Custom%20Button

## cdn

CDN url where to load assets and styles. Defaulting empty string.

Example: https://ch.im.inc/?mode=dev&cdn=https://c.im.inc/

Example: https://ch.im.inc/?mode=dev&cdn=https://c.im.inc/

## cloud

Possibility to disable cloud features. It will hide cloud saving and will not open the user login panel at start if the user is not logged in.

Example: https://ch.im.inc/?mode=dev&cloud=false

Example: https://ch.im.inc/?mode=dev&cloud=false

## color

Brush color at start. Hex value without hash (#). 6-digit RGB hex: “RRGGBB”.

Example: https://ch.im.inc/?mode=dev&color=FF3333

Example: https://ch.im.inc/?mode=dev&color=FF3333

## commands

Commands separated with semicolon (;) that will be executed after initialisation. You can chain up to 100 commands. See [commands](https://docs.google.com/document/d/1ne3OScYnI2Aadeh35VKTCRSqZ7m3XSJtNLe7GWvPIgc/edit#heading=h.shgm4bando64) section for more details.

Example: https://ch.im.inc/?mode=dev&commands=ai-instruct

Example: https://ch.im.inc/?mode=dev&commands=ai-instruct

## content

Html content for the welcome page. Will be added after the hero screen.

Can be also a link (starting with http or https) where the content is loaded from.

Example: [https://ch.im.inc/?welcome=true&content=Hello World](https://ch.im.inc/?welcome=true&content=Hello%20World)

Example: [https://ch.im.inc/?welcome=true&content=Hello World](https://ch.im.inc/?welcome=true&content=Hello%20World)

## desc

Landing page description for the welcome page (see [welcome](https://docs.google.com/document/d/1ne3OScYnI2Aadeh35VKTCRSqZ7m3XSJtNLe7GWvPIgc/edit#heading=h.y3qcskpmvink) parameter).

Example: [https://ch.im.inc/?welcome=true&desc=Custom Description](https://ch.im.inc/?welcome=true&desc=Custom%20Description)

Example: [https://ch.im.inc/?welcome=true&desc=Custom Description](https://ch.im.inc/?welcome=true&desc=Custom%20Description)

## dev

Enable developer console log messages. Defaults to false.

Example: https://ch.im.inc/?dev=true

Example: https://ch.im.inc/?dev=true

## dock

Show dock (tool quick options in bottom). Defaults to true.

Example: https://ch.im.inc/?mode=dev&dock=false

Example: https://ch.im.inc/?mode=dev&dock=false

## exif

Automatic exif rotation for images. Defaults to true.

Example: https://ch.im.inc/?mode=dev&exif=false

Example: https://ch.im.inc/?mode=dev&exif=false

## exit

Enable exit alert when the user closes the app without saving. Defaults to false.

Example: https://ch.im.inc/?mode=dev&exit=true

Example: https://ch.im.inc/?mode=dev&exit=true

## expo

Enable sharing with native API.

Example: [https://ch.im.inc/?expo=true](https://ch.im.inc/?mode=dev&exit=true)

Example: [https://ch.im.inc/?expo=true](https://ch.im.inc/?mode=dev&exit=true)

## height

Change the height of the default image.

Example: https://ch.im.inc/?mode=dev&height=200

Example: https://ch.im.inc/?mode=dev&height=200

## icon

Change the icon for the app.

Example: https://ch.im.inc/?icon=https://inni.com/images/icon.png

Example: https://ch.im.inc/?icon=https://inni.com/images/icon.png

## lang

Default language. Defaults to “en”. Possible values are: [ar](https://ch.im.inc/?lang=ar), [bn](https://ch.im.inc/?lang=bn), [cs](https://ch.im.inc/?lang=cs), [da](https://ch.im.inc/?lang=da), [de](https://ch.im.inc/?lang=de), [el](https://ch.im.inc/?lang=el), [en](https://ch.im.inc/?lang=en), [gb](https://ch.im.inc/?lang=gb), [es](https://ch.im.inc/?lang=es), [et](https://ch.im.inc/?lang=et), [fa](https://ch.im.inc/?lang=fa), [fi](https://ch.im.inc/?lang=fi), [fr](https://ch.im.inc/?lang=fr), [hi](https://ch.im.inc/?lang=hi), [hu](https://ch.im.inc/?lang=hu), [id](https://ch.im.inc/?lang=id), [it](https://ch.im.inc/?lang=it), [ja](https://ch.im.inc/?lang=ja), [ko](https://ch.im.inc/?lang=ko), [ms](https://ch.im.inc/?lang=ms), [nl](https://ch.im.inc/?lang=nl), [no](https://ch.im.inc/?lang=no), [pl](https://ch.im.inc/?lang=pl), [pt](https://ch.im.inc/?lang=pt), [ru](https://ch.im.inc/?lang=ru), [sl](https://ch.im.inc/?lang=sl), [sr](https://ch.im.inc/?lang=sr), [sv](https://ch.im.inc/?lang=sv), [sw](https://ch.im.inc/?lang=ww), [th](https://ch.im.inc/?lang=th), [tl](https://ch.im.inc/?lang=tl), [tr](https://ch.im.inc/?lang=tr), [vi](https://ch.im.inc/?lang=vi) and [zh](https://ch.im.inc/?lang=zh).

Example: https://ch.im.inc/?lang=fi

Example: https://ch.im.inc/?lang=fi

## layer

Active layer index on start. Bottom layer will be indexed as 0. Defaulting 1.

Example: https://ch.im.inc/?mode=dev&panel=layers&layer=0

Example: https://ch.im.inc/?mode=dev&panel=layers&layer=0

## layers

Layer names separated with semicolons (;) starting from the bottom layer.

You can specify the opacity, visibility, editable and mode separated with colon (:).

Example: https://ch.im.inc/?mode=dev&layers=White:50;Custom:100:0:1

Example: https://ch.im.inc/?mode=dev&layers=White:50;Custom:100:0:1

## lens

Active lens at start.

Example: https://ch.im.inc/?lens=hexallate

Example: https://ch.im.inc/?lens=hexallate

## link

Link for the welcome screen text below the buttons (see [text](https://docs.google.com/document/d/1ne3OScYnI2Aadeh35VKTCRSqZ7m3XSJtNLe7GWvPIgc/edit#heading=h.gjbs6r4wm3s3) parameter).

Example: https://ch.im.inc/?welcome=true&link=https://im.inc

Example: https://ch.im.inc/?welcome=true&link=https://im.inc

## mask

Mask image for the image (transparent PNG). Will create a top mask layer. Exported image can be controlled with the [maskmode](https://docs.google.com/document/d/1ne3OScYnI2Aadeh35VKTCRSqZ7m3XSJtNLe7GWvPIgc/edit#heading=h.y1qowai2gzsk) parameter. 

Example: https://ch.im.inc/?size=600&mask=https://inni.com/images/mask.png

Example: https://ch.im.inc/?size=600&mask=https://inni.com/images/mask.png

## maskmode

Image export mode when saving to [target](https://docs.google.com/document/d/1ne3OScYnI2Aadeh35VKTCRSqZ7m3XSJtNLe7GWvPIgc/edit#heading=h.7fei2n1px14o) parameter. See image below.

Example: [https://ch.im.inc/?mask=https://inni.com/images/mask.png&maskmode=2](https://ch.im.inc/?mask=mask.png&maskmode=2)

Example: [https://ch.im.inc/?mask=https://inni.com/images/mask.png&maskmode=2](https://ch.im.inc/?mask=mask.png&maskmode=2)

![Mask mode examples](https://cdn.siteadmin.app/projects/232e6e98-f283-47d9-8990-bde36140379d/assets/maskmode.png)

## message

Sending a message to paint.

Example: https://ch.im.inc/?message=Test%20Message

Example: https://ch.im.inc/?message=Test%20Message

## messages

Show post messages. Defaults to false

Example: https://ch.im.inc/?messages=true

Example: https://ch.im.inc/?messages=true

## method

Method for sending the image data when saving to [target](https://docs.google.com/document/d/1ne3OScYnI2Aadeh35VKTCRSqZ7m3XSJtNLe7GWvPIgc/edit#heading=h.7fei2n1px14o). Defaults to “post”.

Example: [https://ch.im.inc/?target=https://3d.fi/test.php&method=form](https://ch.im.inc/?target=https://3d.fi/test.php&method=get)

Example: [https://ch.im.inc/?target=https://3d.fi/test.php&method=form](https://ch.im.inc/?target=https://3d.fi/test.php&method=get)

## modal

Do we show the start modal for paint at start. Default value is true.

Example: https://ch.im.inc/?modal=false

## mode

Application mode affects the UI and some functionalities inside the app.

Possible values are: [paint](https://ch.im.inc/?mode=paint) (default), [classic](https://ch.im.inc/?mode=classic), [photo](https://ch.im.inc/?mode=photo), [custom](https://ch.im.inc/?mode=custom) and [dev](https://ch.im.inc/?mode=dev).

Example: https://ch.im.inc/?mode=custom

Example: https://ch.im.inc/?mode=custom

## name

Image default name. Input field on middle top. Defaulting “Untitled”.

Example: [https://ch.im.inc/?mode=dev&name=Custom Image](https://ch.im.inc/?mode=dev&name=Custom%20Image)

Example: [https://ch.im.inc/?mode=dev&name=Custom Image](https://ch.im.inc/?mode=dev&name=Custom%20Image)

## obj

Url for the zip package for the default 3D object. If the slug is provided, it will automatically add the full path for the 3D object zip file.

Example: https://ch.im.inc/?obj=ball

Example: https://ch.im.inc/?obj=ball

## objects

3D object browser (Hamburger -> File -> Open 3D Object) elements separated with semicolons (;). Supports predefined 2D elements (images) with type “image”. 3D objects and images can be mixed.

Example: https://ch.im.inc/?mode=dev&objects=ball;formula;cup

Example: https://ch.im.inc/?mode=dev&objects=ball;formula;cup

## opt

Optional parameter to pass through to API saving with [target](https://docs.google.com/document/d/1ne3OScYnI2Aadeh35VKTCRSqZ7m3XSJtNLe7GWvPIgc/edit#heading=h.7fei2n1px14o) parameter.

Example: https://ch.im.inc/?mode=dev&opt=data-for-api-save

Example: https://ch.im.inc/?mode=dev&opt=data-for-api-save

## panel

Panel to be opened at start. Defaulting “user” if not logged in. Otherwise none. Possible values: layers, add, user

Example: https://ch.im.inc/?mode=dev&panel=layers

Example: https://ch.im.inc/?mode=dev&panel=layers

## pause

timeout pause in milliseconds at start.

Example: https://ch.im.inc/?pause=300

Example: https://ch.im.inc/?pause=300

## prompt

Default prompt for the AI tool.

Example: [https://ch.im.inc/?mode=dev&prompt=random art](https://ch.im.inc/?mode=dev&prompt=random%20art)

Example: [https://ch.im.inc/?mode=dev&prompt=random art](https://ch.im.inc/?mode=dev&prompt=random%20art)

## reset

Reset canvas with 3d model change. Defaults to true.

Example: https://ch.im.inc/?reset=false

Example: https://ch.im.inc/?reset=false

## restore

Restore the latest backup on start. Defaulting true.

Example: https://ch.im.inc/?restore=false

Example: https://ch.im.inc/?restore=false

## robot

Robot is an extra layer of automation for several different functionalities.

It will assume what the user might want to do next and perform those functions automatically. Robot is defaulting to false (so it’s not in use if it’s not defined).

Example: https://ch.im.inc/?mode=dev&robot=true

Example: https://ch.im.inc/?mode=dev&robot=true

## run

Run app at start. Defaults to true. If set to false, app needs to be started with command (app-run).

Example: https://ch.im.inc/?run=false

Example: https://ch.im.inc/?run=false

## script

Enable scripting. Defaults to false.

Example: https://ch.im.inc/?script=true

Example: https://ch.im.inc/?script=true

## shortcuts

Buttons and shortcuts separated with semicolons (;) and colons (:).

Example: https://ch.im.inc/?shortcuts=new:modal-new;download:file-download

Example: https://ch.im.inc/?shortcuts=new:modal-new;download:file-download

## size

Change the width and the height of the default image.

Example: https://ch.im.inc/?mode=dev&size=2048

Example: https://ch.im.inc/?mode=dev&size=2048

## snapshot

Snapshot version of the work (coming soon).

Example: https://ch.im.inc/?work=test&snapshot=0

Example: https://ch.im.inc/?work=test&snapshot=0

## style

Custom styles for app elements.

Example: https://ch.im.inc/?style=menu:background:red;document-name-input:display:none

Example: https://ch.im.inc/?style=menu:background:red;document-name-input:display:none

## target

Target url where the API save will send the saved image. This is a required field for activating the API save. The Share button will turn into a “Save” button and it will trigger the API save when pressed. Possible values: [absolute url] or “parent”.

When an iframe is used, you can use “parent” for saving to the parent document.

```javascript
{
  'image': base64Image, 	// image in PNG format

  'preview': base64Preview,	// preview in PNG format 

  'name': 'documentName',	// document title

  'color': 'brushColor',	// brush color 6-digit hex

  'bgcolor': 'bgColor',		// background color 8-digit hex

  'opt': 'optionalData',	// optional data passed to the app

  'layers': layerData,		// layer data (name, opacity etc.) 

  'width': documentWidth,	// document width in pixels

  'height': documentHeight,	// document height in pixels

  'mask': 'documentMask',	// document mask url

  'maskmode': 'maskMode',	// mask mode (0, 1 or 2)

  'obj': 'objectSlug'		// object slug
}
```

Example: https://ch.im.inc/?mode=dev&target=parent&opt=data

Example: https://ch.im.inc/?mode=dev&target=parent&opt=data

## text

Link text for the welcome screen.

Example: [https://ch.im.inc/?welcome=true&text=Visit Immersive](https://ch.im.inc/?welcome=true&text=Visit%20Immersive)

Example: [https://ch.im.inc/?welcome=true&text=Visit Immersive](https://ch.im.inc/?welcome=true&text=Visit%20Immersive)

## theme

Custom theme and skin for the app. Defaulting “immersive”.

Example: https://ch.im.inc/?mode=dev&theme=candy

Example: https://ch.im.inc/?mode=dev&theme=candy

## title

Welcome screen title.

Example: [https://ch.im.inc/?welcome=true&title=Custom Title](https://ch.im.inc/?welcome=true&title=Custom%20Title)

Example: [https://ch.im.inc/?welcome=true&title=Custom Title](https://ch.im.inc/?welcome=true&title=Custom%20Title)

## tool

Default tool when opening the app. Defaults to “brush”.

Example: https://ch.im.inc/?mode=dev&tool=gradient

Example: https://ch.im.inc/?mode=dev&tool=gradient

## trash

Show trash (clear layer) button from the UI. Defaulting true.

Example: https://ch.im.inc/?mode=dev&trash=false

Example: https://ch.im.inc/?mode=dev&trash=false

## unit

Unit for measurements. Defaults to pixels (px). Possible values: px, cm, inch.

Example: https://ch.im.inc/?unit=cm

Example: https://ch.im.inc/?unit=cm

## url

Load image or document from url when starting the app.

Supports JPG, GIF and PNG formats.

Example: https://ch.im.inc/?url=https://c.im.inc/icon.png

Example: https://ch.im.inc/?url=https://c.im.inc/icon.png

## video

Welcome screen background video.

Supports MP4, WEBM and OGG formats.

Example: https://ch.im.inc/?welcome=true&video=url-to-video.mp4

Example: https://ch.im.inc/?welcome=true&video=url-to-video.mp4

## view

Default view, defaulting to "canvas" when 3D object is not loaded. Otherwise defaulting to "3d".

https://ch.im.inc/?obj=ball&view=canvas

https://ch.im.inc/?obj=ball&view=canvas

## welcome

Use the welcome screen as a landing page instead of going straight to the app. Welcome screen has many customisable values.

Example: [https://ch.im.inc/?welcome=true](https://ch.im.inc/?mode=dev&exit=true)

Example: [https://ch.im.inc/?welcome=true](https://ch.im.inc/?mode=dev&exit=true)

## width

Change the width of the default image.

Example: https://ch.im.inc/?mode=dev&width=200

Example: https://ch.im.inc/?mode=dev&width=200

## work

Work slug to be loaded at start. Slug can be found from the url, when you browse the details of your work. You can always open your own works, otherwise it needs to be set as remixable from the creator.

Example: https://ch.im.inc/?work=kuusamo

Example: https://ch.im.inc/?work=kuusamo

## zoom

Initial zoom for the image. Defaulting 0.8 (80%).

Example: https://ch.im.inc/?mode=dev&zoom=0.5

Example: https://ch.im.inc/?mode=dev&zoom=0.5