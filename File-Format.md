# File Format

This wiki entry is for those of you who wish to understand or change something about the problem file format. First off, the problem file is an XML file, almost (there is a technical requirement about declaring text encoding which we are ignoring and will continue to ignore). That means it is essentially a tree of nodes which have names and attributes. In the file, each node has an opening and closing tag. The nodes between these are the descendants. An example XML file is below, representing a family tree.

```
<rootNode>
    <grandparent>
        <aunt>
            <cousin1/>
            <cousin2/>
        </aunt>
        <parent>
            <olderSibling/>
            <me>
                <child/>
            </me>
            <youngerSibling>
                <nephew/>
            </youngerSibling>
        </parent>
        <uncle/>
    </grandparent>
</rootNode>
```
Every XML file must have a root. An element can either have children (the two-tag elements like `<aunt>...</aunt>` have children which are listed between the two tags) or not have children (those are the self-closing one-tag elements like `<uncle/>`). Elements can also have attributes, which look like `<parent name="Chris" birthYear="1958"> ... </parent>` or `<child name="Gater" birthYear="2025"/>`.

The reason XML is so great as an information storage medium is that it is designed for easy addition of information. Reading an XML file consists of searching for particular elements, so the presence of extra elements does not interfere. Thus we can retroactively add structure to a file format without changing the existing files by declaring what a default behavior is when something is not found, hence we love XML for saving our problems.

# The Plain Problem File

The simplest problem file is pretty empty.

```
<blankProblem/>
```

When the reader opens this file, it will not find any of the nodes it is expecting to find (except the root). The root is the id of the problem, and then all the metainformation is interpreted to be the default values while the problem and solution TeXs are both interpreted to be blank lines. This is not really a problem someone would study, but it does successfully compile.

# A Pure Question-Answer Problem File

This example has no metainformation, just a question about arithmetic:

```
<arithmeticQuestion>
    <problem tex="What is $1+1$?"/>
    <solution tex="By definition of 2,&#xA;\[1+1=2.\]"/>
</arithmeticQuestion>
```
If you are wondering what the `&#xa;` is, and if you guessed it is related to a line break, then you are right.

This is the structure used by this site, although at this point the file reader actually isn't too strict about node structure. The editor can tell the problem's id because that is the nodeName of the root node. To find the problem it searches for a node with nodeName `problem` and then reads the `tex` attribute for the tex of the problem. The process is similar for the solution. This file would compile just as well:

```
<arithmeticQuestion>
    <solution tex="By definition of 2,&#xA;\[1+1=2.\]"/>
    <problem tex="What is $1+1$?"/>
</arithmeticQuestion>
```

Note that because of this name-based (as opposed to position-based) searching process, you shouldn't name a problem `problem` or `solution`. That would cause interference with the expected structure and will cause unexpected behavior.

If we were maniacal we could save our problem like this and the compiler would still find the problem id, the problem tex, and the solution tex:
```
<arithmeticQuestion>
    <node answer="no">Does this throw off the compiler?</node>
    <howAboutThis question="true" punctuation="?">
        <problem tex="What is $1+1$?"/>
    </howAboutThis>
    <juke/>
    <juke/>
    <tryingToHideSolution>
        <fakeSolution tex="a fake solution"/>
        <realSolution>another fake solution</realSolution>
        <imaginarySolution>
            <solution tex="By definition of 2,&#xA;\[1+1=2.\]"/>
        </imaginarySolution>
    </tryingToHideSolution>
</arithmeticQuestion>
```

# Metainformation

Metainformation is stored by location, so the structure is more rigid than that of the problem and solution. We use the following convention for metainformation: Any direct child of the problem node is a type of metainformation. Any child of that node is a value for that piece of metainformation. Scale metainformation is different, saving the numerical value as the `scale` attribute on the (childless) metainformation type tag itself.

There is no global list of metainformation like the `problemsList.txt` list of all problems. Instead, when a list of problems is loaded each problem is scanned for metainformation. The file reader keeps track of all encountered metainformation and generates the metainformation sections based on what it found. In that sense metainformation describes itself.

This problem file has some metainformation in it:

```
<arithmeticQuestion>
    <problem tex="What is $1+1$?">
        <topics>
            <addition/>
            <naturalNumbers/>
            <definitionOf2/>
        </topics>
        <solutionCompleteness radio="none">
            <full/>
        </solutionCompleteness>
        <difficulty scale="1"/>
    </problem>
    <solution tex="By definition of 2,&#xA;\[1+1=2.\]"/>
</arithmeticQuestion>
```

This file declares that `arithmeticQuestion` has three `topics` (`addition`, `naturalNumbers`, and `definitionOf2`), that its `solutionCompleteness` is `full`, and that it has a `difficulty` of 1. Any other metainformation which is asked from this file will not be found, so will be treated as having the default.

For example, if we search this file for the metainformation `instructors`, we will consider that by default no instructors were selected. If we have a radio metainformation `whenAsked` which is supposed to store on which test this question was asked and has intended possible values like `qual2015` or `midtermWinter2017`, we had better have declared the default value to `noTest` so that this file will be interpreted as having been asked on test `noTest`.