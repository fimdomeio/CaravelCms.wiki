Example code on how to debug your app with debugBar

Depending on where you are you might need to set `use \Debugbar` to run this examples

### Error
<pre>
$debugArray = ['Testing', 1,2,3];
Debugbar::error("example debugging messages generated at ".basename(__FILE__)." around line ".__LINE__);
<pre>
		Debugbar::info($debugArray);
		Debugbar::warning('You\'d better watch out..');
		Debugbar::addMessage('Next I\'ll show you how to list all the table fields', 'custom Label');
		//get database collumns
		Debugbar::info(\DB::connection()->getSchemaBuilder()->getColumnListing("boats"));
