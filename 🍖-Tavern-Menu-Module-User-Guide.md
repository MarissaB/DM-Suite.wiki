Overview: A menu is a collection of menu items. Each item has a name, description, cost, and type. The description is an optional field while the others are required. Cost is generally expressed as a measure of gold for decimals.

## Menu Functions

### Creating a new menu

By default, a new menu is created when opening the Menu Editor in a new session. You can create a new menu at any time by clicking the "Create New Menu" button.

Warning: If the current menu has not been saved or exported recently, a dialog will pop up to confirm whether you want to discard your unsaved changes.

### Importing an existing menu from a file
1. Click the "Import Menu from File" button.
2. Select the menu file you wish to import.

**Warning: If the current menu has not been saved or exported recently, a dialog will pop up to confirm whether you want to discard your unsaved changes.**

### Exporting the current menu to a file
1. Click the "Export Menu to File" button.
2. Save the menu file. The default title of the file is the menu name.

### Saving a menu to the database
1. Click the "Save to DB" button.
2. A dialog message with a success or failure will appear.

### Searching the database for saved menus
1. Set a keyword or phrase to search via the search boxes for the Name and Location fields. If no keyword is set, all menus in the database will be returned.
2. Selecting a menu in the search results will display its details on the right as the current menu.

**Warning: If the current menu has not been saved or exported recently, a dialog will pop up to confirm whether you want to discard your unsaved changes.**

### Editing an existing menu in the database
1. Select the menu you want to edit from the search results.
2. Edit the Location and Menu Items. If the Name is edited, a new record will be created instead of updating the existing record. The Name of a menu cannot be changed, but you can save off a copy with a different name and later delete the old one.
3. Click the "Save to DB" button.
4. A dialog message with a success or failure will appear.

### Deleting a menu from the database
1. Select the menu you want to delete from the search results.
2. Click the "Delete Menu" button. A dialog will show asking to confirm the deletion.
3. A dialog message with a success or failure will appear.

***

## Menu Item Functions

### Adding new menu items to the database
1. Click the "New Menu Item" button. A dialog will show with entry fields.
2. Fill out the fields for the new menu item. All fields except the Description are required. Cost must be expressed as an integer or decimal or the new menu item will not be added.
3. Click the "Create" button.
4. A dialog message with a success or failure will appear.

### Searching the database for menu items
1. Select at least one type to search. By default all types are selected. If no types are selected, no results will be returned.
2. (Optional) Minimum and maximum cost values. The search is inclusive for the min and max, so searching for items that cost between 0.1 and 9 will include items that cost 0.1 and 9 as well.
3. (Optional) Set a keyword or phrase to search via the search box. If no keyword is set, all menu items in the database will be returned.
4. Click the search button. Results will be displayed below. A count of the results found will be displayed near the search box.

### Adding menu items to the current menu
1. Search the database for the desired menu item(s).
2. Select at least one menu item from the search results.
3. Click the "Add Selected" button to add the selected item(s) to the current menu.

**Error: If no search results are selected.**

**Warning: If any items already exist in the menu, a warning message will be shown and only non-duplicate items will be added to the menu.**

### Removing menu items from the current menu
1. Select at least one menu item from the current menu.
2. Click the "Remove Selected" button to remove the selected item(s) from the current menu.

**Error: If no current menu items are selected.**

### Editing an existing menu item in the database
1. Select the menu item you want to edit from the search results. A dialog will show with entry fields.
2. Fill out the fields that you want to change. Cost (expressed as an integer or decimal) and Type are required. The Name of a menu item cannot be changed, but you can save off a copy with a different name and later delete the old one.
3. Click the "Save Changes" button.
4. A dialog message with a success or failure will appear.

### Deleting menu items from the database
1. Select the menu item(s) that you want to delete in the search results.
2. Click the "Delete Item(s)" button. A dialog will show asking to confirm the deletion.
3. A dialog message with a success or failure will appear.