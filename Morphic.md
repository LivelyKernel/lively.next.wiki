# Building stuff with morphs

# Defining custom behaviour

Just create a subclass for `Morph` or any other existing Morph class and define custom behavior for the particular purpose.

## Properties

To serialize properties of a morph, use the properties. These are declared in the method:
```js
static get properties () {
return {
   caption: {
      defaultValue: 'Default caption',
      ...
   },
   ...
}}
```

You can declare a lot of things in a property:
```js 
descriptor: {
//   get: FUNCTION          - can use `getProperty('propertyname') to retrieve the value of the actual property for manipulation
//   set: FUNCTION          - should use `setProperty('propertyname', val)` to actually store the value inside of the property
//   defaultValue: OBJECT   - optional, pay attention to caveats below
//   initialize: FUNCTION   - optional, function that when present should
//                            produce a value for the property. Run after object creation.
//                            In case a property value is already present at the point of
//                            initialisation (either the defaultValue or a value passed to the constructor)
//                            it is passed the the initialize() function as an argument.
//                            Does not use custom getters and setters.
//   autoSetter: BOOL       - optional, true if not specified
//   usePropertyStore: BOOL - optional, true if not specified.
//   priority: NUMBER       - optional, true if not specified.
//   before: [STRING]       - optional, list of property names that depend on
//                            the descriptor's property and that should be
//                            initialized / sorted / ... *after*
//                            it. Think of it as a constraint: "this property
//                            needs to run before that property"
//   after: [STRING]        - optional, list of property names that this property depends on
//   internal: BOOL         - optional, if specified marks property as meant for
//                            internal housekeeping. At this point this is only used
//                            documentation and debugging purposes, it won't affect
//                            how the property works
//   readOnly: BOOL         - optional, if set prevents that the property is mutated. Also
//                            prevents the serializer from storing that value state.
//   derived: BOOL          - optional, Prevents serialization if true
}
```

### Property inheritance
Properties of superclasses get inherited, but any property definition in a class overwrites the property definition in the superclass.  
**Recommendation:** Only add new properties in a class, don't overwrite properties. If you need to add functionality to a property in a subclass, [connect that property with a method](Bindings-in-Lively). Take layout as example:

```js
class Container extends Morph {
   initialize () {
      connect(this, 'extent', this, 'relayout');   // relayouts container whenever the extent changes
   }
   relayout () {
      // adjust layout of submorphs ...
   }
}
```

### Setting multiple properties
You can set multiple properties at once using `Object.assign`. This is especially useful after loading and initializing a [master component](Master-Components).

```js
Object.assign(target, {
   name: "name",
   draggable: false,
   ...
});
```

### Caveats
#### Shared default values
Setting a default value in a property can lead to multiple objects always referencing the same object as their property. See this example:

```js
class ExampleMorph extends Morph {
   static get properties () {
      return {
         ui: {
            defaultValue: {}
         }
      }
   }
}

const a = ExampleMorph();
const b = ExampleMorph();

a.ui.button = new Button("Test");
console.log(b.ui.button);  // outputs '<Button "Test">'
```

The objects `a` and `b` are both `ExampleMorph`s and thus their `ui` attributes have the same `defaultValue`. Since that is the empty object `{}` and objects are copied by reference, `a.ui` and `b.ui` reference the _same_ object `{}`. Any changes of `a` on `a.ui` happen to `b.ui` as well and vice versa.  
To solve this issue, we always need to create a new `ui` object. This can be done by using `initialize()`:

```js
class ExampleMorph extends Morph {
   static get properties () {
      return {
         ui: {
            initialize () {
               this.ui = {};
            }
         }
      }
   }
}
```

#### Initialization and deserialization

When using the `initialize` keyword, the initialize behavior will be executed anew. This happens before any other values are set and does not respect the `after` keyword. That is why one has to make sure that `initialize` functions do not require additional state that may not be supplied at runtime.

# Master Components

In principle the above is enough to create any kind of front end application with Morphic in lively.next. Via composition and subclassing we can implement custom UIs with custom behaviour as needed. There are however several caveats to this approach:

* _**Scalability**_:
* _**Collaboration with people who do not know how to code**_:


# View Models

With morphs and master components in place we are able to manage our styles efficiently and collaboratively work in larger teams with people from different backgrounds. However for more complex behaviour that is tied to a morph it becomes problematic to tie all the corresponding state and code directly to a morph.

For one complex behaviour can be difficult to manage for designers who assemble or alter the component definitions. Imagine for instance a set of controls that manipulates a set of items in another part of a master component (like a shopping cart). The designer now needs to pay attention not to accidentally invoke behaviour of the master component to not accidentally remove elements that were placed as part of the design process. This effectively adds another layer of complexity to the task of designers and we do not want that to interfere with their workflow. Essentially we want to be able to disconnect the custom behaviour from a UI as needed. 

>Really? We not default to just initialize a morph for the designer based on the limited set of Morphic classes. Certain subclasses are then ignored. Toggling between the 2 states is also easy by just reinitializing the morph hierarchy in different ways (with scoping or no scoping).
>Alternatively morph subclasses need to be able to run without initializing their model specific code. That way they can still be reliably initialized inside a component definition.

Furthermore binding complex domain models to particular subclasses of morphs can become inconvenient when we want to alter the structure of the UI. 
>Why? just move the type: CustomClass to a different part of the code/scene graph. Done. What if I tie the custom class to a rather peculiar morph type such as Text? Just don't do it. It's a bad design decision. Fullstop.

Also there is a bunch of model specific convenience code that we want to combine in an abstract model superclass that would then need to inherit from a particular Morph class that could never be changed. Defining local methods that override morphic specific ones can also be an issue.