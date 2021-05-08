# Working with Master Components
- Master components are morphs with a special meaning within Lively.next.
- They are accessable across different worlds, not just within one world.
- The halo of a master component is pink instead of blue.

## Usage of Master Components
- It is a common pattern to declare a master component in one world and later use it in another.
- In fact, this is one intention of master components and the whole benefit of them is that they are exported in this way.
- This provides one single source of truth for shared objects across worlds while working on the GUI level instead of code.
- A master component can be used in two ways: For styling other morphs or to create these.

### For Styling
- Master components can be used to act as a style reference, a "styleguide", for other morphs. This means: The styling of the master component can be taken over by other morphs, i.e. color, size, position, etc.
- The style of a master component can be accessed via `'styleguide://<pathToWorld>/<NameOfMasterComponent>'`.
- This style can be applied to any morph via setting the `master` property on that morph, e.g. `this.master = 'styleguide://$world/new tab button/default'`.
- The object now tries to map its style and its submorphs' styles with the style of the master component and its submorphs.
- The submorphs are mapped via name and might even be of another type.

#### Dependent styling
- Master components can act as styleguides for other morphs, as described above.
- In `Styling Palette > Master Component`, you can reference a styleguide depending on the user interaction.
- The overridden properties show, which properties of your morph differ from the styleguides. This is usually at least position, as your morph is likely not at the exact same place.
- Whenever you change one of the properties after you have assigned a styleguide, it will be listed as overridden.
- You can revert to the styleguide's property via clearing it in your morph via the button in the `Styling Palette`.
- This means, that you usually create one styleguide (master component) per expected user interaction and reference it when styling the morph. More on that in the section on Master Component Creation.

### For object creation - Loading Master Components from another world as Parts
- Master components can be not just styleguides, but full-fledged morphs with complex behaviour.
- So, after creating such a master component, one usually also want to use this master component as it is in other worlds.
- Instances of master components are not created via the constructor, e.g. `new NewTabButton()`.
- Instead, a copy of the mater component is used.
- This master component is then called a `Part`.
- The master component can be copied with `await resource('part://<pathToWorld>/<NameOfMasterComponent>').read()`, e.g. `await resource('part://$world/new tab button/default').read()`.
- This fetchs (a copy of) the master component from the other or the same (`$world`) world asynchronously.
- To load a master component `exampleComponent` from `exampleWorld.json` located in `lively.morphic/styleguides` do call `const copy = await resource('part://exampleWorld/exampleComponent').read();`. Note that the `.json` was left out.
- The `copy` is now a complete instance of the master component and can be used as such, except that it is not a master component itself, unless you make it one again.
- See the [documentation on properties](Properties) to learn how to assign multiple properties on a freshly loaded master component at once.

## Creation of Master Components
- Master components usually live in a separate world, or in a world together with other master components of similar semantic. _As of the writing of these lines, there doesn't exist a way of automatically merging worlds, so make sure to not define "semantically similar" too broad to avoid simultaneous changes in one world and thus merge conflicts when working in a group._
- Any morph can be defined as a master component by clicking the cube icon in the morph's halo. This can be reversed by clicking the rubber icon of a master component's halo.
- Lively.next gives the opportunity to create and layout a lot of the morphs appearance via GUI.

### General notes
- Avoid the usage of `getOwnerNamed()`. This might introduce bugs once the component was copied into another world and renamed. Use [connections](Bindings-in-Lively) instead. Using `getSubmorphNamed()` on the other hand is usually okay, since a component is thought to be self contained.
- When building a new UI Element from different morphs it can be useful to set `halosEnabled` to `false` for some of the submorphs once the development has ended.
- This makes it so that the whole element looks smoother, as the individual morph borders are not shown any longer when hovering over them, nor the halos be raised on these morphs.

### Sketching via GUI
- All master components start their life as morph and submorphs crafted and arranged by hand via GUI (you may come across master components that were created programatically, that's lovely lovely legacy and not recommended).
- You can make use of all GUI features: Style (dependent on Mouse Events), Layouts, Connections, Changing hirarchies via grabbing, ...
- Make sure to check out the `Styling Palette`'s Master Component section, as it offers one main feature: Dependent styling with other master components.

### Dependent Styling on Master Components
- Master components can act as reference for the styling of a component, so called styleguides, as described in the section on the Usage of Master Components.
- This comes especially handy when styling the own master component depending on the user interaction; You want to use dependent styling.
- That's why you usually have four similar morphs to make one master component: The actual master component and three master components acting as styleguides for the actual one.
- The naming conventions for these morphs are:
  - `new tab button` - Name of actually wanted master component
  - `new tab button/default` - For the Auto style (used by default)
  - `new tab button/hover` - Shown while mouse is hovering over the master component
  - `new tab button/active`, `new tab button/pressed` - Used while user clicks the master component
- `new tab button/disabled` are also usual for button-like master components.
- When using different color modes, the mode is appended (e.g. `new tab button/default/light` and `new tab button/default/dark` for light and dark mode).
- The styleguides only act as such; They don't need any of the master component's logic, they don't even need to have the same class, as the styling is mapped depending on their name. So you could style a button using differently colored morphs.

### Extending master components programmatically
- The GUI features are already very powerful, especially when using connections.
- Only new features and complex behaviour may have to be expressed programatically.
- To do so, click on the wrench icon of the halo of the morph in question.
- You can now create a new class for your master component by `clicking right on the morph class > adopt by... > by custom class...`, e.g. `NewTabButton`.
- Simply add and overwrite logic of the morphs superclass by writing into this class. Constructors and similar structures are not necessary, as the component is going to be copied from the already present master component.
- When overriding or adding new properties, you can simply add another static property method returning these. The properties of the superclass(es) are going to be collected automatically.

# Example usages of Master Components: The Lively.next Core
- Some worlds are part of core `lively.next` and hold master components that build the `lively.next` development system itself.
- The most prominent example of this is probably `SystemIDE`, which holds e.g. the component for the top bar.
- As most worlds, these are serialized as `.json` files and are versioned inside the `lively.next` repository.
- There are also `brotli` compressed variants of these files, which are automatically generated upon saving such a file. This is the file that will get served to browsers that support `brotli`. It is important to keep both versions in the repo up to date.
- To open and edit such a world in the browser open e.g.: `http://localhost:9011/worlds/load?file=lively.morphic/styleguides/SystemIDE.json`.
- Notice that some of these core components were created before the master component system was developed.
- Due to this, some core components don't add up to the text in this document. This is legacy and shouldn't be redone anymore.
- A very good example for master components, how they are created and what they are capable of is the `Styling Palette` in `SystemIDE`.