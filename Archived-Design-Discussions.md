This is an archive of old Pyomo design discussions that have either been resolved or haven't had any new activity in the last 6 months. The details of these discussions can be found in the linked issues and closed issues can always be reopened if there is renewed interest.

**Expression System**
* [#2329](https://github.com/Pyomo/pyomo/pull/2329) Add a QuadraticExpression Node

**Modeling Components**
* [#34](https://github.com/Pyomo/pyomo/issues/34) Create a new component: MutableParam
   * Create a new component to separate the semantics of mutable and immutable parameters
* [#98](https://github.com/Pyomo/pyomo/issues/98) Simplified Model classes
   * Make `ConcreteModel` and `AbstractModel` classes an even "thinner vaneer" over top of `Block`
* [#283](https://github.com/Pyomo/pyomo/issues/283) Allow file objects as a valid DataPortal

**Transformations**
* [#273](https://github.com/Pyomo/pyomo/issues/273) Deprecate Model Transformations
   * Proposes several old model transformations either be deprecated or be updated to use the new expression tree walkers

**Solver Interfaces**

* [#313](https://github.com/Pyomo/pyomo/issues/313) Support for symphony solve
   * Add symphony solver support for parallel optimization
* [#389](https://github.com/Pyomo/pyomo/pull/389) Nested Decomp
* [#1096](https://github.com/Pyomo/pyomo/issues/1096) Add interface to OSQP
   * Add support for OSQP solver

**Testing and CI**
