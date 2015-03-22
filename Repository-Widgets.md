## Repository Profile

It will render GitHub repository details to the selector.

**Parameters**
* _username_ is a string which has to be valid GitHub account username.
* _reponame_ is a string which has to be valid GitHub repository name owned by the above mentioned username.
* _selector_ is a string containing one or more [CSS selectors](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Getting_Started/Selectors) separated by commas.

```javascript
  Github.repoProfile({
    username: 'atom',
    reponame: 'atom',
    selector: '.repo-1'
  });
```

## Repository Activity

It will render GitHub repository details and public activity to the selector. Activities older than 90 days will not be shown in the feed.

**Parameters**
* _username_ is a string which has to be valid GitHub account username.
* _reponame_ is a string which has to be valid GitHub repository name owned by the above mentioned username.
* _selector_ is a string containing one or more [CSS selectors](https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Getting_Started/Selectors) separated by commas.
* _limit(optional)_ - default and maximum is 30 - is an integer value to restrict the number of recent activities you want to render.

```javascript
  Github.repoActivity({
    username: 'joyent',
    reponame: 'node',
    selector: '.repo-2',
    limit: 25
  });
```