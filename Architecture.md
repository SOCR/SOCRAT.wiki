## Design
> “All modules are equal, but some modules are more equal than others.”

The central architecture of `SOCRAT` was conceptualized keeping one thing in mind - scalability.

[Nicholas C. Zakas](https://github.com/nzakas) in his popular talk ["Scalable JavaScript Application Architecture"](http://www.slideshare.net/nzakas/scalable-javascript-application-architecture), laid a foundation for creating scalable and maintainable [single-page application architectures](https://en.wikipedia.org/wiki/Single-page_application). His ideas were further extended by [Addy Osmani](https://github.com/addyosmani) in his article ["Patterns For Large-Scale JavaScript Application Architecture"](https://addyosmani.com/largescalejavascript/).
[Markus Kohlhase](https://github.com/flosse) implemented [`scaleApp`](https://github.com/flosse/scaleApp), a small framework based on a decoupled, event-driven architecture inspired by Zakas's ideas. Another extensible, widely used framework is [`AngularJs`](https://angularjs.org/), which implements many similar ideas including modularity, messaging services, and easy testability.

`SOCRAT` in many core parts is based on these great works and further extends them. The resulting architecture is robust, very flexible, and easily scalable.

`SOCRAT` follows maximally decoupled, modular architecture, based on [`AngularJs` modules](https://docs.angularjs.org/guide/module), that are implemented via [`CoffeeScript` classes](http://coffeescript.org/#classes). [`AngularJs`'s dependency injection](https://docs.angularjs.org/guide/di) is used to manage each module components, while modules themselves try to avoid having other modules as direct dependencies, except for [`Core modules`](https://github.com/SOCR/SOCRAT/wiki/Core). This [wiki page](https://github.com/SOCR/SOCRAT/wiki/Module-structure) explains in detail how to quickly build a custom module.
