The role of the browser / What is a static site?

# What is this site?

This site is a website application. The goal of the application is described in the [main](https://github.com/MathPeople/MathPeople.github.io/wiki) wiki. This project runs on any (modern enough) browser, as in the browser offers the environment in which this project does its thing. You don't have to install anything in order to use the features here -- the site itself is the application.

The end user is the student in the seminar course, who has only to navigate to the site in order to use it. You the seminar host have to do a little more to use this site, and the extra stuff you do is all related to HTML/etc files which make up any website. You don't have to be an expert in HTML/etc to do this, though, if these wikis are in any way useful. See the [New Qual](https://github.com/MathPeople/MathPeople.github.io/wiki/New-Qual) wiki for an overview of all the HTML/etc interaction required of you (it's not a lot) to make a new qual page.

If you want to know all the different languages used in this project, here is the list:
- HTML: Elements which a browser displays. The parts that you see on a web page -- text, images, links -- are written in HTML.
- CSS: Directions telling the browser how to display these elements, like colors, spacing, position, etc.
- JavaScript: The Turing-complete part of the project, the processing language. In terms of cumulative file size, javascript is the biggest part of this project outside of the problems repository itself.
- XML: Data storage language which allows for easy working with metadata. Problems are stored as XML files.
- XPath: Querying language which selects parts of XML files. This language is how we search through the problems repository and grab problems of interest.

All of these languages are built into the browser, requiring no work on our part to install. Shoutout to the effort gone into making browsers work.

# Role of the Internet

This is a static website, meaning there is a one-way flow of information from the server to your browser. This is opposed to a dynamic website, like Overleaf or Gmail, which include the passage of information both to and from the server. Things you do on dynamic sites get saved on servers somewhere so that you can access them from another computer on the internet later. Static sites are totally local in that the server only serves to give you the application -- once it is loaded in your browser, your computer runs the application and everything is limited to your computer.

The most intended way to use this site is to navigate to the url in a browser with an internet connection. However it is completely possible, and not too difficult, to use this site offline because it is a static site. This is a key feature of static sites. The obvious benefit to this feature is if you want to use this site without an internet connection, like if you are going somewhere with spotty/no internet and want to still study for your qual (or develop the site if you are a seminar leader). If there is sufficient interest in using this site offline let us know and we can work something out (at the moment this feature is not a focus of the site developers).

The other key feature of static sites, which is more important for you the end user to know about, is that they have no way of communicating information to the server. This means that you cannot actually change the website, neither damage nor improve it, from the site itself. You have to go to the server (GitHub and GitHub pages) to change the site. If you are playing around with the problems and find that everything breaks and the website is totally useless, fear not. You do not have the power to break the website unless you have been given access to the GitHub pages repository which makes up this site, which is only possible if you know that is what you are doing. Just refresh the page and it will be fixed, or in the worst case scenario clear your browser's cache/data and whatever changes you made will disappear.

# Local Hosting

Sometimes you need to host the site locally, like if you are making and testing changes to it. This is done with Jekyll's `bundle exec jekyll serve`, whatever that is.