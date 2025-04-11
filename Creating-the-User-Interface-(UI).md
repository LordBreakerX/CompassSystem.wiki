## [Creating the User Interface (UI)](Creating-the-User-Interface-(UI))

This section provides a step-by-step guide to building the UI for the compass system.  
You’ll create the visual layout used to display directional icons and other compass elements in your scene.

> **Note:** This guide follows the layout from the demo. You're encouraged to modify values to fit your project's style and needs.

---

## Step 1: Set Up the Compass UI

Follow the instructions below to build the compass UI in your Unity scene.

### 1. Create a Canvas

- In the **Hierarchy**, right-click and select:  
  **UI** → **Canvas**

### 2. Add the Compass Controller Object

- Right-click the Canvas and choose **Create Empty**.
- Rename it to `CompassController`.
- With `CompassController` selected, go to the **Inspector** and add the `Compass Controller` script component.

### 3. Add Child Objects

Create the following children under `CompassController`:

- **CompassBar**:  
  Right-click `CompassController`, go to **UI** → **Image**. Rename it to `CompassBar`.

- **CompassContent**:  
  Right-click `CompassController`, select **Create Empty**, and rename it to `CompassContent`.

---

## Step 2: Configure `CompassBar`

1. Select `CompassBar` and apply the following settings:
   - **Anchor Preset**: Hold `Shift + Alt`, click the **Top Center** preset.
   - **RectTransform**:
     - **Y Position**: `-50`
     - **Width**: `1790`
     - **Height**: `70`
   - **Source Image**: Set a background image of your choice.
   - **Color**: Optionally adjust the color based on the selected image.

---

## Step 3: Configure `CompassContent`

1. Select `CompassContent` and apply the following settings:
   - **Anchor Preset**: Hold `Shift + Alt`, click the **Top Center** preset.
   - **RectTransform**:
     - **Y Position**: `-25`
     - **Width**: `1742`
     - **Height**: `120`  
       *(Adjust height if your compass icons are larger.)*
   - Add a **Rect Mask 2D** component from the **Inspector**.

---

## Final Result

Once completed, your compass UI should resemble the example below:

> ![Compass UI Preview](insert-compass-image.png)

---

## Next Steps

With the compass UI set up, the next section will cover configuring the `Compass Controller` script to complete the system.

It includes:

- Connecting the compass to a player object.
- Making icons update based on the player’s position and rotation.
- Adding static directional icons (e.g., N, E, S, W) to the compass bar.
- Adjusting how icons fade and scale depending on distance.
- Exploring the Unity Events exposed by the script and how to use them.
- A complete breakdown of every property in the `Compass Controller` Inspector — what they do and how to use them effectively.