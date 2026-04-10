# Excalidraw JSON Schema Reference

This document describes the structure of Excalidraw `.excalidraw` files for diagram generation.

## Top-Level Structure

```typescript
interface ExcalidrawFile {
  type: "excalidraw";
  version: number;           // Always 2
  source: string;            // "https://excalidraw.com"
  elements: ExcalidrawElement[];
  appState: AppState;
  files: Record<string, any>; // Usually empty {}
}
```

## AppState

```typescript
interface AppState {
  viewBackgroundColor: string; // Hex color, e.g., "#ffffff"
  gridSize: number;            // Typically 20
}
```

## ExcalidrawElement Base Properties

All elements share these common properties:

```typescript
interface BaseElement {
  id: string;                  // Unique identifier
  type: ElementType;           // See Element Types below
  x: number;                   // X coordinate (pixels from top-left)
  y: number;                   // Y coordinate (pixels from top-left)
  width: number;               // Width in pixels
  height: number;              // Height in pixels
  angle: number;               // Rotation angle in radians (usually 0)
  strokeColor: string;         // Hex color, e.g., "#1e1e1e"
  backgroundColor: string;     // Hex color or "transparent"
  fillStyle: "solid" | "hachure" | "cross-hatch";
  strokeWidth: number;         // 1-4 typically
  strokeStyle: "solid" | "dashed" | "dotted";
  roughness: number;           // 0-2, controls hand-drawn effect (1 = default)
  opacity: number;             // 0-100
  groupIds: string[];          // IDs of groups this element belongs to
  frameId: null;               // Usually null
  index: string;               // Stacking order identifier
  roundness: Roundness | null;
  seed: number;                // Random seed for deterministic rendering
  version: number;             // Element version (increment on edit)
  versionNonce: number;        // Random number changed on edit
  isDeleted: boolean;          // Should be false
  boundElements: BoundElement[] | null; // References to bound text/arrows
  updated: number;             // Timestamp in milliseconds
  link: null;                  // External link (usually null)
  locked: boolean;             // Whether element is locked
}

interface BoundElement {
  id: string;                  // ID of the bound element
  type: "text" | "arrow";     // Type of binding
}
```

## Element Types

### Rectangle

```typescript
interface RectangleElement extends BaseElement {
  type: "rectangle";
  roundness: { type: 3 };      // 3 = rounded corners
}
```

**IMPORTANT**: Text inside a rectangle must be a separate `text` element with `containerId` pointing to the rectangle. The rectangle must list the text in its `boundElements` array. Do NOT place `text`, `fontSize`, `textAlign`, or `verticalAlign` directly on the rectangle.

**Example (rectangle with text):**
```json
[
  {
    "id": "rect1",
    "type": "rectangle",
    "x": 100,
    "y": 100,
    "width": 200,
    "height": 100,
    "strokeColor": "#1e1e1e",
    "backgroundColor": "#a5d8ff",
    "roundness": { "type": 3 },
    "boundElements": [
      { "id": "rect1-text", "type": "text" }
    ]
  },
  {
    "id": "rect1-text",
    "type": "text",
    "x": 100,
    "y": 100,
    "width": 200,
    "height": 25,
    "text": "My Box",
    "fontSize": 20,
    "fontFamily": 5,
    "textAlign": "center",
    "verticalAlign": "middle",
    "containerId": "rect1",
    "originalText": "My Box",
    "autoResize": true,
    "lineHeight": 1.25
  }
]
```

### Ellipse

```typescript
interface EllipseElement extends BaseElement {
  type: "ellipse";
}
```

Text binding works the same as rectangle: use a separate `text` element with `containerId`.

### Diamond

```typescript
interface DiamondElement extends BaseElement {
  type: "diamond";
}
```

Text binding works the same as rectangle: use a separate `text` element with `containerId`.

### Arrow

```typescript
interface ArrowElement extends BaseElement {
  type: "arrow";
  points: [number, number][];  // Array of [x, y] coordinates relative to element
  startBinding: Binding | null;
  endBinding: Binding | null;
  roundness: { type: 2 };      // 2 = curved arrow
  boundElements: BoundElement[] | null; // For arrow label text
}
```

