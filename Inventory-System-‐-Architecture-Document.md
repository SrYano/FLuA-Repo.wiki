### Inventory System Architecture Document

#### **1\. Introduction**

##### **1.1 System Overview**

- This Inventory System is designed for a Unity-based game to allow players to view, organize, and manage their in-game items.
- The system provides functionality for adding, removing, and moving items between inventory slots using drag-and-drop mechanics.
- The focus is on implementing the base functionalities without overcomplications, laying a foundation for future enhancements such as:
  - New item types
  - Slot types
  - Complex UI interactions
  - Additional inventory mechanics

##### **1.2 Goals and Constraints**

- **Goals:**
  - Develop a functional and robust inventory system with core features.
  - Ensure the system is scalable and extensible for future enhancements.
  - Maintain a clear separation between data management and user interface.
  - Utilize an event-based architecture for component communication.
- **Constraints:**
  - Initial inventory size of 16 slots, with potential to change in the future.
  - No implementation of item stacking, complex visual feedback, or selection mechanics at this stage.
  - Focus on mouse and keyboard input methods (PC platform).
  - Avoid overcomplicating the system during the initial implementation phase.

---

#### **2\. Inventory Operations**

##### **2.1 Add and Remove Items**

- **Add Items:**
  - Players can add items to their inventory.
  - When an item is added, the system creates an instance of the item in the game UI.
  - The item is placed in the next available free slot in the inventory grid.
  - If the inventory is full, the item cannot be added.
- **Remove Items:**
  - Players can remove items from their inventory.
  - Removing an item destroys its corresponding GameObject in the Unity UI.
  - The slot previously occupied by the item becomes empty and available for new items.

##### **2.2 Item Instantiation and Destruction**

- **Instantiation:**
  - Adding an item involves creating a new instance of the Item prefab using the ItemFactory.
  - The instantiated item is initialized with data from its associated ItemData ScriptableObject.
  - The item is visually represented within the ItemContainer of an InventoryItemSlot.
- **Destruction:**
  - Removing an item involves destroying the Item GameObject from the UI.
  - Proper cleanup ensures that references are cleared and memory is managed effectively.

##### **2.3 Drag-and-Drop Functionality**

- **Dragging Items:**
  - Players can click and hold an item to initiate dragging.
  - The item's UI element follows the cursor movement during the drag.
  - The system uses Unity's drag-and-drop handler interfaces (IBeginDragHandler, IDragHandler, IEndDragHandler) to manage drag events.
- **Dropping Items:**
  - Items can be dragged and dropped between different InventoryItemSlot instances.
  - Upon dropping:
    - If the target slot is empty and accepts the item type, the item snaps into the slot.
    - If the target slot is occupied, the system swaps the dragged item with the item in the target slot.
    - If the drop location is invalid, the item snaps back to its original slot.

##### **2.4 Slot Management**

- **Inventory Slots:**
  - The inventory consists of multiple InventoryItemSlot instances arranged in a grid using Unity's GridLayoutGroup.
  - Each slot functions as an item holder, managing references to the contained Item instance.
- **Slot Types:**
  - Initially, all slots are general-purpose (InventoryItemSlot).
  - Specialized slot types include:
    - **EquippedItemSlot:** Accepts specific item types (e.g., Weapons, Armor, Consumables) and may restrict categories using predefined enums such as WeaponCategory, ArmorCategory, or ConsumableCategory.

##### **2.5 Visual Synchronization**

- **UI Updates:**
  - The system ensures that the visual representation of the inventory UI remains synchronized with the underlying data model.
  - Changes in the inventory data (addition, removal, movement of items) trigger UI updates through the event-based architecture.
- **Snapping Behavior:**
  - Upon dropping an item, its transform is adjusted to align precisely with the target slot's ItemContainer, ensuring visual consistency.

---

#### **3\. System Components**

##### **3.1 Item System**

- **ItemData (ScriptableObject):**
  - Holds static data for items, such as name, description, type, and icon sprite.
  - Shared across all instances of the same item type.
- **Item (MonoBehaviour):**
  - Represents an instance of an item in the game UI.
  - Holds a reference to its associated ItemData.
  - Manages instance-specific attributes (e.g., durability, value) defined directly within the class.
