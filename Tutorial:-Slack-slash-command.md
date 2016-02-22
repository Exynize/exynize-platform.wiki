This tutorial will guide you through creation of the pipeline that will act as a receiver for Slack slash command.
It assumes that you have either registered at cloud version of Exynize or deployed your own copy of the platform, and finished the ["Hello world" tutorial](https://github.com/Exynize/exynize-platform/wiki/Hello-world-tutorial).

# Step 1: Slack slash command source

First, we'll create a source component that will accept requests from Slack slash commands.  
Here's how the code will look:
```js
const subj = new Rx.Subject();
// listen for all requests
export const routeHandler = (req) => subj.onNext(req);
// main function
export default (obs) => {
    // (optional) send init for debugging purposes
    obs.onNext('init');
    // pipe HTTP requests to output
    subj.subscribe(obs);
};

```

This component will keep dispatching HTTP requests as they come in without ever completing (so, it has to be stopped manually).

# Step 2: Stringify processor

Next, we'll create a simple stringify component that will output stringified version of incoming object.  
Here's how the code will look:
```js
export default (data) => {
    return Rx.Observable.return(`Here's what we've got: ${JSON.stringify(data)}`);
};
```

# Step 3: Basic renderer

Since we don't really need a renderer for this pipeline, we'll use basic string renderer from "Hello world" tutorial for debugging purposes.

# Step 4: Pipeline assembly

Now that all the components have been created, we need to assemble them into a pipeline.  
No configuration for the source or components is required.

Make sure to test the pipeline by pressing "Test" button before saving it using the "Save" button.

# Step 6: Running and viewing results

After you have assembled the pipeline and know its URI, you can create and configure new Slack slash command using [this link](https://my.slack.com/services/new/slash-commands).

Now that you've assembled, tested and saved your new pipeline, you can start it and view the rendered result by clicking "Web" button next to pipeline name.

Once you send execute slash command in Slack, you should see the incoming request appear in web UI immediately.
