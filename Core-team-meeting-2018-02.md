Attendees: @staltz, @Widdershin, @jvanbruegge

Date: 2018-02-05

Recording of this call: `dat://38c3bb2ba98369d6898fc65da36effe5c8360105720f894a1d005a990223c672` viewed in either 

- [Beaker browser](http://beakerbrowser.com/)
- [Dat desktop](https://datproject.org/)
- `npm i -g dat` then `dat clone dat://38c3bb2ba98369d6898fc65da36effe5c8360105720f894a1d005a990223c672`

Topics:

- Forest lang update, by @Widdershin, **1:00**
  - Usable for very simple numerical calculations
  - Goal: usable for Helix Pi
  - Next steps: effects system, types
  - Similarity to Luna lang
- Overview of PR https://github.com/cyclejs/cyclejs/pull/759 by @jvanbruegge, **15:30**
  - Global event delegation
  - namespace tree
  - Possibilities of (intended / unintended?) transporting components out of subtrees
- Callbags by @staltz, **52:00**
  - Accidentally discovered while writing https://github.com/cyclejs/experiment-plugins
  - Motivation for callbags is basically zero overhead engine for Cycle.js internals
  - [Callbag-sample](https://github.com/staltz/callbag-sample/) paves the way for push-pull in Cycle.js
- Visual dataflow **1:07:45**
  - Hot-only streams required for visualization
  - Higher order streams are hard to visualize
  - @staltz: Does push-pull remove the need for many types of higher-order push streams?
  - @staltz: *Poster test*: can we print the program as a diagram on a poster, and have that static poster fully describe the program?
  - Differing opinions on whether or not to reduce all flatten use cases to either collections or pull collections
  - Differing opinions on whether to support dynamic diagrams or to only have static diagrams 