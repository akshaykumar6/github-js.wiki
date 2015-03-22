# User Widgets

## User Profile

It will render GitHub user details to the selector. Only the public repositories count will be shown on the widget.

**Parameters**
* _username_ is a string which has to be valid GitHub account username.
* _selector_ is a string containing one or more [CSS selectors](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Getting_Started/Selectors) separated by commas.

```javascript
  Github.userProfile({
    username: "jashkenas",
    selector: ".user-1"
  });
```

## User Profile

It will render GitHub user details and public activity to the selector. Activities older than 90 days will not be shown in the feed.

**Parameters**
* _username_ is a string which has to be valid GitHub account username.
* _selector_ is a string containing one or more [CSS selectors](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Getting_Started/Selectors) separated by commas.
* _limit(optional)_ - default and maximum is 30 - is an integer value to restrict the number of recent activities you want to render.

```javascript
  Github.userActivity({
    username: "torvalds",
    selector: ".user-2",
    limit: 20
  });
```