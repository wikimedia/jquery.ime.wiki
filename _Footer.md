For a very, very quick start add the following lines to LocalSettings.php of your MediaWiki setup:

wfLoadExtension( 'UniversalLanguageSelector' );

By default, ULS will appear at personal toolbar position. If you want ULS at interlanguage position, add the following line:

$wgULSPosition = 'interlanguage';