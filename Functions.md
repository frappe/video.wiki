## Functions

Welcome to the Frappe Video. This is a tutorial on various functions used for creating script videos. Using this functions, you can create a video for any application based on Frappe Framework.

#### Template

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

#### Speak

Speak will generate a voice using text-to-voice functionality of your OS.

`await f.speak(`Hello World`)`

Ensure that you have defined the voice correctly in the `use_voice` function in the template section.

#### Go to Desk

Clicking on the home (E) Icon will navigate you to Desk.

`await f.goto_desk()`

#### Click Icon

If you are on the mains desk and wants to click on the desk icon, then use this function.

`await f.click_icon("Accounts")`

### click_notification

### click_user_button

### click_help_button

### Search

### Click List Item

If you are on the list view, and wish to click on the 

### Click Link

### Click Element

### click_dropdown_item

### Click Primary Button

### Scroll

### Scroll to Element

###Upload File

## Form (controlled)

### Fill Field

### Get Field

### Check

### Uncheck

### Index

### Click Primary Icon

### Click Form Button

### Click Toolbar Button

### Set Sidebar Image

## Form Child Table

### Open Row

### Add Row

### Insert Above

### Insert Below

### Close Row

### Scroll to Section

### Scroll to Element
