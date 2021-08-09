### Main Menu or Navigation

You will see a `menus.toml` file in the `exampleSite/config/_default` folder. Which gives you the ability to change menu-links of your site.

Navigation is a loop item, so you can add more menu items by copying its loop, or you can remove it also.

Navigation loop starts with `[[menu.main]]` heading.

 * `name` is for the navigation item name.
 * `URL` is for the page URL, just give the page name here, it will automatically add the base URL from your site. like if you want to give the about page URL here, just type `URL = about`.
 * `weight` is for your navigation sorting, the smaller number weight will show first.
 * For `dropdown menu` you need to add another attribute called `hasChildren = true` and remove `URL`. then give 1 tab space for understanding Hugo that is a children's menu item. Then copy and paste this `[[menu.main]]` again, then give the `parent =` attribute here. parent name should be the dropdown item name, then give the page `name` and `URL`.

##### Main Menu or Navigation.
```toml
[[main]]
name = "About"
url = "about/"
weight = 1

[[main]]
weight = 4
name = "Pages"
hasChildren = true

  [[main]]
  parent = "Pages"
  name = "Terms & Conditions"
  url = "terms-and-conditions/"
  weight = 7
```

##### Footer Menu
```toml
[[footer]]
name = "About"
url = "about/"
weight = 1

[[footer]]
name = "Blog"
url = "blog/"
weight = 2
```

---