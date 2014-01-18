There are 2 options for creating an initial package with both basic functionality and structure. The easiest and quickest way is to generate a package using the command line tool provided (currently not implemented), or manually coding a package yourself using the guidelines below. Then you will want to load your package (link at bottom of the page).

### Generating a package
Details to be added in future

### Manually creating a package
First decide a name for your package and create a folder in the packages directory using this name (making sure the name is lower case and only uses alphabetical characters) and we will refer to this as the package name for the rest of this tutorial.

Once that folder is created you will also want to create the following folders and files inside the folder you just created.

#### Folders and files to create

* [[config]] (folder)
* [[config/default_options.json]] (file)
* [[nls]] (folder)
* [[nls/strings.js]]
* [[nls/en]] (folder)
* [[nls/en/strings.js]] (file)
* [[views]] (folder)
* [[views/partial.mustache]] (file)
* [[data.json]] (file)
* [[icon.png]] (image)
* [[main.js]] (file)
* [[package.json]] (file)
* [[schema.json]] (file)
* [[style.css]] (file)

With these folders and files in your package it can already be assumed that your package is only available in the language English, has some default options for the inner workings of the package, exists as a partial, contains sample data and has schema to validate against as well as some custom styling and an icon and package information so that it can be accessed from the package list.

While the code is not there yet, the advantage of regeneration packages having very specific directory structures and file names means you can already deduce what a file or folder is for without having to dive into the code making it easier for potentially none coders, or anyone with a small amount of experience with client side scripting.

Now that you have the files and folder, click the file links above relevant to the package files you have not coded yet to write some boilerplate code (available at the bottom of each page). Once that is done you can move on the next step which is loading the package onto a page.

[[Loading a package]]

