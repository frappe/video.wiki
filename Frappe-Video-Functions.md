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

#### Desk Icon

If you are on the Desk (with icons) and wants to click on the specific desk icon, you can use this function.

`await f.click_icon("Accounts")`

#### Desk Notification

The top bar of Desk has an icon for Notifications (on the right). Use this function to click on the notification icon.

`await f.click_notification()`

#### Desk - User Details Section

The top bar of Desk has the option to access your Profile and other particular about your Frappe instance. To click on User button, use:

`await f.click_user_button()`

#### Desk - Help Section

The top bar of Desk has the option to access help content. To click on this option, use:

`await f.click_help_button()`

#### Search

To make a search from the search bar, use:

`await f.search("write text","Exact Value")`

For example, if I want to open New Sales Order from search, then values will be as follows.

await f.search("new sales or","New Sales Order")

Based on this, the system will just type the text "new sales or". Based on the typed text, it will select value "New Sales Order" from auto-suggest. With theses steps, new Sales Order will open.

#### Click List Item

If you are on the list view (like Quotation Item), and wish to open specific record, then use this function.

`await f.click_list_item("Document Title")`

If a document title is generated based on Customer Name, then enter exact Customer Name in place of Document Title.

`await f.click_list_item("Apple Co.")` 

If you are on the Employee list, then for opening specific Employee, use:

`await f.click_list_item("John Doe")()` 

#### Click Module Item

If you are on the module page, and want to click on the specific link, use:

`await f.click_module_item("module item name")`

For example, if I am on the Buying module's page, and want to open Purchase Order List.

`await f.click_module_item("Purchase Order")`

#### Click Element

Use this function to click on any generic element.

`await f.click_element('a', 'Show tax break-up')`

The first parameter will be the HTML element (like a, button, div etc.)

The second parameter will be the text in the element.

#### Click Dropdown Item

Use this function to select an option from alreary open dropdown menu.

`await f.click_dropdown_item("Invoice")`

Example, if you want to make a Sales Invoice from Sales Order, then use:

`await f.click_toolbar_button("Make")` and then
`await f.click_dropdown_item("Invoice")`

#### Click Primary Button

#### Scroll

#### Scroll to Element

#### Upload File

`await f.upload_file('./images/Hermione Granger.png')`

### Form (controlled)

#### Fill Field

#### Click Primary Icon

#### Click Form Menu

#### Click Toolbar Button

#### Set Sidebar Image

`await f.set_sidebar_image('./images/Hermione Granger.png')`

### Form Child Table

#### Open Row

#### Add Row

#### Insert Above

#### Insert Below

#### Close Row

#### Scroll to Section

#### Scroll to Element
