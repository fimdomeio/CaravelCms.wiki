##Listing Content
`@include('caravel::admin.elements.list')`

#Adding and editing content
Open a form:

    @if(!isset($contents))
   	{{ Form::open(array('action' => '\Fimdomeio\Caravel\BoatsController@store', 'files' => true)) }}
	@else
	{{ Form::model($contents, 
    array(
			'route' => array('boats.update', $contents->id),
			'files' => true,
			'method' => 'put'
		)
	)}}
    @endif

Close a form:
    <div class="col-md-12 mmt lmb text-center">
   	{{Form::submit('Save', array('class' => 'btn btn-success btn-lg')) }}
    </div>
    {{ Form::close() }}



## Forms

We provide some simple macros to generate bootstrap compatible forms easily.

Currently it creates the encompassing div the label and the input field. Currently there are macros for **text** **password** and **textArea** and **Radio Buttons** Fields. More will be added as needed.

You can take a look at the file at `views/macros/form.php`

#### text 
`{{Form::textField('fieldname', 'label')}}`

#### password 
`{{Form::passwordField('fieldname', 'label')}}`

#### textArea
`{{Form::textareaField('fieldname', 'label')}}`

#### RadioButtonsField
    {{Form::radioButtonsField('published', [
      ['value' => VALUE, 'label' => 'BUTTONLABEL', 'checked' => true/false]
      ['value' => VALUE, 'label' => 'BUTTONLABEL']
    ])}}
