# Creating the User Interface (UI)

In this section, you'll learn how to create the compass UI and configure it to work with the `Compass Controller` script. We'll walk through setting up the UI based on the demo setup, and then cover each of the script's properties and what they do.

> **Note:** This guide follows the steps used to create the demo. You're encouraged to tweak the values to best suit your own project.

---

## Step 1: Set Up the Compass UI

Follow the steps below to create the compass UI in your Unity scene.

### 1. Create a Canvas

- In your Unity scene, open the **Hierarchy** panel.
- Right-click in the hierarchy and select:
  - **UI** → **Canvas**

### 2. Add the Compass Controller Object

- Right-click the Canvas and select **Create Empty**.
- Name the new GameObject: `CompassController`
- With `CompassController` selected, go to the **Inspector** and add the `Compass Controller` script component.

### 3. Add Child Objects

Create the following child objects under `CompassController`:

- **CompassBar**: Right-click `CompassController`, go to **UI** → **Image**. Rename the object to `CompassBar`.
- **CompassContent**: Right-click `CompassController`, select **Create Empty**, and rename it to `CompassContent`.

---

## Step 2: Configure `CompassBar`

1. Select `CompassBar` and update its settings:
   - **Anchor Preset**: Hold `Shift + Alt` and select the **Top Center** preset.
   - **RectTransform**:
     - **Y Position**: `-50`
     - **Width**: `1790`
     - **Height**: `70`
   - **Source Image**: Assign a background image of your choice.
   - **Color**: Optionally, change the image color to fit your theme.

---

## Step 3: Configure `CompassContent`

1. Select `CompassContent` and update its settings:
   - **Anchor Preset**: Hold `Shift + Alt` and select the **Top Center** preset.
   - **RectTransform**:
     - **Y Position**: `-25`
     - **Width**: `1742`
     - **Height**: `120`  
       *(Adjust the height based on your icon's maximum size. See the configuration section for more information.)*
   - Add a **Rect Mask 2D** component from the **Inspector**.

---

## Final Result

After completing the above steps, your compass UI should look similar to the image below:

> ![Compass UI Preview](insert-compass-image.png)

---

## Next Steps: Configuring the Compass Controller

Now that the UI is set up, the next section will guide you through configuring the `Compass Controller` script. You'll learn how to link it to your landmarks and understand what each property does.