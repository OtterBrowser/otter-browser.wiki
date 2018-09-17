### [Introduction](#introduction)
1. The code for the buttons on the toolbars should be put to _toolBars.json_ file in a profile.
2. **The commas are important!** In the group of the same entries a comma should be placed at the end of each entry, but **not** after last entry in the group. Otherwise the toolbar will disappear in the Otter Browser.
***
### [Open in another browser](#open-in-another-browser)
1. Notes:
   * below is the code of custom "Main bar" toolbar with following buttons:
     * "Open in Firefox/Opera/Vivaldi/Chromium/Chrome" buttons with the icon of these browsers, in Base64 format;
     * "Open with" menu button with a list of the applications from a system, which are registered to open "text/html" mime type. The menu button has assigned "text-html" icon from the theme.
   * "urlPlaceholder" can be: _{clipboard}_, _{frameUrl}_, _{imageUrl}_, _{linkUrl}_, _{pageUrl}_, _{selection}_
1. The code:
```
	...
	},
	{
		"actions": [
			{
				"identifier": "OpenUrlAction",
				"options": {
					"icon": "data:image/png;base64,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",
					"text": "Open in Firefox"
				},
				"parameters": {
					"application": "firefox",
					"urlPlaceholder": "{pageUrl}"
				}
			},
			{
				"identifier": "OpenUrlAction",
				"options": {
					"icon": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAYAAABzenr0AAAEUklEQVR42sWXf2xTVRTH32vXbmvXjnXrurYbZe0GhF8GpuJvITBmDDDij4AJjAQ0MAMaxX9IxAw1+JdEQzRGCfIrMQiJgvMPR5AQZoZxIAEkA+lat/V1a7tfdaVr19fn94ZJaHfvbbfMeJOTc94795z3uffde995ovA/N3EqQWfM9llGUeWEaYDIkOGhpOxdF5K6/zOALpuzVq9SNcCsg5gZ3fogLXeTySMVUue5aQHw2pxLDSrVAZiPTHJwl0aSyR0OqfPylAH6y6vegfoIkpPmikA+/SMe+ykhKOJD2rzncP0GRJfWbwyyq7jnzoFJA+Dh+6B2U1zhkCwvm+P3/P7gzVvWykdL1OqfYeopMU2A2Js1QNDu2qoSxa9ofkVRdpT43J8x4t5G3McUF8KULYg7nBGgvczhrMzRXGOMJNQcHSnf3N8bowF8XlSav15v9MEsorgjfjmxcIHf6+ECYOpPQr0k0NshTOVWgdMQfwxqI8N9AvEbmAC/WCqq52pyO2CqaNExRWmw+dzHeADYrq9hu37JcMtdibHqxb1/3Z+FFADQvw+1h5X8Snx0UW2g5zoPoNlsf/jx3PzfOF3ewyx8wAJoh6phBConImHj64OBER7AJ0Xm0k36wj5OlzYAPDEBYP8Mc97mgsIwTA0jMILAAiFDe9do0rxlNI0KjNeIFvs28rehcbBvLAXgVIlt/vI83Q1O7l4AWDMBjM/kMJSR5W+Pjc6tC/bcSgE4bbavfCo3/ywnrxsAVVkCeKEcLP/1eGzlskD3uXSAtQA4zcl7GwBzsgQgo5vNAagHwJl0gNUA+GGaANxQTg7AGgA0pwM8CYBWTl4vACqzBJCgmOsFAE8DoDUF4JCpzFqvK5A4eQcAUJwlAHcRXhi9a3shJPlTAMYDyTluY8TJxyNh3ZuDgTjv4U2FxdqdhqKowN6GPgyk/N+LdIAjUA2s5K2xaFV90OfmAXxtKnOs1RV4eV0AsIUK8Ke18nmTWv0jKxJ13xqX5GnmAbRZZtbO1mhbWH5USatQJd3f7ikAHxaWqBoNM8gWYu33vaBv4gGE7K7doijuY7hvHh4ZXrBrKKhQAUjz212btKJ4lJHgVwA8xgPAayRV0XKaL6EoL1t87lMP3psAgLNcxFl+HuazlBzKgCwvqfZ7rjKm34XpJzOoprhbAF+XfpNakl20VFTM0+SST6qF4r7QEo2seKXfL1NG/z1UPSWm985YvGZpX9eEbc4sSjuss2rM6hyyWGjl1UlUxNufCXQPkAscYgYcYvthvkrpOziclGudkodannPL8mtljvn2HA0ZFW1RktL8knDvz4isC9rB04kKeh0qaGYRk/HH5Jtiq2FVvp5UMI0Qbab+440cVl+0xaJ7Vgd9YV7HrH/NzpaWz1yizdsG80Xh3pcuPTYJIfXEdzjrD+Ks78km75R+Tg+aLGasD/JlJOuD7OmQlEh0oMoZmmyuKQFMZ/sHgHORMF751JgAAAAASUVORK5CYII=",
					"text": "Open in Opera"
				},
				"parameters": {
					"application": "opera",
					"urlPlaceholder": "{pageUrl}"
				}
			},
			{
				"identifier": "OpenUrlAction",
				"options": {
					"icon": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAYAAABzenr0AAAACXBIWXMAAAsSAAALEgHS3X78AAAEP0lEQVRYw72XTWgbVxDHf28lJ7Wtr9RJY5mY+pLcAo50ksCyegwSobdgm5I0SUXISRUxBAT5cM5N3WPlQFso+biYHuTkaDUGER+k0EspUgsOtLZbUlu2ZdmS5d0evNpqJe1KOG0GFqR97+38Z+Y/82aEoijUS8HvdwEfA0FgCBjl7eRHYAlIAT+40ulC/aKoB1Dw+6PAXcDJ/yMbwF1XOj3dBKDg938LXOLdyHeudPoygFRn+btSDnBJ1YlY9/lcaozaur06MoI1EKDH4+GI261bq6yssJPNUn32DMurV52GY0is+3yXgW/MdsojI9ii0SalRrKTz1Oanu4EyKeWW4ODUWDYaIeIxzl24wYWu71j/3b19dETClG22WBx0dQLkppqrSUexxkKHTrQzosXscTjZluGJMM8j8dxvYXymthDIbhyxWh5VDIi23+hvCaua9eQz51rudYSgCMa1X6Xcnl+uX6d5ZmZjgm4NDnJ0uQku/m89v69q1c7A6CcP69j+/JMgmImw/LXCX4en2gL4M9Egs1Uiq1Uir8SCe19j8dDdXi4PQBrINCASM0GAbv5HH8nk6YAhPq0EksggNwOQI/Xq/t/cnwMofz70T8ePGC/WDQE0Ov1ItQP942NNX17e3/fHIDFZtOz2OPh2EdB9eIAeXOLN48fGwLoPnMGATiCQXo9Ht3a0dOn2ZFlqnUXoA7AvgFTT8ViSIAkDjyxmkhQWVlpubecyyEB/bGYIchtWTbPgkY54nbj/iyicUECfr93r7lkF4usPXrEiUiELoOyLYRgT1GoqF7QATCr3cfHxzjqdmskK2Uy/DYxQSGZpJTNsvbkCb9euIAA3m+IfWPMJaCkcsHauGG/WGziQY0b/ZGIZrlQ3b1S5wkBnIzFkFqcB6jk85oBCrAry80h2MlkjCtaOIzN69WsEHWKJTUDnOGw4fndTEZ3pqIozQCqL16Y8uGDSET3kfrneCRienYrmTwAKwSSEAYkfP6cPQOG1yqaMxzWlB54Q+AIh+luSDud9dks1XweIUTD2RZSnJ42teREJILVbtc8ITnsba3fmJnRlNZXy5YAxMICW3Nzxg2H203/nTscGRjA6nDQf/s2VpNuaePhQ8rZrC5cqKEQ6z5fqlVPUFUUuuJxU1LVct+I9QDbc3OsTU0Z3Q8LktqQNolVCDbv32ejzeVjpnzr6VPWjZUjCfHacmtwsDYJNbtakngzP085l6P77FmkDvvCcjbL2tQUpdlZc/BCfNW2Ld+RZa1220ZH6Q0G6fZ4mmJeXV2lnMmwnUxSyWY7wblps1g+FIqi1AaTL412FqpV7R7X1QA1l0WbPsDA+psDL19+0dFotqcoFNXaLeoulcMoVuX7U4uLn+jSUJ3VPlcnFj0XhMBaU6hWMelwyjeBmzXlTdOxwXg+DDhl0HlBdK7wJ0mI1wLmuyVptnE8/wcIvXZyKpTC8gAAAABJRU5ErkJggg==",
					"text": "Open in Vivaldi"
				},
				"parameters": {
					"application": "vivaldi",
					"urlPlaceholder": "{pageUrl}"
				}
			},
			{
				"identifier": "OpenUrlAction",
				"options": {
					"icon": "data:image/png;base64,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",
					"text": "Open in Chromium"
				},
				"parameters": {
					"application": "chromium-browser",
					"urlPlaceholder": "{pageUrl}"
				}
			},
			{
				"identifier": "OpenUrlAction",
				"options": {
					"icon": "data:image/png;base64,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",
					"text": "Open in Chrome"
				},
				"parameters": {
					"application": "google-chrome-stable",
					"urlPlaceholder": "{pageUrl}"
				}
			},
			{
				"identifier": "OpenInApplicationMenu",
				"options": {
					"icon": "text-html",
					"mimeType": "text/html",
				},
				"parameters": {
					"urlPlaceholder": "{pageUrl}"
				}
			}

		],
		"buttonStyle": "auto",
		"fullScreenVisibility": "hidden",
		"identifier": "CustomBar",
		"location": "top",
		"normalVisibility": "visible",
		"row": -1,
		"title": "Main bar"
	},
	{
	...
```
***
### [Quick preferences](#quick-preferences)
1. Notes:
   * the buttons: "Quick preferences", "Show images", "Enable JavaScript", "Plugins"
   * "Show images" and "Plugins" use option from advanced configuration (about:config)
   * "Show images" button has assigned "badge-local" icon from the theme.
