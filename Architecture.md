### Design
The central architecture of SOCRAT was conceptualized keeping one thing in mind - scalability.

[Nicholas C. Zakas](https://github.com/nzakas) in his popular talk ["Scalable JavaScript Application Architecture"](http://www.slideshare.net/nzakas/scalable-javascript-application-architecture), laid a foundation for creating scalable and maintainable [single-page application architectures](https://en.wikipedia.org/wiki/Single-page_application). His ideas were further extended by [Addy Osmani](https://github.com/addyosmani) in his article ["Patterns For Large-Scale JavaScript Application Architecture"](https://addyosmani.com/largescalejavascript/).
[Markus Kohlhase](https://github.com/flosse) implemented [a small framework](https://github.com/flosse/scaleApp) based on a decoupled, event-driven architecture inspired by Zakas's ideas. Another extensible, widely used framework is [AngularJs](https://angularjs.org/), which implements many similar ideas including modularity, messaging services, and easy testability.

SOCRAT in many core parts is based on these great works and further extends them. The resulting architecture is robust, very flexible, and easily scalable.
