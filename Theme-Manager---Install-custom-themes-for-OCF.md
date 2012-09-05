Theme manager allows to use a set of custom static content files( images, css, javascript files...) and/or templates (htmls) creating a custom theme or look for OCF without overwriting or substituting any file of OCF and taking advantatge of what is already there. These custom files must be named equal than the OCF main files that are replacing. 

### How it works?

When a file(static Content file or template) is loaded, Theme Manager looks for the file in the custom theme dirs, if the file is found, Theme Manager will serve this custom content, if not, Theme manager will serve this file from OCF default dirs.

### How to use it?

* First set the variable THEME equal to the name of your theme in localsettings/mySettings.py.
* Create a directory named as your theme in media path and create the subdirectories you need in order to mantain the structure of OCF.
* Create the directory or directories named as your theme in tempalate paths and create the subdirectories you need in order to maintain the structure of OCF.
* Add your custom files to your theme directory respecting the structure and the name as in OCF.

### Example: Configure Theme Manager in vt_manager

In this example a theme called myTheme will be created in vt_manager

1. Edit the mySettings.py in OFELIA_DIR/vt_manager/src/python/vt_manager/mySettings.py and set the var THEME = 'myTheme'
2. Open the media dir in OFELIA_DIR/vt_manager/src/python/vt_manager/views/static/media/ and create here the directory myTheme/.
3. In OFELIA_DIR/vt_manager/src/python/vt_manager/views/static/media/myTheme create the directories css/, images/, js/ and fancybox/ *.
4. Open the templates dir  in OFELIA_DIR/vt_manager/src/python/vt_manager/views/templates/ and create the folder myTheme/
5. Open the directory vt_manager/src/python/vt_manager/views/templates/myTheme and create the directories networking/, policyEngine/, registration/, servers/ and users/ *.
6. Place the content of myTheme(images, js, htmls, css...) in the correct folder and restart apache server.

### Example: configure Theme Manager in expedient

In this example a theme called myTheme will be created in expedient

* First of all, edit localsettings.py in OFELIA_DIR/expedient/src/python/expedient/clearinghouse/ and set the var THEME = 'myTheme'.
* Open the media dir in OFELIA_DIR/expedient/src/static/expedient/clearinghouse/media/ and create the folder myTheme.
* Create the directories css/, img/ and js/ * in OFELIA_DIR/expedient/src/static/expedient/clearinghouse/media/myTheme/.
* Open the template dir OFELIA_DIR/expedient/src/templates/ and create the directory myTheme/.
* Create the necessary directories in OFELIA_DIR/expedient/src/templates/myTheme/ to obtain the same structure as in OFELIA_DIR/expedient/src/templates/default/ *.
* Open the template directory OFELIA_DIR/expedient/src/python/vt_plugin/views/templates/ and create the directory myTheme/.
* Place the content of myTheme(images, js, htmls, css...) in the correct folder and restart apache server.

### Example: Theme Manager in optin_manager

In this example a theme called myTheme will be created in optin_manager

* Edit localsettings.py in OFELIA_DIR/optin_manager/src/python/openflow/optin_manager/ and set the var THEME = 'myTheme'
* Open the the media dir in OFELIA_DIR/optin_manager/src/static/openflow/optin_manager/media/ and create the directory myTheme/.
* create the directory js/ * in OFELIA_DIR/optin_manager/src/static/openflow/optin_manager/media/myTheme/
* Open the template dir in OFELIA_DIR/optin_manager/src/templates/default/openflow/optin_manager/ and create the directory myTheme
* Create the necessary directories in OFELIA_DIR/optin_manager/src/templates/default/openflow/optin_manager/myTheme to obtain the same structure as in OFELIA_DIR/optin_manager/src/templates/default/openflow/optin_manager/deafult *.
* Place the content of myTheme(images, js, htmls, css...) in the correct folder and restart apache server.
 
### *NOTE: Please note that you only need to create the directories, or paths, of files you want to replace from the custom theme. I.e. if you only need to replace the logo of the OCF in Expedient, then you would only need to create the img dir path and place there the new logo with the name logo-expedient.png .





