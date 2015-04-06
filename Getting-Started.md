# Getting Started

This documentation is designed to let you quickly start exploring and developing web applications with the Github.js library.

## Download and Setup

1. Create a project folder `myapp`.

2. Create `index.html` file in the project folder.(leave it empty, we'll add content later)

3. Download the underscore.js library from [here](http://underscorejs.org/). Create a folder named `underscore`. Then, save the file as `underscore.min.js` in `underscore` folder.

 [Note: Use the production version for improving performance.]

4. Download [Github.js](http://akshaykumar6.github.io/github-js) library from [here](https://github.com/akshaykumar6/github-js/archive/master.zip).

5. Unzip the zip file `github-js-master.zip` in the project folder.

6. Rename the unziped folder to `github-js`.

7. Now, you should have folder structure like this:

```bash
	myapp/
    |
    |---index.html
    |   
    |---github-js/
    |   |---.gitignore
    |   |---bower.json
    |   |---Gruntfile.js
    |   |---LICENSE
    |   |---package.json
    |   |---README.md
    |   |   
    |   |---dist/
    |   |   |---github.min.css
    |   |   |---github.min.js
    |   |       
    |   |---src/
    |       |---github.css
    |       |---github.js
    |           
    |---underscore/
        |---underscore-min.js
```


## Linking it to a web page

Copy the HTML below to link `index.html` with the library.

```html
<!DOCTYPE html>
<html>
<head>
	<title>My App</title>
	<!-- Adding CSS stylesheet -->
	<link rel="stylesheet" type="text/css" href="github-js/dist/github.min.css">
</head>
<body>
	<div id="myProfile">
	</div>
    <!-- Adding underscore.js dependency -->
	<script type="text/javascript" src="underscore/underscore-min.js"></script>
	<!-- Adding github.js library -->
	<script type="text/javascript" src="github-js/dist/github.min.js"></script>
</body>
</html>
```

## Using library functions

Get the widgets using the below JavaScript code.


```html
<!DOCTYPE html>
<html>
<head>
	<title>My App</title>
	<!-- Adding CSS stylesheet -->
	<link rel="stylesheet" type="text/css" href="github-js/dist/github.min.css">
</head>
<body>
	<div id="myProfile">
	</div>
    <!-- Adding underscore.js dependency -->
	<script type="text/javascript" src="underscore/underscore-min.js"></script>
	<!-- Adding github.js library -->
	<script type="text/javascript" src="github-js/dist/github.min.js"></script>
    <!-- Using library functions -->
	<script type="text/javascript">
		Github.userActivity({
        	username: 'akshaykumar6',
        	selector: '#myProfile'
		});
	</script>
</body>
</html>
```

You can style the `#myProfile` div as per your requirement. Refer the [documentation](https://github.com/akshaykumar6/github-js/wiki) for more functions.