## Template Header Sample Code
**THEME.JSON**
```
"settings":[
    {
      "group" : "Header",
      "settings" : [
        {
          "id" : "show_header",
          "label" : "Show Header",
          "type" : "checkbox",
          "placeholder" : "",
          "value" : true,
          "required" : false
        }
      ]
    },
    {
      "group" : "Menus",
      "settings" : [
        {
          "id" : "main_nav",
          "label" : "Main Navigation",
          "type" : "menu",
          "placeholder" : "",
          "value" : "",
          "required" : false
        },
        {
          "id" : "show_main_nav",
          "label" : "Show Main Nav",
          "type" : "checkbox",
          "placeholder" : "",
          "value" : true,
          "required" : false
        },
        {
          "id" : "header_bg_color",
          "label" : "Header Background Color",
          "type" : "color",
          "placeholder" : "",
          "value" : "#ffffff",
          "required" : false
        },
        {
          "id" : "main_menu_text_color",
          "label" : "Menu Text Color",
          "type" : "color",
          "placeholder" : "",
          "value" : "#606060",
          "required" : false
        },
        {
          "id" : "main_menu_text_hover_color",
          "label" : "Menu Text Hover Color",
          "type" : "color",
          "placeholder" : "",
          "value" : "#e43c5c",
          "required" : false
        },
        {
          "id" : "main_menu_flyout_background_color",
          "label" : "Menu Flyout BG Color",
          "type" : "color",
          "placeholder" : "",
          "value" : "#ffffff",
          "required" : false
        },
        {
          "id" : "main_menu_flyout_text_color",
          "label" : "Menu Flyout Text Color",
          "type" : "color",
          "placeholder" : "",
          "value" : "#606060",
          "required" : false
        }
      ]
    }
  ],
```


**NAV.HTML**
```
<style class="belch-compile">
    nav.navbar .hs-menu-wrapper ul li a {
        color: {{getSetting(block, "main_menu_text_color")}} !important;
    }
    nav.navbar .hs-menu-wrapper ul li:hover>a {
        color: {{getSetting(block, "main_menu_text_hover_color")}} !important;
    }
    nav.navbar .hs-menu-wrapper ul ul {
        background: {{getSetting(block, "main_menu_flyout_background_color")}} !important;
    }
    nav.navbar .hs-menu-wrapper ul ul {
        background: {{getSetting(block, "main_menu_flyout_background_color")}} !important;
    }
    nav.navbar .hs-menu-wrapper ul ul a {
        color: {{getSetting(block, "main_menu_flyout_text_color")}} !important;
    }
</style>
```

```
	<!--HEADER START-->
	<div class="main-navigation navbar-fixed-top" settings show-if="show_header">
		<nav class="navbar navbar-default" settings style-setting="background-color:header_bg_color|background-color:header_bg_color">
			<div class="container">
			<div class="navbar-header">
			  <button settings show-if="show_main_nav" type="button" class="navbar-toggle" data-toggle="collapse" data-target="#myNavbar">
			    <span class="icon-bar"></span>
			    <span class="icon-bar"></span>
			    <span class="icon-bar"></span>
			  </button>
			  <div logo><img width="150" src="https://s3.amazonaws.com/belch.io/themes/tempo/img/logo.jpg" /></div>
			</div>
			<div settings show-if="show_main_nav" class="collapse navbar-collapse" id="myNavbar">
			    <div menu content="main_nav" label="Navigation Menu">
                    <div class="hs-menu-wrapper active-branch hs-menu-flow-horizontal" role="navigation">
                        <ul>
                            <li class="hs-menu-item hs-menu-depth-1 hs-item-has-children">
                                <a href="#">Menu Item 1</a>
                                <ul class="hs-menu-children-wrapper">
                                    <li class="hs-menu-item hs-menu-depth-2 hs-item-has-children">
                                        <a href="#">Sub-menu Item 1</a>
                                        <ul class="hs-menu-children-wrapper">
                                            <li class="hs-menu-item hs-menu-depth-3">
                                                <a href="#">Another Item</a>
                                            </li>
                                        </ul>
                                    </li>
                                    <li class="hs-menu-item hs-menu-depth-2">
                                        <a href="#">Sub-menu Item 2</a>
                                    </li>
                              </ul>
                            </li>
                            <li class="hs-menu-item hs-menu-depth-1">
                                <a href="#">Menu Item 3</a>
                            </li>
                            <li class="hs-menu-item hs-menu-depth-1">
                                <a href="#">Menu Item 4</a>
                            </li>
                        </ul>
                    </div>			
			    </div>
			</div>
		  </div>
		</nav>
	</div>
	<!--HEADER END-->
```