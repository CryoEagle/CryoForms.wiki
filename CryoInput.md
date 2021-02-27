# CryoInput 

```jsx
import { CryoInput } from 'cryoforms';

const Index = () => {
    return (
        <CryoInput 
            autoComplete={"off"}
            name="number"
            label="Number" 
            rules={[
            {required: true, errorMessage: "Please enter number"},
            {type: 'number', errorMessage: 'Enter valid number please'}]} 
        />
    );
}
```

## API

| Property         | Description                                                  | Type       | Default |
| ---------------- | :----------------------------------------------------------- | ---------- | ------- |
| label            | The label text displayed above input.                        | `string`   | -       |
| placeholder      | Text inside input when input is empty.                       | `string`   | -       |
| name             | Required property sended when form is valid and CryoButton was pressed. | `string`   | -       |
| description      | More information displayed under input.                      | `string`   | -       |
| type             | Html input type.                                             | `string`   | -       |
| rows             | Rows used by type textarea.                                  | `int`      | -       |
| rules            | Documentation for rules is in progress, currently unavaible. | `object`   | -       |
| autoComplete     | Turn off autocomplete by typing autoComplete="off".          | `string`   | -       |
| inputProps       | Your properties inside input.                                | `object`   | -       |
| errorMessProps   | Your properties inside error message.                        | `object`   | -       |
| onNotValidChange | Function called when not valid change is registered.         | `function` | -       |
| onValidChange    | Function called when valid change is registered.             | `function` | -       |
| descriptionProps | Your properties inside description                           | `object`   | -       |
| defaultValue     | Set default value (state can't be used and is not used in core for this) | `string`   | -       |



**Rules for writing rules**

Rules are written in array with objects, `errorMessage` for every rule is required.

Example: `rules={[ { required: true, errorMessage: 'This input is required' }, { minLength: 5, errorMessage: 'Input needs 5 characters' } ]}`

**List of rules for `CryoInput`**

| Property Name | Value Type | Description                                                  |
| ------------- | ---------- | ------------------------------------------------------------ |
| `required`    | `bool`     | User must write something in this input.                     |
| `minLength`   | `number`   | How many character must user write in this input.            |
| `type`        | `string`   | Value type is acting like in HTML, but more fancy looking, try use type `number` |

More rules are in development, create issue or write us a message if you want something special.

