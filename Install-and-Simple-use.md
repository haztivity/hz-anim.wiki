# Install
To install the component executes ```npm i --save @haztivity/hz-anim```
# Usage
1. Import @haztivity/hz-anim
2. Add HzAnim to the page
3. Assign an event to listen with ```data-hz-anim-on```
4. Set the properties o transition to anim with ```data-opt-hz-anim-do```
## Ts
```typescript
import {PageFactory, Page, PageController, PageRegister} from "@haztivity/core";
import template from "./page.pug";
import {HzAnimResource} from "@haztivity/hz-anim";
export let page: PageRegister = PageFactory.createPage(
    {
        name: "myPage",
        resources: [
            HzAnimResource
        ],
        template: template
    }
);
```
## Pug
```jade
button(data-hz-resource="HzAnim"
        data-opt-hz-anim-on="click"
        data-opt-hz-anim-do={"rotateZ":[180,0]}) Do to me
```
or
## HTML
```html
<button data-hz-resource="HzAnim"
        data-opt-hz-anim-on="click"
        data-opt-hz-anim-do="{'rotateZ':[180,0]}">
        Do to me
</button>
```

This will perform a rotate in the Z axis from 0 to 180 degrees.
By default, the animation is performed to the item itself, to see how to apply the animation to other element plase go to [Apply animation to other targets](#markdown-header-apply-animation-to-other-targets)
HzAnim uses [velocity.js](http://velocityjs.org/), a very **efficient** js library to perform animations.
It's possible to animate any of the properties and transitions available in velocity.js and use all the options.

## Apply animation to other targets
To apply the transforms to other elements, use the ```data-opt-hz-anim-to```, accepts any jquery valid selector.
See [jquery selectors](https://api.jquery.com/category/selectors/) for more info.
### Example
#### Pug
```jadehttps://github.com/haztivity/hz-anim/wiki/_new#
button(data-hz-resource="HzAnim"
        data-opt-hz-anim-on="click"
        data-opt-hz-anim-do={"rotateZ":[180,0]}
        data-opt-hz-anim-to=".target") Do to .target

button.target Target
```
or
#### HTML
```html
<button data-hz-resource="HzAnim"
        data-opt-hz-anim-on="cli###ck"
        data-opt-hz-anim-do="{'rotateZ':[180,0]}"
        data-opt-hz-anim-to=".target">
        Do to all .target
</button>
<button class="target">Target</button>
```
### Options
All the options of jquery ui dialog **except** functions could be specified by attributes using:
```jade
    data-opt-hz-dialog-[option]=[value]
```
If the option have multiple words, use dashes, for example appendTo will be append-to
Examples:
#### Pug
```jade
button#draggable Open draggable dialog
div(data-hz-resource="HzDialog"
    data-opt-hz-dialog-trigger="#draggable"
    data-opt-hz-dialog-draggable="true")
    p Dialog draggable
button#width Dialog with fixed width
div(data-hz-resource="HzDialog"
    data-opt-hz-dialog-trigger="#width"
    data-opt-hz-dialog-width="600px")
        p Dialog with fixed width
button#multiple Open dialog with multiple options
div(data-hz-resource="HzDialog"
    data-opt-hz-dialog-trigger="#multiple"
    data-opt-hz-dialog-draggable="true"
    data-opt-hz-dialog-resizable="true",
    data-opt-hz-dialog-position='{"my":"center top","at":"center top","of":"body"}')
        p Dialog resizable
        p Dialog draggable
        p Position to center top of body
```
or
#### Html
```html
    <!-- Draggable -->
    <button id="draggable">Open draggable dialog</button>
    <div data-hz-resource="HzDialog"
         data-opt-hz-dialog-trigger="#draggable"
         data-opt-hz-dialog-draggable="true">
      <p>Dialog draggable</p>
    </div>

    <!-- Fixed width -->
    <button id="width">Dialog with fixed width</button>
    <div data-hz-resource="HzDialog"
         data-opt-hz-dialog-trigger="#width"
         data-opt-hz-dialog-width="600px">
      <p>Dialog draggable</p>
    </div>

    <!-- Multiple options -->
    <button id="multiple">Open dialog with multiple options</button>
    <div data-hz-resource="HzDialog"
         data-opt-hz-dialog-trigger="#multiple"
         data-opt-hz-dialog-draggable="true"
         data-opt-hz-dialog-resizable="true"
         data-opt-hz-dialog-position='{"my":"center top","at":"center top","of":"body"}'>
      <p>Dialog draggable</p>
    </div>
```