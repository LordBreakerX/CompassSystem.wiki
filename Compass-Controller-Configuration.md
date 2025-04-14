# Compass Controller Configuration

In this section, we will walk through each property of the Compass Controller one at a time. We’ll explain what each property does and how to configure it, following the setup used in the demo. By the end of this section, the Compass Controller will be fully configured and ready for use.

> This guide follows the layout from the demo project. You are encouraged to adjust the values to better suit your project's style and specific needs.

---

## General Properties

The **General Properties** section includes essential settings required to get the compass system working with landmarks.

| Property            | Description                                                                                   | Notes                    | Default |
|---------------------|-----------------------------------------------------------------------------------------------|------------------------------------|---------|
| **Angle Threshold** | Determines the angular range around the player within which landmarks will appear on compass. | Value between 0–360 degrees                   | 180     |
| **Max View Distance** | Maximum distance at which landmarks are still visible on the compass.                      | Any number ≥ 0                     | 100     |
| **Optimal Visual Distance** | Distance at which the icon appears at full opacity and size.                         | Any number ≥ 0                     | 10      |
| **Player Transform** | Transform used to determine what icons are visible and their positions on the compass.       | Should belong to the player       | —       |
| **Compass Content** | Reference to the `CompassContent` GameObject that holds compass icons.                        | Created in UI setup section       | —       |
| **Compass Icon Prefab** | Prefab with just a single GameObject and Image component.                                      | In demo: 80x80 size RectTransform | —       |

> **Example configuration from the demo:**  
> ![Compass Setup Example](insert-image-path-here)

### Angle Threshold

Determines the angular range around the player within which landmarks will appear on the compass.

- **Range:** `0` to `360` degrees  
- **Default:** `180`  
- A value of `0` will show no icons, while `360` will show icons from all directions around the player.

### Max View Distance

Max View Distance

- **Value:** Any number ≥ `0`  
- **Default:** `100`

### Optimal Visual Distance

The distance from a landmark at which its icon appears at full opacity and maximum size.

- **Value:** Any number ≥ `0`  
- **Default:** `10`

### Player Transform

The `Transform` used to associate the compass with a player. The compass uses this Transform’s position and rotation to determine which icons are visible and how they are positioned on the compass.

- You can use the player's Transform directly, or assign a child GameObject created specifically for this purpose.

### Compass Content

A reference to the `CompassContent` GameObject created in the **Creating the User Interface (UI)** section. This GameObject will dynamically contain all compass icons.

### Compass Icon Prefab

A reference to a prefab containing a single GameObject with an `Image` component.

- In the demo, the `RectTransform` of this prefab has a height and width of `80`.

> **Example configuration of general properties from the demo:**  
> ![Compass Setup Example](insert-image-path-here)

---

## Icon Visuals Properties

The **Icon Visuals Properties** section defines how icon visuals are affected based on the player’s distance from landmarks.

### Min Alpha

The alpha (transparency) value of an icon when the player is at the **maximum view distance** from a landmark.

- **Range:** `0` to `255`  
- **Default:** `5`

### Min Icon Size

The size of an icon when the player is at the **maximum view distance** from a landmark.

- **Value:** Any number ≥ `0`  
- **Default:** `80`

> Cannot exceed the value set for **Max Icon Size**  

### Max Icon Size

The size of an icon when the player is at the **optimal visual distance** from a landmark.

- **Value:** Any number ≥ `0`  
- **Default:** `100`

> **Example configuration of icon visuals properties from the demo:**  
> ![Compass Setup Example](insert-image-path-here)

---

## Directions Property

This section allows you to define which directional icons (e.g., North, East, South, West) appear on the compass. You can add as many direction entries as needed.

Each direction entry has two fields:

### Icon

A UI-compatible sprite or image used as the visual representation of the direction.

### Offset from Origin

A `Vector3` value that sets the world position of the direction icon.

- This position is relative to the world origin `(0, 0, 0)`  
- Use a position far enough away that the player will never physically reach it in-game.

> **Example configuration for North, East, South, and West:**  
> ![Direction Setup Example](insert-direction-image-path-here)