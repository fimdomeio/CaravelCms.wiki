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


Ex.
`{{Form::textField('name', 'Name')}}` generates:

    <div class="form-group">
      <label for="id-field-name" class="control-label">Name</label>
      <input class="form-control" id="id-field-name" name="name" type="text">
    </div>