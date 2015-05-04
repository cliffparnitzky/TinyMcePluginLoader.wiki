## Adding a simple plugin

**=>** add to _TinyMceMyPlugin/config/config.php_:

`$GLOBALS['TINY_PLUGINS'][] = 'myplugin';`

## Adding a plugin with a button

**=>** add to _TinyMceMyPlugin/config/config.php_:

`$GLOBALS['TINY_PLUGINS'][] = 'myplugin';`

`$GLOBALS['TINY_BUTTONS_1'][] = 'separator,myplugin';`

(`$GLOBALS['TINY_BUTTONS_2']` or `$GLOBALS['TINY_BUTTONS_3']` could also be used)
(buttons will always be added to the end of a button bar)

## Adding a plugin with complex config

**=>** implement HOOK: _editTinyMcePluginLoaderConfig_

add to _TinyMceMyPlugin/config/config.php_:

    $GLOBALS['TL_HOOKS']['editTinyMcePluginLoaderConfig'][] = array('TinyMceMyPluginClass', 'myEditTinyMcePluginLoaderConfig');

add to _TinyMceMyPlugin/TinyMceMyPluginClass.php_:

	public function myEditTinyMcePluginLoaderConfig ($arrTinyConfig) {
		// edit the config here
		// e.g. add additional config rows
		// e.g. modify existing rows
		// e.g. remove rows

		return $arrTinyConfig;
	}