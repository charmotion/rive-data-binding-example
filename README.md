# Rive Data Binding example (JavaScript)

A working example of **Rive Data Binding** on the web: control a Rive character from JavaScript with a **view model** instead of state machine inputs. Set a number property, toggle a boolean, listen to changes with `on()`, and bind a view model instance yourself.

**[Live demo](https://charmotion.github.io/rive-data-binding-example/)** · plain HTML, no build step · `@rive-app/canvas` 2.59

<img src="kiko-preview.gif" width="240" alt="Kiko, a blue fox Rive character, switching between wave, happy, thinking and sleeping through a Data Binding view model">

## Quick answer

```js
const r = new rive.Rive({
  src: "characters/kiko.riv",
  canvas: document.getElementById("canvas"),
  stateMachines: "CharacterViewModelMachine",
  autoBind: true,   // creates and binds the default view model instance
  autoplay: true,
  onLoad: () => r.resizeDrawingSurfaceToCanvas(),
});

// from your app's events:
r.viewModelInstance.number("mood").value = 3;          // thinking
r.viewModelInstance.boolean("accents").value = false;  // hide the extras
```

With `autoBind: true` the runtime creates the artboard's default view model instance and binds it to the state machine. You then read and write its properties through `r.viewModelInstance`.

## Run it

```bash
git clone https://github.com/charmotion/rive-data-binding-example
cd rive-data-binding-example
npx serve .
```

Open the printed URL. A `.riv` file will not load from `file://`, so use any local web server.

## Examples

| File | Shows |
|---|---|
| [`index.html`](index.html) | Full demo: three characters, 10 moods, a boolean, a live change log |
| [`examples/01-auto-bind.html`](examples/01-auto-bind.html) | `autoBind: true` and setting a number property |
| [`examples/02-manual-instance.html`](examples/02-manual-instance.html) | `viewModelByName()`, listing properties, `instance()`, `bindViewModelInstance()` |
| [`examples/03-listen-to-changes.html`](examples/03-listen-to-changes.html) | `property.on()` change events |
| [`examples/04-state-machine-inputs.html`](examples/04-state-machine-inputs.html) | The same character with classic state machine inputs, for comparison |

## Questions this repo answers

### How do I set a view model property from JavaScript?

Get the property from the bound instance by name and assign `.value`:

```js
r.viewModelInstance.number("mood").value = 1;
r.viewModelInstance.boolean("accents").value = true;
r.viewModelInstance.string("title").value = "Hello";   // if your file has one
r.viewModelInstance.trigger("pop").trigger();           // trigger properties
```

The animation updates on the next frame. You don't need to touch the state machine.

### Why is `r.viewModelInstance` null?

Either the file was not loaded yet (read it in `onLoad` or later), or nothing is bound. Pass `autoBind: true`, or bind an instance yourself (next question). Also check that the state machine you play actually uses the view model: here it is `CharacterViewModelMachine`.

### How do I create and bind a view model instance myself?

```js
onLoad: () => {
  const vm = r.viewModelByName("Character");   // the name from the Rive editor
  const vmi = vm.instance();                    // or vm.defaultInstance(), vm.instanceByName("...")
  r.bindViewModelInstance(vmi);
  vmi.number("mood").value = 2;
}
```

`instance()` gives a blank instance with zero values, so set every property you care about. `defaultInstance()` and `instanceByName()` start from instances saved in the file. See [`02-manual-instance.html`](examples/02-manual-instance.html).

### How do I find out which properties a .riv file has?

```js
const vm = r.viewModelByName("Character");      // or r.defaultViewModel()
console.log(vm.properties);                      // [{ name: "mood", type: "number" }, ...]
console.log(vm.instanceNames);
```

### How do I react when a property changes?

```js
const mood = r.viewModelInstance.number("mood");
const onMood = (value) => console.log("mood is", value);
mood.on(onMood);
// later
mood.off(onMood);
```

`on()` fires when your code changes the value and when the file changes it (for example from a listener). Call `r.cleanup()` when you remove the animation.

### Data Binding or state machine inputs?

Data Binding is Rive's recommended way to drive a file from code. A view model can hold numbers, booleans, strings, colors, enums, triggers, images, lists and nested view models, and several state machines and artboards can share one instance. Classic inputs only exist on one state machine and only come as number, boolean or trigger. Use inputs when a runtime you target does not support Data Binding yet. These files ship both, with the same names, so you can compare them in [`04-state-machine-inputs.html`](examples/04-state-machine-inputs.html).

## The characters

Owly, Gummo and Kiko come from [free-rive-mascots](https://github.com/charmotion/free-rive-mascots). Every file has the same contract, so you can swap the `src` without touching code.

| `mood` | Animation | | `mood` | Animation |
|:---:|---|---|:---:|---|
| 0 | idle | | 5 | loading |
| 1 | happy | | 6 | listening |
| 2 | wave | | 7 | talking |
| 3 | thinking | | 8 | sleeping |
| 4 | sad | | 9 | attention |

- View model `Character`: number `mood`, boolean `accents`
- State machines: `CharacterViewModelMachine` (Data Binding), `CharacterStateMachine` (number input `mood`, boolean input `accents`), `LaunchStateMachine` (plays an intro once, then idles)

## More examples

- [react-rive-state-machine-example](https://github.com/charmotion/react-rive-state-machine-example): the same in React with `useRive` and the Data Binding hooks
- [animated-ai-chatbot-avatar](https://github.com/charmotion/animated-ai-chatbot-avatar): a chat avatar that listens, thinks and talks
- [swiftui-mascot-example](https://github.com/charmotion/swiftui-mascot-example): SwiftUI and Xcode
- Rive docs: [Data Binding](https://rive.app/docs/runtimes/data-binding) and [Web runtime](https://rive.app/docs/runtimes/web/web-js)

## License

Code: MIT ([LICENSE](LICENSE)). Characters (`.riv` files and the GIF): CC BY 4.0 ([LICENSE-CHARACTERS](LICENSE-CHARACTERS)). Credit them as "Mascot by Charmotion (charmotion.app)".

---

Want your own character like these? They were made with [Charmotion](https://charmotion.app), which turns one character image into a Rive file with this view model, the state machines, code and videos. Not affiliated with Rive.
