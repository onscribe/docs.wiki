In this simple guide we will dissect the embed code and try to see different ways it can be applied to your webpage. 

The first, most straightforward way is to simply copy the code provided in the product page

Here is some sample code:
```
<div class="onscribe" data-product="8d81170371b78c149981515c0fb86266"><!-- --></div><script type="text/javascript">(function(w,d) { var el = d.getElementById('onscribe-embed'); if( el == null ){var o = d.createElement('script'); o.type = 'text/javascript'; o.async = true;o.id = 'onscribe-embed'; o.src = '//onscri.be/embed.js';var s = d.getElementsByTagName('script')[0]; s.parentNode.insertBefore(o, s);}})(window, document);</script>
```
That'a basically two parts, the div container that will host the buttons

and the JavaScript library that will generate the buttons; in that format it is loaded asynchronously but it can be easily written with a standard ```script``` tag
The JavaScript is the easiest method to 

```
<script type="text/javascript" src="https://onscri.be/embed.js">
```