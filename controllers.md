Right now the best way to create a new controller is just to copy one of the examples ones located at
`workbench/fimdomeio/caravel/src/controllers`

The controllers expect some variables to be set in the constructor that will get you up and running with a CRUD (create read update delete) system in no time

### Title

`$this->title  = 'Boats';`

## list of fields to show on index page

`$this->fields = ['name', 'build_date'];`


### Buttons.
if not present creates an ADD button automagically. Set an empty array if you don't want any
<pre>
$this->indexButtons = [
  [
    'title' => 'add Saillors',
    'url' => '/sailors/create'
  ],
];
</pre>