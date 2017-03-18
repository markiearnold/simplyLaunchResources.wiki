**banner.html**
```
<style class="belch-compile">
    .button-{{$index}} {
        color: {{getSetting(block, "button_text_color")}} !important;
        border-color: {{getSetting(block, "button_text_color")}} !important;
    }
    .button-{{$index}}:hover {
        background: {{getSetting(block, "button_hover_background_color")}} !important;
        border-color: {{getSetting(block, "button_hover_background_color")}} !important;
        color: {{getSetting(block, "button_hover_text_color")}} !important;
        
    }
</style>
<a settings show-if="show_button" url-link link="button_links_to" text="button_label" label="Banner CTA Link" href="#" class="btn btn-banner button-{{$index}}"></a>

```

THEME.JSON

```
        {
          "group": "Button",
          "settings": [
            {
              "id": "show_button",
              "label": "Show Button",
              "type": "checkbox",
              "placeholder": "",
              "value": true,
              "required": false
            },
            {
              "id": "button_links_to",
              "label": "Button Links To",
              "type": "text",
              "placeholder": "#",
              "value": "#",
              "required": false
            },
            {
              "id": "button_label",
              "label": "Button Label",
              "type": "text",
              "placeholder": "LEARN MORE",
              "value": "LEARN MORE",
              "required": false
            },
            {
              "id": "button_text_color",
              "label": "Button Text Color",
              "type": "color",
              "placeholder": "",
              "value": "#fff",
              "required": false
            },
            {
              "id": "button_hover_background_color",
              "label": "Button Hover BG Color",
              "type": "color",
              "placeholder": "",
              "value": "#e43c5c",
              "required": false
            },
            {
              "id": "button_hover_text_color",
              "label": "Button Hover Text Color",
              "type": "color",
              "placeholder": "",
              "value": "#fff",
              "required": false
            }
          ]
        }

```