- **ItemFactory (MonoBehaviour):**
  - Centralizes the creation of items based on ItemData.
  - Dynamically adds specific behaviors to items (e.g., WeaponBehavior, ArmorBehavior, ConsumableBehavior) based on their type.
  - Ensures consistent instantiation and initialization of item GameObjects.
- **Specific Item Data Types:**
  - **WeaponData:** Defines attributes such as damage, attack speed, and WeaponCategory.
  - **ArmorData:** Defines attributes such as defense, weight, and ArmorCategory.
  - **ConsumableData:** Includes attributes like number of uses, effect description, and ConsumableCategory.

##### **3.2 Inventory Slots**

- **ItemSlot (Base Class):**
  - Generic slot class containing common functionalities for all slot types.
  - Manages the item it contains and basic UI interactions.
  - Handles drag-and-drop operations through IDropHandler.
- **InventoryItemSlot (Derived Class):**
  - Specialized slot class for inventory-specific behaviors.
  - Interacts with the InventoryManager.
  - Manages item placement within the inventory UI.
- **EquippedItemSlot (Derived Class):**
  - Enforces restrictions based on item types and categories.
  - Supports equipping and unequipping logic through InventoryEvents.
  - Handles updates to the player's equipment system.

##### **3.3 Inventory Manager**

- **InventoryManager (Singleton MonoBehaviour):**
  - Centralized manager for inventory data and logic.
  - Handles adding, removing, and moving items within the inventory.
  - Delegates item creation to ItemFactory.
  - Manages interactions between inventory data and the UI through InventoryEvents.
  - Implements the Singleton pattern using Unity's standard approach.

##### **3.4 Inventory UI**

- **InventoryUI (MonoBehaviour):**
  - Manages the visualization of the inventory in the UI.
  - Handles instantiation and arrangement of InventoryItemSlot instances.
  - Subscribes to InventoryEvents to update the UI based on inventory data changes.
  - Maintains a DragLayer to ensure proper rendering of dragged items.

##### **3.5 Event Management**

- **InventoryEvents (Singleton or Static Class):**
  - Central hub for all inventory-related events.
  - Defines events for item actions (e.g., OnItemAdded, OnItemRemoved, OnItemMoved, OnItemUsed, OnItemEquipped, OnItemUnequipped).
  - Provides methods to invoke these events with appropriate parameters.
  - Ensures consistent event management across the system.

---

#### **4\. Core Architectural Design**

##### **4.1 Class Diagrams**

- **Class Structure:**
  - **ItemData:** Fields for Name, Description, Type, Icon; data container.
  - **Specific Item Data:** Includes WeaponData, ArmorData, ConsumableData with type-specific fields.
  - **Item:** Fields for Data, Durability, Value; methods for initialization, drag-and-drop handling.
  - **ItemFactory:** Creates and initializes items based on ItemData.
  - **ItemSlot:** Fields for ContainedItem; methods for item acceptance and drop handling.
  - **EquippedItemSlot:** Restricts accepted items based on type and category.
  - **InventoryManager:** Fields for item list and reference to InventoryUI; methods for adding, removing, and moving items.
  - **InventoryUI:** Fields for slot list; methods for UI initialization and slot updates.
  - **InventoryEvents:** Event definitions for inventory actions.

##### **4.2 Data Flow**

- **Item Addition:**
  - InventoryManager.AddItem(ItemData data) is called.
  - Uses ItemFactory to create the item.
  - Adds the item to the inventory list and assigns it to a slot.
  - Invokes InventoryEvents.OnItemAdded.
- **Item Removal:**
  - InventoryManager.RemoveItem(Item item) is called.
  - Removes the item from the inventory list and clears its slot.
  - Invokes InventoryEvents.OnItemRemoved.
- **Item Movement:**
  - InventoryManager.MoveItem(Item item, ItemSlot targetSlot) is called.
  - Updates inventory data and slot assignments.
  - Invokes InventoryEvents.OnItemMoved.

##### **4.3 User Interface Structure  

<br/>Unity Hierarchy:**

_InventoryManager (Singleton GameObject with InventoryManager script)_

_InventoryEvents (Singleton or Static Class)_

_InventoryUI (GameObject with InventoryUI script)_

_Canvas_

_├── Inventory (GameObject)_

_| ├── Items (GameObject with GridLayoutGroup)_

