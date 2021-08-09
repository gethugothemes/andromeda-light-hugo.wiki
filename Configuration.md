### Default Parameters

You will see a `params.toml` file in the `exampleSite/config/_default` folder. Which gives you the ability to change important information of your site.

##### Customize Default Parameters.
```toml
# favicon
favicon = "images/favicon.png"
# logo
logo = "images/logo.svg"
# use `x` with logo_width, example: "100x"
logo_width = "240x"
# logo text will only show when logo is missing.
logo_text = "Andromeda"
# OpenGraph / Twitter Card metadata
description = "This is meta description"
author = "Themefisher"
image = "images/logo.png" # this image will be used as fallback if a page has no image of its own
```

```toml
# footer information
footer_info = "Lorem ipsum dolor sit sed dmi amet, consectetur adipiscing. Cdo tellus, sed condimentum volutpat."
```

```toml
# contact form action
contact_form_action = "https://formspree.io/f/xgernlzd" # contact form works with https://formspree.io
```

```toml
# copyright
copyright = "Designed By [Themefisher](https://themefisher.com/) & Developed By [Gethugothemes](https://gethugothemes.com/)"
```

```toml
# custom script on header, example: custom_script= "<script>console.log(\"Hello World\")</script>" 
custom_script= "" 
```

```toml
# Main Sections
mainSections= ["blog"]
```

```toml
# contact information
[contact_info]
address = "2118 Thornridge Cir. Syracuse, Connecticut 35624"
phone = ["+704-555-0127", "+205-857-2321", "+002-569-6969"]
email = ["info@andromeda.io", "smith@anderson.io", "john@anderson.io"]
```

```toml
# imaging processing
[imaging]
# Default JPEG or WebP quality setting. Default is 100.
quality = 100
```

```toml
# Preloader
[preloader]
enable = true
preloader = "images/favicon.png" # use jpg, png, svg or gif format.
```

```toml
# Navigation button
[navigation_button]
enable = true
label = "Buy Premium"
link = "https://gethugothemes.com/products/andromeda/"
```

```toml
# cookies
[cookies]
enable = false
expire_days = 2
content = "This site uses cookies. By continuing to use this website, you agree to their use."
button = "I Accept"
```

```toml
# call-to-action
[cta]
enable = true
title = "Get Andromeda-Premium Now"
content = "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi egestas <br> Werat viverra id et aliquet. vulputate egestas sollicitudin."
button = "Download The Theme"
button_link = "https://gethugothemes.com/products/andromeda/"

```

##### Social sites
```toml
[[social]]
title = "Andromeda"
icon = "lab la-facebook-f" # https://icons8.com/line-awesome
link = "#!"

[[social]]
title = "AndromedaTweet"
icon = "lab la-twitter" # https://icons8.com/line-awesome
link = "#!"
```

---