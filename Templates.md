The page template is very modular, allowing you to customize almost all of the text on the page.  There are two main tools we use to achieve this – [Widgets](https://codex.wordpress.org/WordPress_Widgets) and [Menus](https://codex.wordpress.org/WordPress_Menu_User_Guide).  You don't need to have a deep understanding of these topics to be able to manage the content, however.  You can edit the following pieces through the admin Appearance menu, under Widgets or Menus.

# Header Content

The header content is broken into two main pieces.  

The Main navigation for the site is just a Wordpress Menu, it appears in the `Header Menu` location and is named `Site Navigation`.

[[img/header-nav-main.jpg]]

All of the top-level menu items appear in this menu by default, while any second-level items are only listed on the respective pages (Our Team appears on any About pages, for instance.)

[[img/header-nav-secondary.jpg]]

Be careful to not list too many secondary menu items, as *all* menu items appear on the mobile nav!

[[img/header-nav-mobile.jpg]]

***

The other header piece is the list of social icons at the top of the page:

[[img/header-nav-social.jpg]]

These are also generated from a menu, and are just Custom Links instead of Pages. To make these appear as icons, you'll need to add a custom CSS class in the options that appear once the link is added to the menu.

[[img/header-social-detail.jpg]]

# Footer Content

The footer is broken up into many small editable pieces.

[[img/footer-signup.jpg]]

The signup ribbon is a Widget area named `Footer Widget Signup`.

***

[[img/footer-blurb.jpg]]

The privacy text is a Widget area named `Footer Widget Blurb`.

***

[[img/footer-contact.jpg]]

The contact text is a Widget area named `Footer Widget Contact Info`.

***

[[img/footer-nav-main.jpg]]

The short navigation list underneath that is a Menu named `Footer Nav` which appears in the `Footer Menu` location.

***

[[img/footer-nav-social.jpg]]

Underneath that, the longer social icons list is named `Footer Social Nav` and appears in the `Footer Social` location.  You'll need to use custom classes here as you did for the Header Social menu.

***

[[img/footer-nav-extra.jpg]]

And finally, at the very bottom of the page, the two icons for CFC and Charity Navigator are just a single Widget area named `Footer Widget Bottom`

# Sidebar Content

The sidebar consists of two widget areas, named `Widget Area 1` and `Widget Area 2`, which appear in that respective order. Both are optional.

[[img/sidebar.jpg]]

If you want a page to *not* have a sidebar, you will need to choose the `No Sidebar` Template under Page Attributes when you're editing the page.

[[img/sidebar-no-sidebar.jpg]]
