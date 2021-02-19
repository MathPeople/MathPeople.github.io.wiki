Assuming you have created and populated a problems repository (and organized it with appropriate metainformation), what can you do with it? Here are the supported ways of using the problems:
- Displaying one problem at a time
- Displaying all matches from a given XPath query
- Taking an XPath from the user and displaying all problem matches
- Practice test generation

# Import the Qual and Initialize

To do anything mentioned in this wiki entry requires importing a qual and initializing the javascript. This is done by adding these two elements to the document's head:
```
<link rel="problems-repository" href="qualName">
<script type="text/javascript" href="/scripts/problems.js"></script>
```

If you are just typesetting a static page then this is enough. The `problems.js` script will find the `<link>` element pointing to the problems to import, import those problems, and then look through the document and find and process any of the items described below which need typesetting.

If, for some reason, you have to insert the material described below after the page loads, then the startup won't catch it and you need to tell `problems.js` that there is stuff to typeset. You can do this by calling the function `scanAndProcessDOMProblems()`, which does what was described in the previous paragraph but does so on demand.

# Displaying Targeted Problems

Whether you want to display a single problem or a whole list of problems, the XPath approach is the same. It is very easy to tailor an XPath to a specific problem: just enter the problem's id as the XPath, no punctuation or spaces, and only that single problem will match. Thus we cover both single problems and problems lists simultaneously.

Setting up the DOM elements as instructions for this process is simple. Just add a div element with the `problems-repository-xpath` set, like so:
```
<div problems-repository-xpath="//topics/RiemannSurfaces"></div>
```

Upon processing, the innerHTML of this div element will be filled with the contents of the matching problems. The particulars of these can be controlled, which we cover next.

## Default Dispaly

The default display is to take the matching problems and give each one a `<details>` element. The `<summary>` of this `<details>` element is the problem, while the solution is set as the non-summary contents of the `<details>`. This means the problem is always visible but the solution toggles between shown and hidden based on user interaction.

If a problem is given in solo mode, there is no solution to offer. It doesn't make sense to give a `<details>` element with no contents, so no `<details>` is placed but instead a `<div>` plays that role.

## Question Only Display

This is done by setting the `problems-repository-display-mode` attribute to `"questiononly"`, like here:
```
<div problems-repository-xpath="q14_2" problems-repository-display-mode="questiononly"></div>
```

This will only give the questions of the matched problems, hiding the solutions. You could alternatively set the attribute to `"solutiononly"` to show only the solution.

## Searchable List

Sometimes the list of problems we give will still be big, and it might benefit our students to be able to filter them. Adding the attribute `problems-repository-searchable` (with any value) puts in a little XPath search bar. When a value is entered, that is used to filer the problems and any nonmatches are hidden. This can help students manage the list of problems we present to them.

The search bar will be set up with the value of the `problems-repository-searchable` attribute. Leaving it as a blank string `""` will hide all problems, whereas setting it to wildcard `"*"` will show all problems.

# Practice Tests

Another use of the problems, besides just showing them, is to use them for practice tests. Add an element like this:
```
<div problems-repository-practice-test="/quals/complex/classic.xml"></div>
```

The practice test configuration file given at this location will be loaded and used to generate a practice test form the currently imported problems repository.