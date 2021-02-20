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
| ---------------- | ------------------------------------------------------------ | ---------- | ------- |
| label            | The label text displayed above input.                        | `string`   | -       |
| placeholder      | Text inside input when input is empty.                       | `string`   | -       |
| name             | Required property sended when form is valid and CryoButton was pressed. | `string`   | -       |
| description      | More information displayed under input.                      | `string`   | -       |
| type             | Html input type.                                             | `string`   | -       |
| rows             | Rows used by type textarea.                                  | `int`      | -       |
| rules            | Documentation for rules is in progress, currently unavaible. | `object`   | -       |
| display          | Property is in development.                                  | `string`   | -       |
| autoComplete     | Turn off autocomplete by typing autoComplete="off".          | `string`   | -       |
| inputProps       | Your properties inside input.                                | `object`   | -       |
| errorMessProps   | Your properties inside error message.                        | `object`   | -       |
| onNotValidChange | Function called when not valid change is registered.         | `function` | -       |
| onValidChange    | Function called when valid change is registered.             | `function` | -       |
| descriptionProps | Your properties inside description                           | `object`   | -       |


