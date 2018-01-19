# Increment / decrement
Velocity.js allows to increment/decrement a property, this is allows to create complex animations with an easiest configuration.

To set an increment use `+=` and to decrement use `-=`
## Pug
```pug
button.targetIncrement(
   data-hz-resource="HzAnim"
   data-opt-hz-anim-on="click"
   data-opt-hz-anim-do={"rotateZ": "+=45deg", "scale": "+=0.4","colorRed":"+=80","marginRight":"+=0.5em"}
) Increase
button(
   data-hz-resource="HzAnim"
   data-opt-hz-anim-to=".targetIncrement",
   data-opt-hz-anim-on="click"
   data-opt-hz-anim-do={"rotateZ": "-=45deg", "scale": "-=0.4","colorRed":"-=80","marginRight":"-=0.5em"}
) Decrease
```
or
## HTML
```html
<button
    class="targetIncrement"
    data-hz-resource="HzAnim"
    data-opt-hz-anim-on="click"
    data-opt-hz-anim-do='{"rotateZ": "+=45deg", "scale": "+=0.4","colorRed":"+=80","marginRight":"+=0.5em"}'
>
    Increase
</button>
<button
    data-opt-hz-anim-to=".targetIncrement",
    data-opt-hz-anim-on="click"
    data-opt-hz-anim-do='{"rotateZ": "-=45deg", "scale": "-=0.4","colorRed":"-=80","marginRight":"-=0.5em"}'
>
    Decrease
</button>
```