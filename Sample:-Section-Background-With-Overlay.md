Create a <section /> with background image option and overlay color

In belch-defaults.css, we have the following CSS so using <section/> as the parent will inherit the css from the base file.

```
section {
    background-size: cover !important;
    background-position: center center;
    position: relative;
}
.overlay-wrapper, .overlay-wrapper .overlay {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
}


```


**banner.html**
```
<!--BANNER START-->
<section id="banner" class="section-padding" image-background label="Banner Background Image" content="banner_background_image">
      <div class="overlay-wrapper">
          <div class="overlay" settings style-setting="background:banner_overlay_color|opacity:banner_overlay_opacity"></div>
      </div>		
      <div class="container">
		<div class="row">
			<div class="jumbotron">
			  <h1 class="small">Welcome To <span class="bold">Tempo</span></h1>
			  <p class="big">Multipurpose HTML5 Bootstrap template.</p>
			  <a href="#" class="btn btn-banner">Learn More<i class="fa fa-send"></i></a>
			</div>
		</div>
	</div>
</section>
<!--BANNER END-->
```

THEME.JSON

*SHORTHAND*:

Use these setting ids in the theme:
* Background Image: `background_image`
* Overlay Color: `background_overlay_color`
* Overlay Opacity: `background_overlay_opacity`

```
"content" : {...},
"default_settings" : {
  "background" : {
    "image" : "https://s3.amazonaws.com/belch.io/themes/pesky/img/food1.jpg",
    "overlay_color" : "#272727",
    "overlay_opacity" : 0.7
  }
},
block_settings" : [...]
```


***


OR LONG WAY:
```
"block_settings": [
    {
      "group": "Background",
      "settings": [
        {
          "id": "background_image",
          "label": "Banner Background Image",
          "type": "image",
          "placeholder": "",
          "value": "https://s3.amazonaws.com/belch.io/themes/tempo/img/banner-bg.jpg",
          "required": false
        },
        {
          "id": "background_overlay_color",
          "label": "Banner Overlay Color",
          "type": "color",
          "placeholder": "",
          "value": "#000",
          "required": false
        },
        {
          "id": "background_overlay_opacity",
          "label": "Banner Overlay Opacity",
          "type": "text",
          "placeholder": "0.4",
          "value": "0.4",
          "required": false
        }
      ]
    }
  ]
}
```