1. The code:
```
			...,
			"QuickPreferencesAction",
			{
				"identifier": "OptionMenu",
				"options": {
					"icon": "badge-local",
					"option": "Permissions/EnableImages",
				}
			},
			"EnableJavaScriptAction",
			{
				"identifier": "OptionMenu",
				"options": {
					"option": "Permissions/EnablePlugins"
				}
			},
			...
```
***
### [Button with custom menu](#button-with-custom-menu)
1. Notes:
   * example button with custom menu has "Menu button" title and "badge-remote" icon from the theme;
   * content of the menu:
     1. New Tab,
     1. New Private Tab, with "qt" icon from the theme,
     1. separator,
     1. custom submenu named "Some submenu", with New Tab and New Private Tab entries,  
     1. Enable JavaScript checkbox.
1. The code:
```
			...,
			{
				"actions": [
					"NewTabAction",
					{
						"identifier": "NewTabPrivateAction",
						"options": {
							"icon": "qt"
						}
					},
					"separator",
					{
						"actions": [
							"NewTabAction",
							"NewTabPrivateAction"
						],
						"identifier": "CustomMenu",
						"options": {
							"text": "Some submenu"
						}
					},
					"EnableJavaScriptAction"
				],
				"identifier": "CustomMenu",
				"options": {
					"icon": "badge-remote",
					"text": "Menu button"
				}
			},
			...
```