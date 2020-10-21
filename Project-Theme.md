# Project Theme 
## Developed using Styled-Components
### Configuration
Go to the src/styles folder. Then look up for the Theme.js file. Inside, you'll see the following code:

```javascript
const Theme = {
  colors: {
    primary: '#D97441',
    secondary: '#4FA8C2',
    tertiary: '#D29849',
    lightGray: '#BFBFBF',
    darkGray: '#595A5A',
    success: '#7D96F7',
    warning: '#ffc107',
    info: '#ffc107',
    danger: '#D81C23',
  },
  fonts: {
    fontsFamily: 'Comfortaa',
  },
};

export default Theme;
```

Those are the default values for the project. Furthermore, you are able to change those values whenever is considered necessarily.

### Usage
In the component or page file you want, firstable import the following libraries:

```javascript
import styled, { ThemeProvider } from 'styled-components';
import Theme from '../../styles/Theme';
```

The **ThemeProvider** is the wrapper component which contains all the properties. Also, the **Theme** object, which is an object literal with the properties we reference in our styled-components.