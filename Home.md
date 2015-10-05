Welcome to the CaputoLawyers wiki!


#Custom Components
All custom components are located in the folder:
~/CaputoLawyers/wp-content/themes/Caputo/lib

## Responsive Menu
The responsive menu was created using the SlickNavJS menu (http://slicknav.org), you will find the slicknav code in the *js* folder under *lib*, the nav was custom styled and the css is in the *css* folder under *lib*

#Themes
##Genesis
The basis of the site was from an Genesis Framework (http://www.studiopress.com/features), this is a framework that defines the look and feel of the word press site. This is a paid for framework that was used by the original design company SharperEdge (http://sharperedge.net)

##Caputo
the child theme for the Caputo Lawyers wordpress site

##overrides
###style.css
this controls the styles for the Caputo site, this will simply override the bulk standard styles that come from the styles.css within the Genesis Framework. 

###page-home.php
this is the page template for the homepage, any special overrides for the genesis components happen in here, such as the responsive column widths on the page items.

###page.php
The base page template for all pages in the site excluding the homepage. Much like the home page, this is inheriting the genesis base and then you will apply any specifics you need in this file. 

###functions.php
These are the generic site wide overrides that are present, for example the slick nav is loaded in this file, and the js and css is also loaded in this file.  