_| ├── InventoryItemSlot (Prefab Instance)_

_| ├── SlotBackgroundImage (UI Image)_

_| └── ItemContainer (Transform)_

_├── DragLayer_

- **InventoryItemSlot Prefab:**
  - Contains SlotBackgroundImage for visual representation.
  - Includes ItemContainer as a placeholder for the Item UI element.
  - Attached InventoryItemSlot script.
- **EquippedItemSlot Prefab:**
  - Restricts item types and categories.
  - Includes logic for equipping and unequipping items.
- **Item Prefab:**
  - UI Image to display the item's icon.
  - Attached Item script.
  - Represented as a GameObject in the Unity UI.
- **GridLayoutGroup Usage:**
  - The Items GameObject uses GridLayoutGroup to organize InventoryItemSlot instances in a grid layout.
  - Automatically arranges slots based on specified cell size and spacing.

---

#### **5\. Component Interactions**

##### **5.1 Item Interaction Flow**

- **Selection:**
  - Player clicks on an Item in the UI.
  - Item.OnClick() is invoked.
  - The item becomes selected.
  - Selection functionality is noted for future implementation to display item information.
- **Dragging:**
  - Item.OnBeginDrag() is called when the player starts dragging the item.
  - Item.OnDrag() moves the item's UI element following the cursor.
  - The item raises InventoryEvents.OnItemDragStart.
- **Dropping:**
  - Player releases the mouse button over an ItemSlot.
  - ItemSlot.OnDrop(PointerEventData eventData) is called.
  - InventoryManager.MoveItem(item, targetSlot) updates inventory data.

##### **5.2 Drag-and-Drop Mechanics**

- **Implementation:**
  - Utilizes Unity's drag-and-drop handler interfaces:
    - IBeginDragHandler, IDragHandler, IEndDragHandler for the Item class.
    - IDropHandler for the ItemSlot class.
- **Reparenting During Dragging:**
  - **DragLayer Implementation:**
    - A dedicated DragLayer GameObject is introduced within the Canvas hierarchy to manage the rendering order of dragged items.
    - Ensures that dragged items render above all other UI elements during drag operations.
  - **Hierarchy Adjustment:**
    - **OnBeginDrag:**
      - Reparent the Item GameObject to the DragLayer.
      - Disables raycast blocking to allow UI interactions during dragging.
    - **OnEndDrag:**
      - Reparent the Item back to its original InventoryItemSlot or the target slot based on the drop result.
      - Re-enables raycast blocking to restore normal UI interactions.
- **Valid Drop:**
  - If targetSlot.AcceptsItem(item) returns true:
    - Items are swapped if targetSlot contains another item.
    - The item's transform is reparented to the targetSlot.ItemContainer.
    - The item snaps to the slot's position.
- **Invalid Drop:**
  - If targetSlot.AcceptsItem(item) returns false:
    - The item snaps back to its original slot.
    - No changes are made to the inventory data.
- **Snapping Behavior:**
  - Upon dropping, the item aligns its transform to match the ItemContainer position.
  - Ensures visual consistency within the inventory UI.

##### **5.3 Event Flow**

- **Detailed Event Sequence During Item Movement:**
  - **Item Drag Start:**
    - User begins dragging an item.
    - Item.OnBeginDrag() is invoked.
    - InventoryEvents.OnItemDragStart is raised.
  - **Item Dragging:**
    - Item.OnDrag() updates the item's position to follow the cursor.
  - **Item Drop:**
    - User releases the mouse button over a target slot.
    - Item.OnEndDrag() is invoked.
    - ItemSlot.OnDrop(PointerEventData eventData) is called on the target slot.
  - **Inventory Update:**
    - InventoryManager.MoveItem(item, targetSlot) is called.
    - Updates the inventory data model.
    - Handles swapping items if necessary.
  - **Event Invocation:**
    - InventoryEvents.OnItemMoved is raised with the item and target slot.
  - **UI Update:**
    - InventoryUI listens to OnItemMoved.
    - Updates the UI to reflect the new item positions.
  - **Data Synchronization:**
    - The UI remains synchronized with the inventory data model through event-driven updates.

---

#### **6\. Implementation Details**

##### **6.1 ScriptableObjects for ItemData**

- **Definition:**
  - ItemData assets are created in the Unity Editor.
  - Contain immutable data shared across all instances.
