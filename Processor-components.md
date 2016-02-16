Processors components are responsible for processing the incoming events and/or data, and can be both - synchronous and asynchronous.
It is also possible to create processor components that do not modify the data but only produce side-effects (e.g. send emails, send slack message, etc).

## "Hello world!" processor example

In the simplest instance, synchronous "Hello world!" processor component would look like this:
```js
export default (data) => {
    return Rx.Observable.return(`${data} - hello world!`);
};
```
This processor takes in data, converts it to a string and dispatches a new string with appended "- hello world!" sentence.  
Note that it returns [`Rx.Observable`](https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/observable.md) - this is a requirement for all processors since they are applied with [`.flatMap`](https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/selectmany.md).

## Asynchronous processor example

To do asynchronous processing, you need to simply return an observable and then `.flatMap` it with your asynchronous action.  
Here's an example of processor that executed Duckduckgo search using incoming `data.text` field:
```js
import {DDG} from 'node-ddg-api';
const ddg = new DDG('exynize-ddg');

export default (data) => Rx.Observable
    .return(data)
    .flatMap(input => Rx.Observable.create(obs => {
        ddg.instantAnswer(input.text, {skip_disambig: '0'}, (err, res) => {
            if (err) {
                obs.onError(err);
                return;
            }

            obs.onNext(Object.assign({}, data, res));
            obs.onCompleted();
        });
    }));
```

## Importing third-party node modules from NPM

Exynize provides a way to easily import and use third-party node modules from npm.  
All you need to do for it is simply write the import statement (e.g. config example above).  
Exynize will automatically install the required package during the execution of your component.  

## Providing configuration options

Sometimes you might need to allow to pass configuration options for the processor.  
This can be done by adding more parameters to the function.  
Here's an example of processor component that will send reply to Slack with `result` text:
```js
import Botkit from 'botkit';

export default (token, data) => Rx.Observable.create(obs => {
    const controller = Botkit.slackbot({debug: false});
    const bot = controller.spawn({token}).startRTM(err => {
        if (err) {
            obs.onError(err);
            return;
        }

        bot.reply({...data}, `Here's what I found: \n> ${data.result}`);
        obs.onCompleted();
    });
    return () => {
        bot.closeRTM();
    };
});
```

Note that `observable` variable will always be the __last__ parameter of the function.

## Examples

You can find real-world examples of processor components in [usecases folder](https://github.com/Exynize/exynize-platform/tree/master/usecases), currently the following ones are available:
- [Sentiment processor](https://github.com/Exynize/exynize-platform/blob/master/usecases/twitter/sentiment.js)
- [Slack reply processor](https://github.com/Exynize/exynize-platform/blob/master/usecases/slackbot/slack-reply.js)
- [Duckduckgo search processor](https://github.com/Exynize/exynize-platform/blob/master/usecases/slackbot/search.js)
- [Nominatim processor](https://github.com/Exynize/exynize-platform/blob/master/usecases/bbc/nominatim.js)
- [Full text processor](https://github.com/Exynize/exynize-platform/blob/master/usecases/bbc/fulltext.js)
- [FOX annotation processor](https://github.com/Exynize/exynize-platform/blob/master/usecases/bbc/annotations.js)