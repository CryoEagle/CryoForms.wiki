# CryoSwitch

```jsx
import { CryoSwich } from 'cryoforms';

const Index = () => {
    return (
        <CryoSwitch defaultValue={true} name="switch" label="Example switch" />
    );
}
```

## API

| Property         | Description                                                  | Type       | Default |
| ---------------- | :----------------------------------------------------------- | ---------- | ------- |
| defaultValue     | Set default value (state can't be used and is not used in core for this)  | `bool`   | -       |
| onColor          | Color of switch when value is true.                          | `string`   | #ff5722 |
| label            | The label text displayed next to switch.                     | `string`   | -       |
| name             | Required property sended when form is valid and CryoButton was pressed. | `string`   | -       |
