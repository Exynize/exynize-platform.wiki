This tutorial will guide you through creation of the basic "Hello world" pipeline.
It assumes that you have either registered at cloud version of Exynize or deployed your own copy of the platform.

# Step 1: "Hello world" source

First, we'll create a source component that will dispatch a string `"Hello world!"` and end immediately.  
Here's how the code will look:
```js
export default (obs) => {
    obs.onNext('Hello world!');
    obs.onCompleted();
};
```

As mentioned in the description of [source components](https://github.com/Exynize/exynize-platform/wiki/Source-components), the function that we export as default in this code will be passed to [`Rx.Observable.create`](https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/create.md) to get new Observable.  
In this case, the observable will only dispatch one value (`Hello world!`) and complete immediately.

Make sure to hit "Test" button once you enter the code into the Exynize editor to see the resulting output.

# Step 2: Basic string processor

Next, we'll create a simple processor component that will generate a new string using the input data and a preset template.  
Here's how the code will look:
```js
export default (data) => {
    return Rx.Observable.return(`${data} => processed!`);
};
```

As mentioned in the description of [processor components](https://github.com/Exynize/exynize-platform/wiki/Processor-components), the function that we export as default in this code will be applied to the source using [`.flatMap`](https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/selectmany.md) operator.  
That's why we return new Observable instead of just value.
This simple change allows us to easily create both sync and async processors without changing syntax.  

The result of this processor will be a new string created from the template we'd used. 
E.g. if data was `Hello world!`, the output of this processor would be `Hello world! => processed!`.
You can test this by entering `Hello world!` into data field in Exynize editor and hitting "Test" button.

# Step 3: Basic string renderer

Finally, we need to create a render component that will display results.
We'll create a simple one that will just render incoming data a string.
Here's how the code will look:
```js
export default () => React.createClass({
    render() {
        return <div>{this.props.data}</div>;
    }
});
```

As mentioned in the description of [render components](https://github.com/Exynize/exynize-platform/wiki/Render-components), the function that we export as default in this code will be used to create a React component that will be displayed to user.  

You can test this component by entering `Hello world!` into data field in Exynize editor and hitting "Test" button.
You will see rendered representation of your component.

# Step 4: Pipeline assembly



# Step 5: Running and viewing results

