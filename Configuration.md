### Site configuration

You will see a `params.toml` file in the `exampleSite/config/_default` folder. Which gives you the ability to chang importent information of your site.

##### customize your color and fonts.
```toml
[params.variables]
white = "#ffffff"
black = "#000000"
light = "#FAFAFA"
primary_color = "#FE6019"

##### font variable
h1 = "48px"
h1_md = "38px"
h2 = "38px"
h2_md = "30px"
h3 = "22px"
h3_md = "20px"
h4 = "18px"
h5 = "16px"
h6 = "15px"
# Give your font name from google font. add font weight using ":wght@" and separate by ";"
# example: "Poppins:wght@400;500;600"
primary_font = "Poppins:wght@400;500;600"
primary_font_type = "sans-serif" # [serif/sans-serif]
secondary_font = ""
secondary_font_type = "" # [serif/sans-serif]
icon_font = "Line Awesome Free"
```


##### CSS Plugins
```toml
[[params.plugins.css]]
link = "plugins/bootstrap/bootstrap.min.css"
[[params.plugins.css]]
link = "plugins/line-awesome/css/line-awesome.min.css"
```

##### JS Plugins
```toml
[[params.plugins.js]]
link = "plugins/jquery/jquery.min.js"
[[params.plugins.js]]
link = "plugins/bootstrap/bootstrap.min.js"
```

---