**Example (arrow bound to shapes with label):**
```json
[
  {
    "id": "arrow1",
    "type": "arrow",
    "x": 300,
    "y": 150,
    "width": 200,
    "height": 0,
    "points": [
      [0, 0],
      [200, 0]
    ],
    "roundness": { "type": 2 },
    "startBinding": { "elementId": "rect1", "focus": 0, "gap": 1, "fixedPoint": null },
    "endBinding": { "elementId": "rect2", "focus": 0, "gap": 1, "fixedPoint": null },
    "boundElements": [
      { "id": "arrow1-label", "type": "text" }
    ],
    "startArrowhead": null,
    "endArrowhead": "arrow"
  },
  {
    "id": "arrow1-label",
    "type": "text",
    "x": 370,
    "y": 130,
    "width": 60,
    "height": 20,
    "text": "sends",
    "fontSize": 14,
    "fontFamily": 5,
    "textAlign": "center",
    "verticalAlign": "middle",
    "containerId": "arrow1",
    "originalText": "sends",
    "autoResize": true,
    "lineHeight": 1.25
  }
]
```

**Points explanation:**
- First point `[0, 0]` is relative to `(x, y)`
- Subsequent points are relative to the first point
- For straight horizontal arrow: `[[0, 0], [width, 0]]`
- For straight vertical arrow: `[[0, 0], [0, height]]`

**Arrow bindings:**
When an arrow connects two shapes, both the arrow and the shapes must reference each other:
- Arrow's `startBinding`/`endBinding` point to the shape IDs
- Each shape's `boundElements` array must include `{ "id": "<arrow-id>", "type": "arrow" }`

### Line

```typescript
interface LineElement extends BaseElement {
  type: "line";
  points: [number, number][];
  startBinding: Binding | null;
  endBinding: Binding | null;
  roundness: { type: 2 } | null;
}
```

### Text

```typescript
interface TextElement extends BaseElement {
  type: "text";
  text: string;
  fontSize: number;
  fontFamily: number;          // 5 = Excalifont (preferred), 1 = Virgil, 2 = Helvetica, 3 = Cascadia
  textAlign: "left" | "center" | "right";
  verticalAlign: "top" | "middle" | "bottom";
  containerId: string | null;  // ID of parent shape/arrow, or null for standalone
  originalText: string;        // Same as text
  autoResize: boolean;         // true for bound text
  lineHeight: number;          // Typically 1.25
  roundness: null;             // Text has no roundness
}
```

**Standalone text example:**
```json
{
  "id": "text1",
  "type": "text",
  "x": 100,
  "y": 100,
  "width": 150,
  "height": 25,
  "text": "Hello World",
  "fontSize": 20,
  "fontFamily": 5,
  "textAlign": "left",
  "verticalAlign": "top",
  "containerId": null,
  "originalText": "Hello World",
  "autoResize": true,
  "lineHeight": 1.25,
  "roundness": null
}
```

**Width/Height calculation:**
- Width ~ `text.length * fontSize * 0.6`
- Height ~ `fontSize * 1.25 * numberOfLines`

## Bindings

Bindings connect arrows to shapes:

```typescript
interface Binding {
  elementId: string;           // ID of bound element
  focus: number;               // -1 to 1, position along edge (0 = center)
  gap: number;                 // Distance from element edge (1 = touching)
  fixedPoint: null;            // Usually null
}
```

**CRITICAL**: When an arrow is bound to a shape:
1. The arrow's `startBinding`/`endBinding` must reference the shape
2. The shape's `boundElements` must include `{ "id": "<arrow-id>", "type": "arrow" }`
3. Both sides must be set for the binding to work

## Text Binding Pattern

**CRITICAL**: Excalidraw does NOT support text properties directly on shape elements. Text must always be a separate element.

### For shapes (rectangle, ellipse, diamond):
1. Create the shape with `boundElements: [{ "id": "<text-id>", "type": "text" }]`
2. Create a separate `text` element with `containerId: "<shape-id>"`
3. Set `textAlign: "center"` and `verticalAlign: "middle"` on the text element

### For arrow labels:
1. Create the arrow with `boundElements: [{ "id": "<label-id>", "type": "text" }]`
2. Create a separate `text` element with `containerId: "<arrow-id>"`
3. Excalidraw auto-positions bound arrow labels at the midpoint

## Common Colors

| Color Name | Hex Code | Use Case |
|------------|----------|----------|
| Black | `#1e1e1e` | Default stroke |
| Light Blue | `#a5d8ff` | Primary entities |
| Light Green | `#b2f2bb` | Process steps |
| Yellow | `#ffd43b` | Important/Central |
| Light Red | `#ffc9c9` | Warnings/Errors |
| Cyan | `#96f2d7` | Secondary items |
| Transparent | `transparent` | No fill |
| White | `#ffffff` | Background |

