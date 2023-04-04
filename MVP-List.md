## 1. Menu
 - Logged in user can create a new menu, edit existing menu(title, etc), also have the ability to delete a menu they own.
 - Any user can browse through any menu created by other users. In this use case, I want the QR code to scan directly into the current restaurants menu. 

## 2. SubMenus
- Logged in user can create new sub menus for any existing menus they own. edit the titles of their sub menus, and delete any sub menus.(might have to worry about cascade deleting items?)
- Any user can browse through each of a menu's sub menu.

## 3. SubMenuItems
- Logged in user can create new submenu items for any submenu they own, along with edit / delete.
- CRUD for an items price, name, and previewImage.
- users can see a list of ingredients for the sub menu item.
- users can see the tags for the sub menu item.
- users can browse through images of each sub menu item.
- users can add sub menu item to card.
- users can add notes / modifications to the sub-items before sending to cart.

## 4. Tags
- Logged in users are able to create / update / delete Tags for their menu.
- Logged in users can create associations for tags and sub menu items.

## 5. Cart / Current Order
- users can add or subtract quantity from an item in a cart. if an item goes from 1 to 0, it will remove the item.
- users will be able to see the item, and its modifications and additional price per item.
- users will be able to see the total price before tax.
- users can open and view their cart no matter where they are in the site.

## 6. Search function
- users can search for specific items or tags
- search bar will be able to display searches for both item names and tags.


