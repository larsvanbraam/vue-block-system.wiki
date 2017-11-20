Buttons are pretty common in fancy websites to make sure you keep them structured and in the same directory I've added a template for creating buttons.

# Generating a button
To generate a button from the templates run the following command from the root of your project

```sh
sg button-component [ButtonName]
```

**Note:** *The first time you generate a button you need to make sure `src/component/button` exists. If it doesn't you'll have to create it manually or run the seng enerator in [forced mode](https://github.com/mediamonks/seng-generator#generate)*

# Button data
When creating a button you need to provide a couple of props:

1. **type**
	- Type: `LinkType` 
	- Required: `true`
2. **label**
	- Type: `string`
	- Required: `false`	
3. **link**	
	- Type `ILink`
	- required: `false` - the link is only required if the type is set to LinkType.LINK

# Button Types
There are two types of buttons that can be used.

## Actions
Actions are buttons that `$emit()` a click event to the parent, they are the most basic option there is:

```html
<ButtonDummy
  @click="handleButtonClick"
  componentId="ButtonDummy"
  title="Title goes here"
  label="Label goes here"
  :type="ButtonType.ACTION" />
```

## Links
Links are buttons that link to something in the site. Currently there are 4 different types of links supported in the vue-block-system.

### Internal
Internal links are links that redirect the user to another page within the current application.

```html
<ButtonDummy
  componentId="ButtonDummy"
  title="Title goes here"
  label="Label goes here"
  :type="ButtonType.LINK"
  :link="{
    type: LinkType.INTERNAL,
    target: '/dummy-target'
  }" />
```

### External
External (blank) links are links that redirect the user to another external page within a new window.

```html
<ButtonDummy
  componentId="ButtonDummy"
  title="Title goes here"
  label="Label goes here"
  :type="ButtonType.LINK"
  :link="{
    type: LinkType.EXTERNAL_BLANK,
    target: 'http://www.github.com/larsvanbraam'
  }" />
```

### External (blank)
External links are links that redirect the user to another external page but within the current window

```html
<ButtonDummy
  componentId="ButtonDummy"
  title="Title goes here"
  label="Label goes here"
  :type="ButtonType.LINK"
  :link="{
    type: LinkType.EXTERNAL,
    target: 'http://www.github.com/larsvanbraam'
  }" />
```

### Scroll to next block
Sometimes you want to be able to let the user scroll to the next block within a page. When the type is set to scroll to next block the system will look for the next block in the page and scroll there.

```html
<ButtonDummy
  componentId="ButtonDummy"
  title="Title goes here"
  label="Label goes here"
  :type="ButtonType.LINK"
  :link="{
    type: LinkType.SCROLL_TO_NEXT_BLOCK
  }" />
```

### Custom button events
You might want to have a custom event specific for your application. This can be done by providing any other link type that described above. For example when you would provide `dummy-event` this event will be triggered on the customButtonEventDispatcher that's part of the vue-block-system. You can listen to this event and trigger custom functions.

```html
<ButtonDummy
  componentId="ButtonDummy"
  title="Title goes here"
  label="Label goes here"
  :type="ButtonType.LINK"
  :link="{
    type: 'dummy-event'
  }" />
```

```javascript
import { customButtonEventDispatcher, CustomButtonEvent } from 'vue-block-system';

...
customButtonEventDispatcher.addEventListener(CustomButtonEvent.FIRE, event => {
  switch(event.data.event) {
    case 'dummy-event':
      console.log('The dummy event was triggered');
    break;
    default: 
    // No default
    break;
  }
})
...
```