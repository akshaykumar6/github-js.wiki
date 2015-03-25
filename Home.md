# Github.js

Github.js is a JavaScript plugin over [GitHub APIs v3](https://developer.github.com/v3/). It gives an easy way to feature your GitHub open-source contributions on your website or portfolio.

It provides widgets with simple UI featuring profile details and stream of public activities. Three types of useful widgets:
* [User](https://github.com/akshaykumar6/github-js/wiki/User-Widgets)
* [Repository](https://github.com/akshaykumar6/github-js/wiki/Repository-Widgets)
* [Organization](https://github.com/akshaykumar6/github-js/wiki/Organization-Widgets)

# Demo

[Click here](http://akshaykumar6.github.io/github-js) for live demo.

#Dependency

The plugin has hard dependency on [underscore.js](http://underscorejs.org/)(~v1.6.0). You can download it from [here](https://github.com/jashkenas/underscore/archive/1.6.0.zip).

# Installation

Add **github.js** and **github.css** to your project. [Download](https://github.com/akshaykumar6/github-js/archive/master.zip).

```html
<link rel='stylesheet' href='github.css'/>

// Add underscore.js 
<script type="text/javascript" src="underscore-min.js"></script>
<script type="text/javascript" src='github.js'></script>
```

Github.js is available via [bower](http://bower.io/search/?q=githubjs) and [npm](https://www.npmjs.com/package/githubjs).
```
$ bower install --save githubjs
$ npm install --save githubjs
```

# Authorization

GitHub APIs have [rate limit](https://developer.github.com/v3/#rate-limiting) on the number of requests a user can make. An Authenticated user can make upto 5,000 requests per hour. But, unauthenticated user can only make 60 requests per hour. Unauthenticated requests are associated with your IP address. Therefore, authenticated requests are always preferred. All the widgets support [OAuth](https://developer.github.com/v3/oauth/) authorization protocol of GitHub.

You can pass this token with other parameters like:

```javascript
Github.userProfile({
  username: "jashkenas",
  OAuth: 'OAUTH-TOKEN',
  selector: ".user-1"
});
```

You can create your personal access token [here](https://github.com/settings/applications).