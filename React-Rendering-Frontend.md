To develop on top of the React Rendering Frontend (at the time of this writing, located in `src/react-renderer` in the `end-user` branch), get set up with Typescript and Node.

Run `npm install` on first clone.

Run `npm start` to open a hot-reloading environment in the browser.

# Adding Shapes

Each shape ([[GPI]]) is represented as a typed React component. There is typically a 1:1 relationship between GPI and component. These relationships are defined in `componentMap.tsx`.

If you anticipate your shape extending simple dragging behavior a la [`Circle`](Shape-APIs#circle) and [`Rectangle`](Shape-APIs#rectangle), your component should implement the `IGPIPropsDraggable` props found in `types.tsx`. Otherwise, you can implement the less complex parent, `IGPIProps`.

Both interfaces supply the `[width, height]` of the canvas, for convenience of coordinate system calculations (note: the width/height are not necessarily the true dimensions rendered on a page, they are just the common coordinate system of the SVG target). Optionally, the interfaces supply an `onShapeUpdate` event which, when called, sends a shape update packet directly back to the server. They also supply an optional `dragEvent` event, which sends a `dy` and `dx` back to the server if needed. The `Draggable` higher-order component uses this event.

For shapes implementing `IGPIPropsDraggable`, additional intermediate `dy` and `dx` props are supplied for the implementer to render the intermediate dragging coordinates and reconcile them on their own with their custom coordinate system. For most use cases, it is simply a matter of subtracting `dx` from the resultant `x` position on render, and adding `dy` to `y`. The implementer must also accept an `onClick` event to signal the `mouseDown` start of a drag event. Finally, to endow the shape with draggable behavior, in your export, compose the shape with `draggable(...)`, the function exported in `Draggable.tsx`. For instance, `export default draggable(Rectangle);`.

Finally, for any shape, you must map the `tag` name to the component class in `componentMap.tsx`.

A sample shape, [`Circle`](Shape-APIs#circle), valid at this time of this writing:

```jsx

import * as React from "react";
import { toScreen } from "./Util";
import draggable from "./Draggable";
import { IGPIPropsDraggable } from "./types";

class Circle extends React.Component<IGPIPropsDraggable> {
  public render() {
    const props = this.props.shape;
    const { dx, dy, onClick } = this.props;
    const { canvasSize } = this.props;
    const [x, y] = toScreen([props.x, props.y], canvasSize);
    const color = props.color[0];
    const alpha = props.color[1];
    return (
      <circle
        cx={x - dx}
        cy={y + dy}
        r={props.r}
        fill={color}
        fillOpacity={alpha}
        onMouseDown={onClick}
      />
    );
  }
}
export default draggable(Circle);
```

And its appropriate mapping in `componentMap.tsx`:

```diff
// Map between "tag" and corresponding component
import Circle from "./Circle";
import Label from "./Label";
import Rectangle from "./Rectangle";

// prettier-ignore
const componentMap = {
+  "Circle": Circle,
  "Rectangle": Rectangle,
  "Text": Label
};

export default componentMap;
```

# Upgrading MathJax

1. `git clone https://github.com/pkra/MathJax-single-file.git` somewhere
2. Ensure the version of MathJax you want is in the `devDependencies` of the `package.json` (change it if not)
3. `npm install`
4. `npm run build`
5. Move `dist/TexSVGTeX/MathJax.min.js` to the `public/` directory of the frontend.

**NOTE: at the time of this writing, any dependents of the frontend have to supply their own copies of MathJax in global scope.** So when you follow these steps, put the upgraded `MathJax.min.js` in the dependents' scope too (`<script src=` etc).