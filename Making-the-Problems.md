# Problem Editor Guide

First and foremost, we are talking about the editor here: [https://mathpeople.github.io/content/tex.html](https://mathpeople.github.io/content/tex.html).

This editor page allows you to enter a problem/solution pair in LaTeX (ish) and save it in the format required for display on the rest of the site. Problems are saved in XML files and, as long as you use this editor to obtain them, you don't have to worry about the specific file structure or even what XML is, though you should check out the [File Format](https://github.com/MathPeople/MathPeople.github.io/wiki/File-Format) wiki to understand the file format before getting too deep into making your problems repository. To use the editor you just enter the TeX, apply the appropriate metainformation, download the generated files, and distribute them appropriately. The [GitHub](https://github.com/MathPeople/MathPeople.github.io/wiki/GitHub) wiki describes how to interact with the repository and what role GitHub plays in this project (i.e. the highest level of saving your work).

If you are writing a problem for a specific qual which is supported on this site, be sure to enter which qual before you do any work. This will make sure all the problems corresponding to that qual are loaded, all the existing metainformation is set up, and it will help with avoiding naming conflicts. See the [New Qual](https://github.com/MathPeople/MathPeople.github.io/wiki/New-Qual) wiki if your qual has not been initialized -- the qual must be initialized before it can be accessed in the editor.

## Creating and Saving

The primary purpose of this editor is to create a folder of files, one file for each problem, which you download to your computer and then upload to GitHub where they become part of the site. There are a few levels of storage between a blank page and a finished online problems folder, so we describe them here.

### Navigating and Creating Problems During a Browser Session

When you are on the TeX editor page you have a copy of the active problems repository loaded at all times, stored by id. At first this is empty, but you can import a qual and once you do that you will have that qual's problems loaded. Most of these problems are inactive, just sitting in the  background (the javascript engine powering your browser), but there is always one active problem. The active problem is the one which is displayed in the GUI. Clicking the `Clear/New Problem` button blurs the currently active problem (not erasing it, it just loses the focus) and focuses on a problem with id `changeMe`, then it resets all the data in the GUI/active problem to be blank. Unless the previously active problem also had the id `changeMe` it will not be lost in this process but will instead be stored and accessible by whatever id it has.

When it is asked to save problems, this editor ignores a problem if its id is `changeMe`, which is also what it starts a blank problem as. If you don't want to lose the problem then you have to change the id by entering a new id into the id box. There are two potential effects of entering a new id: if you choose a not-yet-used id, the editor will rename the active problem to that new id. You can even tell if the id you enter is in use because the box will offer suggestions for every problem id which is already in use. If you don't enter one of those suggestions then you will have entered a new id.

The other case is that you enter the id of an existing problem. This does not overwrite/erase anything (as long as the active problem has an id other than `changeMe`) and it does not rename anything. Instead it switches the focus from the previously active problem to the problem you just entered. Behind the scenes it moves the previously focused problem into the background with all the other background problems, stored by its id (unless that id is `changeMe`, in which case it is just lost), and then fetches the problem under the newly entered id and brings it to focus.

If for some reason you want to completely erase a problem, you can do so by renaming it to `changeMe`. Do not do this to any problem you care about. The editor ignores any problem with id `changeMe` when either saving or autosaving, so this effectively takes the problem out of the realm of the editor's consideration (i.e. erases it). If you navigate to a different problem now then the problem marked `changeMe` will be lost upon populating the GUI with the named problem's data. Alternatively, clicking the `Clear/New Problem` button at this point will erase all the data in the `changeMe` problem and it will be no longer retrievable.

### Standalone Problem

You can write problems and save them one at a time. Click the `save` button and this site will generate a file containing the active problem and will offer it to you to save somewhere on your computer. The contents of this file are what is visible in the code out area. This is the simplest way to obtain a single problem file. The downside to this is that you have to manually add the problem id to the `problemsList.txt` file, and then repeat this process with each new problem you write. There is no reason you should ever manually alter the `problemsList.txt` file, so don't use this `save` button if you are trying to directly add to the repository. This button is more for if a student works on a single problem and wants to send their work to the seminar instructor so the instructor can add it to the repository.

### Problem in a Qual

If you have successfully initiated a qual on this site and have given the qual some problems, you will want to preload the whole qual page's set of problems before you work on new problems for that qual. Doing this lets the editor help with avoiding name conflicts, populates metainformation lists with the metainformation from all the problems in the qual, and allows downloading the whole folder at once when you are done making your changes. To import a qual, enter the name of your qual in the appropriate input at the top.

When a qual is loaded you can open a saved problem by entering the id into the problem id box. This allows you to modify existing problems. Remember this does not actually affect the site -- you have to change the folder in the master branch on GitHub in order for your changes to actually be made live.

You can create multiple new problems in a session without saving each one independently because the whole list of problems is held by the editor while it is open. Once you have finished your session and are ready to download the new problems all at once (along with all the old problems too), click the `Save All` button to get a `.zip` folder with all problems in that qual. You have to unzip the folder on your own computer and then put that new folder onto GitHub (or your local version, depending on how you open this website) to make the changes affect the website.

### Autosaving

There is a way to work with autosaving, where each problem is kept stored in browser storage so that they are not lost when you close the window. To do this, enter `local` as the qual name when you begin. This creates and maintains a local repository of questions inside your browser, so you only have to click `save` when you are ready to use the folder. Enter `local qualName` to initialize the local repository and then load the current set of problems for the corresponding qual.

Autosave is a wonderful thing when it works. As we saw above, the problems are already automatically saved <em>during</em> a browser session. Enabling autosave by using the `local` qualName essentially extends this behavior to persist <em>between</em> browser sessions. You can turn off your computer if you want and the changes will still be saved in the browser's local storage. Just know that this autosave can only go so far -- if you clear your browser's cache/memory (this happens automatically in private/incognito mode) then you will lose any autosaved problems. Also you should test the autosave feature before relying on it. Testing consists of trying it out on just one problem: on a new load, enter `local` to initialize autosave. Enter some stuff into the active problem and rename it to something other than `changeMe`. Close the browser. Reopen it, enter `local` again, and see if you can find the test problem you made. If so then autosave works, and if not then it doesn't.

The erase button for local storage will erase all the locally stored problems from browser memory. It does not erase any actual files (browsers can't do that), it just clears the autosaved data. This feature is for clearing up browser memory without totally resetting the browser memory (which you can do from some setting in your browser), which would also lose some other information you may not want to lose like soft renames (instructor names, etc).

## Components of the Editor

### Dispalying Tex with MathJax

LaTeX is completely handled by MathJax, which sacrifices some functionality in order to make TeX work on a website. For the most part things work how you want them to, but the curious problem author can check out MathJax' site (http://docs.mathjax.org/en/latest/input/tex/differences.html) to see what can and cannot be done with MathJax.

MathJax' approach is HTML first, TeX second, and it is worth knowing that you are technically writing HTML when you enter TeX here. Specifically, the text you enter into the TeX input boxes is displayed by directly adding it to the innerHTML properties of certain DOM elements. It is possible for you to add HTML content in the TeX itself, for example `... gives us $a+b$, which by <a href="https://ncatlab.org/nlab/show/Fubini+theorem">Fubini's Theorem</a> equals $b+a$, ...`, and it will function. For those of you unfamiliar with HTML, this example adds a link to nlab's page on Fubini's Theorem.

This HTML first approach also means that newline characters, which separate paragraphs, don't have an effect because they are ignored in HTML. In order for new lines to appear, the text you enter is preprocessed to replace every newline character `"\n"` with the `<br>` (line break) HTML element. It is hard to imagine a situation in which this information would be necessary to know, but there it is.

### xmlNodeName Format

Everything is ultimately saved in XML on this site, so values have to follow xmlNodeName syntax rules. There are official standardized rules declared somewhere, but browsers don't follow them very strictly and we don't care so much about them. Just don't use spaces or commas (underscores and periods are ok) and, while numbers are allowed in the string, the string must start with a letter. You will be stopped if you try an invalid string, so there isn't much to worry about in terms of what is or isn't allowed as long as you keep your eye out for names getting rejected.

### Problem/Solution or Solo Act?

The intended purpose of this tool is to write problem/solution pairs, but sometimes you may want to write something which more naturally exists on its own, like a summary of some topic or theorem. There is a button to toggle between pair mode and solo mode. Solo mode does not store a solution node in the problem file. If a problem file is encountered which has no solution node, that problem is considered to be in solo mode.

When switching to solo mode, the solution of the active problem is erased. Understandably this can cause extreme frustration if it was done in error. To mitigate losses, any time a solution is erased from this button press a little box is added at the bottom of the page in the data recovery zone (which only appears when necessary). This box contains the tex which used to be the solution but which got erased. At least with that you can copy and paste it back in should you accidentally switch to solo mode on a problem which is supposed to be in pair mode.

# Metainformation

One of the major benefits to using this site over a homemade TeX document to host the problems is the metainformation feature. Ultimately, metainformation is just a collection of extra tags which a problem file may or may not have. The metainformation can be used by the students directly as a means of [searching](https://github.com/MathPeople/MathPeople.github.io/wiki/XPath) through the problems. The other use is in the [practice test generator](https://github.com/MathPeople/MathPeople.github.io/wiki/Test-Generator), which takes a configuration in the form of a description via metainformation when it generates tests. It is up to you, the user of this editor to author problems, to choose your metainformation to be useful for the problems you are adding. It may be worth your while to take a look at existing quals to see what metainformation is used in their organization -- you can do this by entering their qual names into the box at the top of the editor (refresh the page to start over).

There are three types of metainformation: checkbox, radio, and scale. Checkbox is the simplest type and is just a list of tags which you choose whether they apply to this problem. An example of checkbox information would be which topics are involved in the problem and its intended solution.

Radio is the same as checkbox except one and only one tag is applied at a time. An example of a radio metainformation would be which test the problem came from, or whether the problem is a viable test question or is more of a background-theory-but-can't-really-be-asked type of question. Because radio forces one option to be selected, it comes with a default option which applies to any problem written before the radio metainformation was introduced. This default behavior is what makes radio technically more complicated than checkbox.

Scale is a number scale. It is functionally similar to radio in that one and only one number is chosen (the default is always 0), but the number is stored differently and is interpreted as a number. Anything which can be numerically compared, like relative length of intended solution or relative difficulty (though this is subjective and might be hard to measure), should be stored in a scale metainformation.

## Where Does Metainformation Live?

It is important that you know how metainformation is stored in order to fully understand how to use it. As opposed to the problems, which are all given in one global list (see the [complex problems list](https://raw.githubusercontent.com/MathPeople/MathPeople.github.io/master/quals/complex/problemsList.txt)), metainformation is <em>not</em> globally registered. Instead, metainformation is stored inside the problem files of those problems which use that metainformation and is absent from those problems which do not use it.

Metainformation is read from the problem files and the GUI options are populated into the editor upon loading a qual -- this is one reason why you should load a qual before working on the problems for that qual. If you want to add new metainformation, there are tools in the metainformation section for that. These additions persist only if you use them in a problem in your qual. Doing so makes them automatically load in when the qual is loaded. This means don't spend a lot of time creating a lot of options for metainformation and then close the browser before using the options -- they will be lost if they are not used in a problem somewhere and saved in the problems files.

There are no tools for erasing metainformation because there don't need to be erased in order to disappear. Any metainformation which is not in use will not be saved. If you remove all references to a certain metainformation option or type and want the associated GUI element to disappear, save your work and reload the page. It will not be found so the editor won't make a GUI option for it.

## Renaming Metainformation

There are two types of metainformation renaming: hard and soft. A hard renaming is what you would probably think of when you think of renaming. Hard means it goes through each problem and modifies the corresponding tags to the new name. Enter `oldMetaName newMetaName` to rename a metainformation type or `metaName oldOption newOption` to rename a single option.

Soft renaming is different. It doesn't actually change any of the problem files, it just changes how the metainformation is displayed. Instead of saying directly what soft renaming does, let's see why it's here. When studying for a qual, many students find it valuable to know which instructor wrote which problems. We, being qual prep seminar instructors, want to accomodate their desire to know this information. However, this site is public and it doesn't feel right to just post the names of the instructors directly onto the website. We get around this by giving each instructor an id and then telling our students which id corresponds to which instructor. That way, instead of saying that this problem was given by Dr. Ian Malcolm, renowned chaos theorist and proponent of fundamental biological understanding, we instead say it was given by instructor `a` and tell our students that instructor `a` is Dr. Ian Malcolm.

This works well enough, but it is annoying to have to keep that list around every time you want to check who the instructor is. After all, we are cramming as much information about the qual as we can into our heads and we don't need to waste precious brain space memorizing which instructor has which id. This is what a soft rename is. If we soft rename instructor `a` to something more useful, like `Dr. Ian Malcolm`, then that name is stored in browser local storage and is displayed alongside `a` in the `instructors` metainformation box.

Being stored in local storage, this soft rename persists as long as we don't clear browser memory. That way we don't have to keep remembering who is who. Our browser just tells us. We only have to enter it the first time we use the site, or at least the first time on a fresh browser; we do have to enter it again with each new device we use.

To actually do a soft rename, just enter `metaName optionName custom name`. Anything after the space following `optionName` is inserted as the soft rename (this does not need to follow nodeName sytax). These soft renames are stored by qual, so you will have to import the qual in the editor before you can do the rename (not necessary if the rename is done from the qual's page, where the appropriate qual is automatically imported, as opposed to the editor). Soft renames across the various quals won't interfere with each other but they are shared between the editor and the qual page.

# View All Problems at Once

Metainformation is useful because it is how we organize our problems. This editor lets you see that live in the list view section. The list here shows every problem loaded along with all assigned metainformation on each problem.

## Searching

Apart from just seeing all the metainformation at once, there is also a search feature. This is the same one that is offered on the qual sites. See the [XPath](https://github.com/MathPeople/MathPeople.github.io/wiki/XPath) wiki for an introduction on how to structure the searches. Enter an XPath to search and the list will show you which problems match and which do not.

## Controlling List View

The list is sorted first by match to the search XPath and then alphabetically by problem id. The editor does not currently offer control over this ordering, but it does offer control over which columns are displayed. Initially there is one column for each metainformation class discovered in the problems files.

If this gives an overwhelmingly wide table, you can choose to hide some columns should you so desire. Enter the title of the column into the toggle input and the editor will toggle whether that column is shown or hidden.

If you hide a column and later decide to show it, but you don't remember exactly what it was called, you can always see the whole list of metainformation tags and values used in the metainformation section.