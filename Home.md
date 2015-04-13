jQuery-eatoast
=====
jQuery-eatoast is a jQuery plugin provides android-like toast message.


Basic Example
=====
You can init a toast by only passing a string , like this:

    $.toast.show("This is a toast example");

jQuery-eatoast has 5 build-in styles:

+ default

+ success

+ info

+ warn

+ danger

You can use them simply like this:
    
    // a danger toast
    $.toast.danger('This is very dangerous!!');
    // an info toast
    $.toast.info('Don\'t worry, this is just an info.');


Configure
=====
If you are not satisfied with the style, you can change the default configuration to your special use case. Here is an example:

    $.toast.show({
        text: 'This is a custom toast',
        duration: 5000,
        animation: 'slide',
        align: 'bottom',
        speed: 'fast',
        opacity: 0.8,
        position: '15%'
    });

### Valid Params

#### duration
**```default: 3000```**
How long will the toast stay (ms).

#### text
**```default: ''```**
The text shown.

#### container
**```default: document.body ```**
The container of the toast. If you change the container, make sure it is visible and has the right height. All the position caculation is based on this container.

#### color
**```default: '#333' ```**
The color of the text.

#### background
**```default: '#F5F5F5'```**
The background of the toast. You can pass not only the color string, but also any valid css value.

#### border
**```default:'none'```**
The toast boader's css value.

#### style
**```default:''```**
The class you want to add to the toast. _If this value is true,the params ```color/background/border``` will be ignored._

#### autoclose
**```default:true```**
Whether the toast will hide automatically. _If this value is false, the param ```duration``` will be ignored._

#### closebtn
**```default:false```**
Show the close button.

#### width
**```default:'auto'```**
The width of the toast, if you want to keep it in a single line, just keep it auto or make it large enough.

#### animate
**```default:fade```**
Two types of animate are supported: ```fade``` and ```slide```. Other values will fall back to ```fade```.

#### align
**```default:top```**
You can change whether the toast appears from the ```bottom``` or the ```top```. Any invalid key will be regarded as ```top```.

#### speed
**```default:'fast'```**
The animation speed, ```number``` or ```jQuery.fx.speeds```.

#### opacity
**```default:0.9```**
The opacity of the toast.

#### position
**```default:20%```**
The offset position, percentage or number.

License
=====
MIT