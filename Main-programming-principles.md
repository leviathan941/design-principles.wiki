After analyzing many programming principles, we have selected following: **DRY**, **YAGNI**, **KISS** and **SOLID**.
From our point of view they complement each other and cover the wast majority of the real-world
cases when applied in practice.

These principles can be separated into two groups: **Architectural** principles and **Coding** principles.
Architectural principles are SOLID and KISS. Coding principles include DRY, YAGNI and SOLID.
Note that SOLID cannot be clearly identified as architectural or coding only.

### DRY (Don't Repeat Yourself) [\[1\]](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself)
_It says that every piece of knowledge must have a single, unambiguous, authoritative representation within a system._
This means that if there is a code block with its own logic that can be separated from the code around, it should be separated out.

_**DRY benefits:**_
- Modification of any single element does not require to change any other logically unrelated element.
- Elements that are logically related all change predictably and uniformly, and are thus kept in sync.

_**How to apply DRY:**_
- Separate code out to a function or subroutine.
- Use code generators.
- Use automatic build systems.
- Use scripting languages.

### YAGNI (You Aren't Gonna Need It) [\[2\]](https://en.wikipedia.org/wiki/You_aren%27t_gonna_need_it)
_It says that you must always implement things when you actually need them, never when you just foresee that you need them._

_**YAGNI benefits:**_<br>
Adding functionality which is not needed right now can bring to the following consequences:
- Wasting time. Time is wasted to write unnecessary functionality instead of testing needed one.
- Imposing constraints on future features. Unnecessary features can prevent needed features in the future.
- New unnecessary feature cannot be fully tested because it isn't used anywhere.
- Code becomes excessively difficult.
- Snowball effect. Unnecessary features can be extended with unnecessary additions.

_**How to apply YAGNI:**_
- Don’t write code if you don’t need it right now.
- Remove code which is already not needed.

### SOLID [\[3\]](https://en.wikipedia.org/wiki/SOLID_(object-oriented_design))[\[4\]](http://www.cvc.uab.es/shared/teach/a21291/temes/object_oriented_design/materials_adicionals/principles_and_patterns.pdf)
It is an aggregation of five principles (so it isn't an acronym; each letter is a first letter in a corresponding sub-principle's title). These principles were first formulated for Object-Oriented Paradigm, but actually they're useful at architectural levels too (for components, modules of a system as a whole).

- **Single responsibility principle** [\[5\]](https://en.wikipedia.org/wiki/Single_responsibility_principle). It states that every software entity (class, module, function etc) should have responsibility over a single part of the functionality and that responsibility should be entirely encapsulated by the entity. _A software entity should have only one reason to change_.
- **Open/closed principle** [\[6\]](https://en.wikipedia.org/wiki/Open/closed_principle) _states that software entities should be open for extension, but closed for modification_. A software entity is closed if it is available for use by other modules. This assumes that the module has been given a well-defined, stable description (the interface in the sense of information hiding). An entity is open if it is still available for extension. For example, it should be possible to add fields to the data structures it contains, or new elements to the set of functions it performs.
- **Liskov substitution principle** [\[7\]](https://en.wikipedia.org/wiki/Liskov_substitution_principle). _It states that all base contracts (even an internal API) must be fulfilled_, and so all overrides of abstract member functions must require no more and promise no less than their base versions if they are to successfully fulfill the base’s contract.
- **Interface segregation principle** [\[8\]](https://en.wikipedia.org/wiki/Interface_segregation_principle) _states that no client should be forced to depend on entities it does not use_. Very large interfaces should be split into smaller and more specific ones so that clients will only have to know about the methods that are of interest to them. This principle is intended to keep a system decoupled and thus easier to refactor, change, and redeploy.
- **Dependency inversion principle** [\[9\]](https://en.wikipedia.org/wiki/Dependency_inversion_principle). It states:
  - High-level modules should not depend on low-level modules. Both should depend on abstractions.
  - Abstractions should not depend on details. Details should depend on abstractions.
  - Avoid depending upon volatile modules.

### KISS (Keep It Simple, Stupid) [\[10\]](http://web.archive.org/web/20160206225831/https://people.apache.org/~fhanik/kiss.html)
It is very important architectural principle. _It states that system simplicity is a key goal in design and unnecessary complexity should be avoided_.

The principle itself is simple yet it isn't obvious how to follow it in practice. Typically when developers are faced with a problem, they break it down into smaller pieces that they think they understand and then try to implement the solution in code. But usually they make a mistake and either those pieces are not small enough or understandable enough. This results in very complex implementations of even the most simple problems, another side effect is spaghetti code.

_**KISS benefits:**_
- Solve more tasks, faster.
- Get high code quality.
- Able to build larger systems, easier to maintain.
- Get more flexible, easier to extend, modify or re-factor code.
- Able to work in large development groups and large projects.

There are several steps to take, very simple, but could be challenging for some. As easy as it sounds, keeping it simple, is a matter of patience, mostly with yourself.

_**How to apply KISS:**_
- Don't consider yourself a genius.
- Break down your tasks into sub tasks that you think should take no longer than 4-12 hours to code.
- Break down your problems into many small problems. Each problem should be able to be solved within one or a very few classes.
- Keep your methods small, each method should never be more than 30-40 lines. Each method should only solve one little problem, not many uses cases.
- Keep your classes small, same methodology applies here as we described for methods.
- Don't be afraid of re-factor your code over and over again. If you think that the code can be shortened, just do this.
- Don't be afraid to throw away code. Re-factoring and recoding are two very important things.
- For all other scenarios, try to keep it as simple as possible.