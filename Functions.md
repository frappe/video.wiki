## Functions

Welcome to the Frappe Video. This is a tutorial on various functions used for creating script videos. Using this functions, you can create a video for any application based on Frappe Framework.

### Template

Following is the standard template to be added for each video. This section contains many functions needs to run the Testcafe script.

```
import { Selector } from 'testcafe';
import f from '../lib';


fixture("Test Video")
    .page ("http://example.erpnext.com/login");

test('Template for test video on Frappe', async t => {
	
	await f.login('users@example.com', 'your-password')
	await f.setTestSpeed(0.75).wait(500)
	await f.use_voice("samantha")

//add video functions here.   

})
```

### Speak

Speak will generate a voice using text-to-voice functionality of your OS.

```await f.speak(`
         Hello World
         `)```

Ensure that you have defined the voice correctly in the `use_voice` function in the template section.

## Desk

Following are the list of functions which will be 

### Go to Desk

`await f.goto_desk()`

### Click Icon

### Click List Item

### Click Link

## Form

## Index

### Click Primary Button

### Fill Field

## Modal

### Open Child table

### Add Row Above

### Add Row Below

### Close Modal

### Mouse Hover

### Scroll to Section

### Scroll to Element

### Print Icon

### Click Element

### click_notification

### click_user_button

### click_help_button

### click_dropdown_item
