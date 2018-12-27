# Zeit

[Zeit Now](https://zeit.co/docs) is a service that hosts serverless web apps - for free. The catch is that it can't run databases or interact with a file system. It just does "lambda" style functions.

## Using the GitHub Integration

We use their GitHub integration to automatically deploy apps in pull requests and in the master branch. Each time it deploys, it hosts that deployment at a unique url.

| (1) click "Show all checks" (ignore the Now Bot) | (2) click details to get to the deployment|
|-----------|--------------|
|![Zeit Pull Request](https://raw.githubusercontent.com/sandboxneu/wiki/master/zeit-pr.PNG)|![Zeit Pull Request Details](https://raw.githubusercontent.com/sandboxneu/wiki/master/zeit-pr2_LI.jpg)|


## Setup for React

1. Create a `now.json` file at the root level of the app:
```json
{
    "version": 2,
    "name": "YOUR-APPNAME",
    "builds": [
        { "src": "package.json", "use": "@now/static-build" }
    ],
    "routes": [
      {"src": "^/static/(.*)", "dest": "/static/$1"},
      {"src": "/.*", "dest": "/index.html"}
    ]
}
```
This tells Now to use package.json to build a the site and then statically host it.

[Empathic-accuracy now.json example](https://github.com/sandboxneu/empathic-accuracy/blob/master/now.json)

2. Add a script to `package.json`:
```
"now-build": "npm run build && mv build dist"
```
This tells Now how to build the site. We run the React build script to generate production static files and move them to the dist folder where Now expects them to be.

[Empathic-accuracy package.json example](https://github.com/sandboxneu/empathic-accuracy/blob/master/package.json)