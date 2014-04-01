Temporal uses a simple tag system for content and paths. Below you can see the basic structure of a valid template file. Temporal uses HTML5 for all internal pages and is recommended for templates, but not required. The use of XHTML my require extra styling.

{{{
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8">
        <link rel="shortcut icon" href="{root_images}favicon.ico" type="image/vnd.microsoft.icon"> 
        <link rel="icon" href="{root_images}favicon.ico" type="image/vnd.microsoft.icon">
        <meta name="description" content="{meta_description}">
        <meta name="keywords" content="{meta_keywords}">
        <title>Temporal Site Management</title>
        <link rel="stylesheet" href="//netdna.bootstrapcdn.com/bootstrap/3.1.0/css/bootstrap.min.css" type="text/css">
        
        {css}
        <link rel="stylesheet" href="{root_css}styles.css" type="text/css" media="screen, projection">
    </head>
    <body>
        <h1>Temporal Sample Site</h1>
        <div class="zone" id="z1">{z1}</div>
        <script type="text/javascript" src="http://code.jquery.com/jquery-1.9.1.min.js"></script>
        <script src="//ajax.googleapis.com/ajax/libs/jqueryui/1.10.3/jquery-ui.min.js"></script>
        <script type="text/javascript" src="//netdna.bootstrapcdn.com/bootstrap/3.1.0/js/bootstrap.min.js"></script>
        {scripts}
        {footer}
        {debug}
        {adminbar}
    </body>
</html> 
}}}


----


As you can see, Temporal uses normal HTML with no php in the templates. For dynamic content we use tags. For templates the following tags are recommended:

Head:
* {title} - Displays the title of the page you are on
* {root_doc} - Should be used in paths at the root slash (example: <a href="{root_doc}home">home</a>
* {root_images} - Dynamic path to layout "/site/layout///mylayout///images/
* {root_css} - Dynamic path to layout "/site/layout///mylayout///css/
* {root_js} - Dynamic path to layout "/site/layout///mylayout///js/
* {css} - Replaced by css links
* {scripts} - Replaced by JavaScript links
* {meta_description} - Used by ZPages (basic editable CMS page).
* {meta_keywords} - Used by ZPages (basic editable CMS page).

Body:
* <div class="zone" id="z1">{z1}</div> - The one exception, for Zpages we need to wrap it in the div for editors. {z1} to {z20}
* {footer} - Used by modules for including scripts after content.
* {debug} - Used for debugging, rarely used.
* {adminbar} - Replaced by Admin bar when logged in and permissions are set. Not required if you don't plan to use Temporals admin frontend.

For more information on tags see the [[http://github.com/rmills/temporal2/wiki/Tag-Reference-Guide|Tag Reference Guide]]