## Organization Profile

It will render GitHub organization details to the selector. Only the public repositories count will be shown in the widget.

**Parameters**
* _orgname_ is a string which has to be valid GitHub account organization username.
* _selector_ is a string containing one or more [CSS selectors](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Getting_Started/Selectors) separated by commas.

```javascript
  Github.orgProfile({
   orgname: 'facebook',
   selector: '.org-1'
  });
```

## Organization Activity

It will render GitHub organization details and public activity to the selector. Activities older than 90 days will not be shown in the feed.

**Parameters**
* _orgname_ is a string which has to be valid GitHub account organization username.
* _selector_ is a string containing one or more [CSS selectors](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Getting_Started/Selectors) separated by commas.
* _limit(optional)_ - default and maximum is 30 - is an integer value to restrict the number of recent activities you want to render.

```javascript
  Github.orgActivity({
   orgname: 'google',
   selector: '.org-2'
  });
``` 