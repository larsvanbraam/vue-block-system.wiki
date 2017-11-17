Buttons are pretty common in fancy websites to make sure you keep them structured and in the same directory I've added a template for buttons. 

# Generating a button
To generate a button from the templates run the following command from the root of your project

```sh
sg button-component [ButtonName]
```

**Note:** *The first time you generate a button you need to make sure `src/component/button` exists. If it doesn't you'll have to create it manually or run the seng enerator in [forced mode](https://github.com/mediamonks/seng-generator#generate)*

# Added data to the button
When creating a button you need to provide a couple of props:

1. **type**
	- Type: `LinkType` 
	- Required: `true`
2. **label**
	- Type: `string`
	- Required: `true`	
3. **link**	
	- Type `ILink`
	- required: `false` - the link is only required if the type is set to LinkType.LINK

**Action example:**

```html
<ButtonFoo 
  label="Click me" 
  :type="ButtonType.ACTION" 
  @click="handleClick" />
```

**Link example:**

```html
<ButtonFoo 
  label="Click me" 
  :type="ButtonType.LINK" 
  :link="{
    type: LinkType.INTERNAL,
    target: 'path/to/page',
    title: 'Click me',
  }" />
```