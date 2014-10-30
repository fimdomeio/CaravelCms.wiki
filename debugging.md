Example code on how to debug your app with debugBar

Depending on where you are you might need to set `use \Debugbar` to run this examples

### Error

<pre>
$debugArray = ['Testing', 1,2,3];
Debugbar::error("example debugging messages generated at ".basename(__FILE__)." around line ".__LINE__);
</pre>

### Info

<pre>
Debugbar::info($debugArray);
</pre>

### Warning
<pre>
Debugbar::warning('You\'d better watch out..');
</pre>

### Custom
<pre>
Debugbar::addMessage('Next I\'ll show you how to list all the table fields', 'custom Label');
</pre>

### useful snippets

- get database collumns
<pre>Debugbar::info(\DB::connection()->getSchemaBuilder()->getColumnListing("boats"));</pre>