## ID Generation

IDs should be unique strings. Common patterns:

```javascript
// Timestamp-based
const id = Date.now().toString(36) + Math.random().toString(36).substr(2);

// Sequential
const id = "element-" + counter++;

// Descriptive
const id = "step-1", "entity-user", "arrow-1-to-2";
```

## Seed Generation

Seeds are used for deterministic randomness in hand-drawn effect:

```javascript
const seed = Math.floor(Math.random() * 2147483647);
```

## Version and VersionNonce

```javascript
const version = 1;  // Increment when element is edited
const versionNonce = Math.floor(Math.random() * 2147483647);
```

## Coordinate System

- Origin `(0, 0)` is top-left corner
- X increases to the right
- Y increases downward
- All units are in pixels

## Recommended Spacing

| Context | Spacing |
|---------|---------|
| Horizontal gap between elements | 200-300px |
| Vertical gap between rows | 100-150px |
| Minimum margin from edge | 50px |
| Arrow-to-box clearance | 20-30px |

## Font Families

| ID | Name | Description |
|----|------|-------------|
| 5 | Excalifont | Default hand-drawn style (preferred) |
| 1 | Virgil | Legacy hand-drawn style |
| 2 | Helvetica | Clean sans-serif |
| 3 | Cascadia | Monospace |

## Validation Rules

**Required:**
- All IDs must be unique
- `type` must match actual element type
- `version` must be an integer >= 1
- `opacity` must be 0-100
- Text on shapes must use bound text pattern (separate text element with `containerId`)
- Arrow connections must set both `startBinding`/`endBinding` on the arrow AND `boundElements` on the shapes
- All text elements must include `containerId`, `originalText`, `autoResize`, `lineHeight`

**Recommended:**
- Keep `roughness` at 1 for consistency
- Use `strokeWidth` of 2 for clarity
- Set `isDeleted` to `false`
- Set `locked` to `false`
- Keep `frameId` and `link` as `null`
- Use `fontFamily: 5` (Excalifont) for all text

## Complete Minimal Example

```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://excalidraw.com",
  "elements": [
    {
      "id": "box1",
      "type": "rectangle",
      "x": 100,
      "y": 100,
      "width": 200,
      "height": 100,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "#a5d8ff",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "a0",
      "roundness": { "type": 3 },
      "seed": 1234567890,
      "version": 1,
      "versionNonce": 987654321,
      "isDeleted": false,
      "boundElements": [
        { "id": "box1-text", "type": "text" },
        { "id": "arrow1", "type": "arrow" }
      ],
      "updated": 1706659200000,
      "link": null,
      "locked": false
    },
    {
      "id": "box1-text",
      "type": "text",
      "x": 100,
      "y": 100,
      "width": 200,
      "height": 25,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "a1",
      "roundness": null,
      "seed": 1234567891,
      "version": 1,
      "versionNonce": 987654322,
      "isDeleted": false,
      "boundElements": null,
      "updated": 1706659200000,
      "link": null,
      "locked": false,
      "text": "Hello",
      "fontSize": 20,
      "fontFamily": 5,
      "textAlign": "center",
      "verticalAlign": "middle",
      "containerId": "box1",
      "originalText": "Hello",
      "autoResize": true,
      "lineHeight": 1.25
    },
    {
      "id": "arrow1",
      "type": "arrow",
      "x": 300,
      "y": 150,
      "width": 100,
      "height": 0,
      "angle": 0,
      "strokeColor": "#1e1e1e",
      "backgroundColor": "transparent",
      "fillStyle": "solid",
      "strokeWidth": 2,
      "strokeStyle": "solid",
      "roughness": 1,
      "opacity": 100,
      "groupIds": [],
      "frameId": null,
      "index": "a2",
      "roundness": { "type": 2 },
      "seed": 1234567892,
      "version": 1,
      "versionNonce": 987654323,
      "isDeleted": false,
      "boundElements": null,
      "updated": 1706659200000,
      "link": null,
      "locked": false,
      "points": [[0, 0], [100, 0]],
      "startBinding": { "elementId": "box1", "focus": 0, "gap": 1, "fixedPoint": null },
      "endBinding": { "elementId": "box2", "focus": 0, "gap": 1, "fixedPoint": null },
      "startArrowhead": null,
      "endArrowhead": "arrow"
    }
  ],
  "appState": {
    "viewBackgroundColor": "#ffffff",
    "gridSize": 20
  },
  "files": {}
}
```