- **Usage:**
  - Passed to Item.Initialize(ItemData data) during instantiation.
  - Allows for easy addition and modification of item types.

##### **6.2 Prefab Structure**

- **ItemSlot Prefab:**
  - Contains the necessary UI elements and scripts.
  - Used to instantiate inventory slots dynamically.
- **Item Prefab:**
  - Consists of an image component and the Item script.
  - Represents the visual aspect of an item in the UI.
  - Implemented as a GameObject within the Unity UI hierarchy.
- **Instantiation:**
  - Slots and items are instantiated from prefabs.
  - Managed by the InventoryUI during initialization and when the inventory size changes.

##### **6.3 Input Handling**

- **Input System:**
  - Utilizes Unity's new Input System.
  - Focused on mouse and keyboard inputs for PC platforms.
- **Input Handling Mechanisms:**
  - **Item Class:**
    - Implements IPointerClickHandler, IBeginDragHandler, IDragHandler, IEndDragHandler.
    - Handles mouse clicks for selection and drag events for movement.
  - **ItemSlot Class:**
    - Implements IDropHandler.
    - Detects when an item is dropped onto it and processes the drop action.
- **Event Registration:**
  - Input events are registered through Unity's Event System components attached to the relevant GameObjects.

##### **6.4 Dynamic Inventory Size**

- **Initialization:**
  - On game start, InventoryUI instantiates slots based on the inventory size.
  - Slots are organized using a GridLayoutGroup.
- **Size Adjustment:**
  - When the inventory size changes, slots are added or removed accordingly.
  - InventoryUI ensures the UI remains consistent with the inventory data.

---

#### **7\. Design Considerations**

##### **7.1 Focus on Base Functionalities**

- **Simplification:**
  - The current implementation focuses on core functionalities:
    - Adding and removing items.
    - Moving items between slots.
    - Basic drag-and-drop mechanics.
  - Advanced features are deferred to future development stages.
- **Functionality Over Visuals:**
  - Visual enhancements and complex UI interactions are not prioritized.
  - The emphasis is on establishing a working system foundation.

##### **7.2 Avoiding Over Complications**

- **Complex Features Deferred:**
  - Item stacking, sorting, filtering, and detailed visual feedback are excluded from the base system.
  - Selection mechanics for displaying item information are noted but not implemented.
- **Simplified Error Handling:**
  - Error conditions are handled with basic logging using Debug.Log.
  - Robust error handling mechanisms are planned for future iterations.

---

### 8\. Additional Features

#### **Item Selection and Description Display**

- **Overview:**
  - Adds functionality for showing detailed item information when selected.
  - Updates the UI dynamically to reflect the currently selected item.
- **Key Components:**
  - **UI Elements:**
    - SelectedItemNameText: Displays the item's name.
    - SelectedItemDescriptionText: Displays the item's description.
    - SelectedItemImage: Displays the item's icon.
  - **Events:**
    - OnItemSelected: Raised when an item is clicked to indicate selection.
    - OnItemDeselected: Raised when an item is dropped or deselected.
- **Functional Behavior:**
  - When an item is clicked:
    - SelectedItemNameText is updated with the item's name.
    - SelectedItemDescriptionText is updated with the item's description.
    - SelectedItemImage is updated with the item's icon.
  - When an item is deselected (e.g., after being dropped):
    - SelectedItemNameText and SelectedItemDescriptionText are cleared.
    - SelectedItemImage is reset to an empty state.
- **Implementation Summary:**
  - **In Item:**
    - Detects clicks using OnPointerClick.
    - Trigger the OnItemSelected event with the item's data.
  - **In InventoryUI:**
    - Listen for OnItemSelected and OnItemDeselected.
    - Update the relevant UI elements based on the event data.
  - **In InventoryEvents:**
    - Add event definitions for OnItemSelected and OnItemDeselected.

---

#### **9\. Conclusion**

The designed Inventory System provides a robust foundation for managing in-game items within a Unity-based game. Emphasizing functionality and scalability, the system focuses on implementing base features without overcomplications.  
<br/>By utilizing a modular architecture with clear separation of concerns and an event-based communication system, it supports future enhancements and extensions.The current design lays the groundwork for a flexible inventory system that can evolve alongside the game's development needs.