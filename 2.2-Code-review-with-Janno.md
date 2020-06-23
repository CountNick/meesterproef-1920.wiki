As we discovered Jo and Marcel were actually expecting to see a single page application, and we had already made our codebase in Express we had to come up with some kind of solution for this.

I asked Janno how we could make a server side rendered single page application and he gave me the advice to look at a frontend framework.

I started looking into some frontend framework solution like React and Vue, and did some research about SSR an application like that. I made the discovery that it is possible to make a SSR SPA, the only quirk here is that the page gets rendered on the serverside and clientside js is still needed in order to make routing work.

Since we already had a bunch of code and we didn't want to start from scratch again, i decided it would be best to make a hybrid web application. This way we could realise clientside single page functionalities, without losing the serverside rendered pages. This would make it so people without javascript on the client can also see a version of the application running in the browser.