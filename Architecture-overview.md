# Architecture overview

> A general overview of the architecture and workflow of Exynize platform

Exynize platform is based on technologies provided by modern javascript stack to make it easy to learn, develop and run custom functions and pipelines in the cloud.
The core of the platform is based on [node.js](https://nodejs.org/en/) which provides a robust way to run user-created code in a controlled, sandboxed environment.
Using [npm](https://npmjs.org/) allows users to re-use hundreds of thousands of existing packages in their code.
Exynize also utilizes [babel.js](https://babeljs.io/) that is used to provide the latest possible javascript syntax and langauge features.

The core of the platform is built around [RxJS](https://github.com/Reactive-Extensions/RxJS) that provides a great API for asynchronous programming with observable streams.
RxJS allows to easily create functions that can be both synchronous or asynchronous, as well as to create source functions that are capable of dispatching more than one value over time.
If one would to simplify the whole platform into one line of code, it'd look like this:
```js
const pipeline = userProcessingFunctions
  .reduce((fn, stream) => stream.flatMap(fn), Rx.Observable.create(sourceFunction))
  .subscribe(result => renderFunction(result));
```

Using RxJS also allows to distribute all of the user functions that needs to be executed between several dedicated runner nodes.
During execution, Exynize instantiates every user function as a small, stand-alone service.
This allows to distribute intensive tasks among several VMs, balance resources in a better way, as well as to spawn multiple instances of the same processing function to enable effortless horizontal scaling.

Distribution and scaling is achieved by using [Runner](https://github.com/Exynize/exynize-runner) services which rely on [RabbitMQ](https://www.rabbitmq.com/) message bus for communication.
To simplify interactions with the RabbitMQ, Exynize utilizes [Microwork.js](https://github.com/yamalight/microwork) library that provides a simple abstract interface for it, as well as scaling and balancing features.

The [REST](https://github.com/Exynize/exynize-rest) API is built using [Express.js](http://expressjs.com/) and uses [RethinkDB](https://www.rethinkdb.com/) for storage.
RethinkDB is also used internally in REST as message bus for communication between pipeline running child processes and the user-facing APIs.

The [UI](https://github.com/Exynize/exynize-ui) is created using [React.js](https://facebook.github.io/react/) for rendering and RxJS for managing state.
[Bootstrap](http://getbootstrap.com/) css framework along with [Bootswatch Paper](https://bootswatch.com/paper/) theme is used for styling.
Packaging, minification and all other tasks are handled by [Webpack](http://webpack.github.io/).
The same stack is also used for compilation of the user-defined render components.

WebSockets are used in cases when the real-time data transfer is required.
For example, when providing live updates to rendered pipeline result.
