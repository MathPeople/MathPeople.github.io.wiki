The test generator is a major feature of this website. A test author makes a test configuration file (an XML file) which designs a type of test. The test generator then takes that configuration and generates random tests by choosing from the problems repository problems which match the configuration requirements. This wiki is about how the configuration files are structured and used. You may want to see the [XPath](https://github.com/MathPeople/MathPeople.github.io/wiki/XPath) wiki for an introduction on using XPath to organize/select problems based on their metainformation.

Note that tests only ask questions which have answers, so the test generator will only pull from problems which have solutions (at the problem file level). This does not mean that a solution needs to be written, only that the problem needs to have beeen saved in pair mode and not solo act mode. Solo act mode does not include a place for a solution so these files will be ignored by the test generator. In a (pair mode) problem the spot for a solution can be empty or not and the test generator won't care.

On a related note, it probably goes without saying but the test generator will not show the solution of any problem when typesetting the practice test it generates. It only displays the question part of the problem, withholding the metainformation and solution.

Also the test generator will not duplicate a problem. This baseline duplication avoidance algorithm is on id only, though; we will see later how to group problems together to allow for more sophisticated duplication avoidance.

With all the power available in making test configuration files, it is not guaranteed that a test will be possible to match all the requirements. If the generator cannot make a test to satisfy your configuration, it will try warning you what went wrong. If it can't find anything obviously wrong (like a typo) and still fails, it will try again a few times. If after failing multiple times in a row, the generator will just print out that it can't comply and you won't get a practice test.

# Test Configurations

Test configurations are XML files, described in this wiki, which live in the problems repository `practiceTests` folder. You can write a configuration using the [problems editor](https://mathpeople.github.io/content/tex.html), itself described in the [Making the Problems](https://github.com/MathPeople/MathPeople.github.io/wiki/Making-the-Problems) wiki.

For now you have to just write the configuration files by hand -- there is no GUI to help out. The editor is the best place to write these configuration files because it tells you if there is a compilation error and it lets you see examples of tests generated using the new configuration file. Also the editor makes it easy to save everything in the right spot in the problems repository.

Configurations which are properly stored in the problems repository will be offered as practice tests to those on the qual site.

# Components of a Configuration File

Now we see what goes into any particular configuration file.

## Test Globals

First and foremost, each test configuration must have a name. This is a name of the configuration, not a name of the test, so something like `Week 1 Practice Test` is not as useful as `Just Part C Material`. When we write a configuration, we don't know when the student will use this configuration to generate tests. We do, however, know what material will be offered on it because that is the purpose of a configuration.

The test configuration name must be valid nodeName syntax as it is given as the root element of the test configuration file. An optional display name can be given as the value of the `displayName` attribute on the root node. For example a practice test configuration named `Just Part C Material` would start with the XML file
```
<justPartCMaterial displayName="Just Part C Material"/>
```

Although it may be possible to infer which problems repository to pull from based on where the configuration is being implemented, we require that the configuration state which problems it pulls from. This is done through the `qual` attribute on the root, so our configuration now looks like
```
<justPartCMaterial displayName="Just Part C Material" qual="complex"/>
```
## Sections

Tests are often split into sections, each with some number of questions. Moreover, we may want to use sections to organize the types of problems we want on our tests. We do this with the `section` element. Sections are either visible or not. The distinction is whether the `displayName` attribute is set or not. If it is, then the section is typeset as having the title given in the attribute. If not, it is just a list of questions. Hidden sections are for configuration purposes to make sure the test is a good one; they are hidden because we don't want to show on the test how the questions were chosen.

Each section has some number of questions which we fix in the configuration. This is done by setting the `numQuestions` attribute on the section node. We can optionally require a smaller amount than what is offered, commonly done on tests. We set this with the `numDoQuestions` attribute. For example, the configuration for a real analysis test with 4-choose-3 questions from each part of the sequence, along with 2 required undergraduate level questions, could start by looking like
```
<classicQual displayName="Classic Practice Qual" qual="real">
    <section displayName="Undergrad" numQuestions="2"/>
    <section displayName="Part A" numQuestions="4" numDoQuestions="3"/>
    <section displayName="Part B" numQuestions="4" numDoQuestions="3"/>
    <section displayName="Part C" numQuestions="4" numDoQuestions="3"/>
</classicQual>
```

A `section` element which is the child of another `section` element is called a subsection. Subsections are how we organize what we want to be given on the test. An example of a more specific configuration is below (the nodes with `<!-- ... -->` are comments):

```
<classicQual displayName="Classic Practice Qual" qual="real">
    <section displayName="Undergrad" numQuestions="2">
        <section numQuestions="1">
            <!-- continuous function stuff -->
        </section>
    </section>
    <section displayName="Part A" numQuestions="4" numDoQuestions="3">
        <section numQuestions="2">
            <!-- measure theory stuff -->
        </section>
    </section>
    <section displayName="Part B" numQuestions="4" numDoQuestions="3">
        <section numQuestions="1">
            <!-- Radon Nikodym stuff -->
        </section>
    </section>
    <section displayName="Part C" numQuestions="4" numDoQuestions="3">
        <section numQuestions="1">
            <!-- using Fourier transform for explicit evaluation of a series -->
        </section>
    </section>
</classicQual>
```

Although we haven't given any directions for how to pick questions yet, hopefully the test format is starting to come into view. Presumably the test would look something like
```
Classic Practice Qual

- Undergrad
Do all of the questions below.
1) (some question about continuous functions)
2) (some undergrad level question)

- Part A
Do 3 of the questions below.
3) (some measure theory question)
4) (some measure theory question)
5) (some part a question)
6) (some part a question)
⋮
```
## Problem Filters

The way to populate a section with problems is to add a problem filter. This step consists of declaring an XPath expression to filter the problems, then picking the problems randomly from what is left. We do this by adding a `filter` element into a section and giving the `filter` element an `xpath` attribute. Continuing our example from above, it becomes
```
<classicQual displayName="Classic Practice Qual" qual="real">
    <section displayName="Undergrad" numQuestions="2">
        <section numQuestions="1">
            <filter xpath="//problem[part/undergrad and topics/continuousFunctions]"/>
        </section>
        <filter xpath="//problem[part/undergrad and not(topics/continuousFunctions)]"/>
    </section>
    <section displayName="Part A" numQuestions="4" numDoQuestions="3">
        <section displayName="measure theory stuff" numQuestions="2" numDoQuestions="1">
            <filter xpath="//problem[part/A and topics/measureTheory]"/>
        </section>
        <filter xpath="//problem[part/A and not(topics/measureTheory)]"/>
    </section>
    <section displayName="Part B" numQuestions="4" numDoQuestions="3">
        <section displayName="Radon Nikodym" numQuestions="1">
            <filter xpath="//problem[part/B and topics/RadonNikodym]"/>
        </section>
        <filter xpath="//problem[part/B and not(topics/RadonNikodym)]"/>
    </section>
    <section displayName="Part C" numQuestions="4" numDoQuestions="3">
        <section displayName="using Fourier transform for explicit evaluation of a series" numQuestions="1">
            <filter xpath="//problem[part/C and topics/explicitFourier]"/>
        </section>
        <filter xpath="//problems[part/C and not(topics/explicitFourier)]"/>
    </section>
</classicQual>
```

If a section doesn't have a filter element, the test generator inserts the node `<filter xpath="*"/>` to the section before continuing to process it. That is, the default is to pull from all problems.

## Randomizing Problem Order

If we are utilizing unnamed subsections to require certain types of problems in our sections, we may want to further obscure that fact by randomizing the problems in a section. In the example above, the first two problems of the part a section will always be about measure theory, so a student can spot that a question is about measure theory based solely on the location of the question as one of the first two in the part a section. We can address this by randomizing the problem order.

Simply add the tag `<shuffle/>` to do this. When such a tag is discovered, the test generator will generate the test first in the order given in the configuration. As it does the typesetting, any section which has a `<shuffle/>` tag will be processed to randomize the order of questions in that section before the final typesetting. Our example becomes
```
<classicQual displayName="Classic Practice Qual" qual="real">
    <section displayName="Undergrad" numQuestions="2">
        <section numQuestions="1">
            <filter xpath="//problem[part/undergrad and topics/continuousFunctions]"/>
        </section>
        <filter xpath="//problem[part/undergrad and not(topics/continuousFunctions)]"/>
        <shuffle/>
    </section>
    <section displayName="Part A" numQuestions="4" numDoQuestions="3">
        <section displayName="measure theory stuff" numQuestions="2" numDoQuestions="1">
            <filter xpath="//problem[part/A and topics/measureTheory]"/>
        </section>
        <filter xpath="//problem[part/A and not(topics/measureTheory)]"/>
        <shuffle/>
    </section>
    <section displayName="Part B" numQuestions="4" numDoQuestions="3">
        <section displayName="Radon Nikodym" numQuestions="1">
            <filter xpath="//problem[part/B and topics/RadonNikodym]"/>
        </section>
        <filter xpath="//problem[part/B and not(topics/RadonNikodym)]"/>
        <shuffle/>
    </section>
    <section displayName="Part C" numQuestions="4" numDoQuestions="3">
        <section displayName="using Fourier transform for explicit evaluation of a series" numQuestions="1">
            <filter xpath="//problem[part/C and topics/explicitFourier]"/>
        </section>
        <filter xpath="//problems[part/C and not(topics/explicitFourier)]"/>
        <shuffle/>
    </section>
</classicQual>
```

It may still be obvious to a student that every test generated by this configuration has two measure theory questions in the part a section, but at least now they won't be able to tell which two it is based solely on position of the questions.

## Weighting

We have seen how to ensure that a certain type of question is covered, but that is still a fairly rigid treatment. What if there is a topic which we want to be a particularly common occurrence in the tests but which we don't want to require to be on every single test generated by a template? We can do this with a weighting process.

### Weighting Problems

Weighting problems is something done inside a section. Whereas before we had only one filter per section, we can now add more filters and weight them with the `weight` attribute, like so:
```
<section numProblems="2">
    <filter xpath="type 1 problems" weight="2"/>
    <filter xpath="type 2 problems" weight="0.6"/>
</section>
```

In fact, when the test generator encounters any filter it ensures that a weight is given, defaulting to the value 1 if it was not declared in the file. It then performs a weighted random choice for each problem chosen in that section, so in the example above the type 1 problems would be chosen 77% (2/2.6) of the time and type 2 problems would be chosen 23% (0.6/2.6) of the time. This allows for a little variability in the problems chosen while still giving us control over what is put on the test.

Depending on what types 1 and 2 mean, there may be some overlap in the two filters. What happens then? The specific algorithm is that all type 1 problems are gathered, each is given a weight of 2, and those are thrown into the weight pool. Then all type 2 problems are gathered, each is given a weight of 0.6, and those are thrown into the same weight pool. Duplicates are allowed. Once the pool is completed, a problem is chosen according to probabilities dictated by weights.

We can even use scale metainformation in our filter weights. The syntax is inspired by XPath's attribute selector. If our problems repository is using a scale metainformation called `difficulty` and we want to ensure that a difficult problem is chosen, one way to do this would be to use the filter
```
<filter xpath="//difficulty[@scale>5]"/>
```

This would gather all problems with a `difficulty` larger than 5 and then choose one at random. We can make this more flexible by instead weighting each problem based on its difficulty value and then choosing from that, so something like
```
<filter xpath="*" weight="@difficulty"/>
```

This one first collects all problems and then uses the difficulty as a weight to select from that list. Any problems which are not given a difficulty will be treated as having the value 0, the default scale value. Another usage of attribute-dependent weights could be
```
<filter xpath="//problem[part/A and topics/measureTheory]" weight="10-@difficulty"/>
<filter xpath="//problem[part/A]" weight="5"/>
```

This one chooses part a problems with mostly equal probability, but it favors measure theory questions. Moreover it favors easy measure theory questions more than it favors hard measure theory questions. If we happen to have a really hard question, one which has been given a difficulty of more than 10, then the weight is cutoff at 0 and that problem is given no advantage for being a measure theory question. It is still possible to choose that problem, but only through the second set where it is treated equally along with the rest of the part a problems.

### Weighting Subsections

Weighting subsections is similar to weighting problems; an example of a weighted subsection is
```
<section displayName="Part A" numQuestions="4" numDoQuestions="3">
    <section numQuestions="2" weight="2">
        <filter xpath="//problems[part/A and topics/measureTheory]"/>
    </section>
    <section numQuestions="2" weight="1">
        <filter xpath="//problems[part/A and topics/measureTheory]"/>
        <filter xpath="//problems[part/A and topics/measureTheory and topics/σAlgebras]"/>
    </section>
    <filter xpath="//problems[part/A and not(topics/measureTheory)]"/>
</section>
```

This configuration favors σ-algebra questions more than a configuration which just chooses from all measure theory questions, but it does not force σ-algebras into every test it generates. The exact behavior is a compound probability effect: 1/3 of the time there will be a 50% motivation for specifically choosing σ-algebra questions in the part a section.

If a section does not have a declared weight, that means the section is required in this test. If a section has a weight, that means it is part of a weight group of sections where a weighted choice process is used to choose which member of the group ends up on the test. Weight groups of sections are given as sequences of subsections, declared one after another in some bigger section, and each of which has a `weight` attribute. Each member of the group has to have the same values for `numQuestions` and `numDoQuestions` (or `numDoQuestions` must be absent from each member). An example of a compound section including weighted sections is
```
<section displayName="Alternate Paths" numQuestions="4">
    <section displayName="required question 1" numQuestions="1"/>
    <section displayName="path 1" numQuestions="2" weight="2"/>
    <section displayName="path 2" numQuestions="2" weight="3"/>
    <section displayName="required question 2" numQuestions="1"/>
</section>
```

This test has a section called `Aleternate Paths` which will start with a required question 1 and end with a required question 2, but the middle two questions will be chosen along one of the paths represented by the configurations inside the path 1 or path 2 subsections. Which path is chosen is a weighted choice, with path 1 getting selected 40% of the time and path 2 60%.

## Grouping Problems to Avoid Duplicates

What with all the control we have over choosing specific types of problems, and the fact that most problems repositories will have at least a few questions with different ids but similar concepts, how do we make sure that our tests are not too repetitive? The grouping tool is useful  here.

A group is a collection of problems which will be treated as one in the duplicate removal stage. Specifically, if the test generator chooses any member of the group then it will remove all members from future consideration. Groups are global to the test and hence are declared under the root node, and they are declared with a single XPath selecting members of the group. An example would be
```
<rootNode>
    <section>...</section>
        ⋮
    <section>...</section>
    <group>
        <filter xpath="one group of problems which are very similar to each other"/>
    </group>
    <group>
        <filter xpath="another group of problems which are very similar to each other"/>
    </group>
</rootNode>
```

One way to utilize groups easily is to add a radio metainformation called `group`, with default value `none`. Then the xpath for each group filter could simply be `//problem[group/whichGroup]`, with one for each group. Of course you can use any organizational scheme you want, this is not the only one which works.

Groups also have a flexibility feature, we could consider it an advanced-use feature, which we describe now. A group is compiled by collecting all matching problems and then marking them as being in the same group, following a process similar to that of how sections select problems to display. The only differences are that duplicates are not removed in group selections and weights for each `filter` element are essentially treated as infinite, meaning each filter contributes all matching problems instead of just one at a time. The section weights process is identical for groups and sections, however, so it is possible to make groups choose with some variability.

For example, suppose that for 40% of the tests using our template we want to absolutely ensure that we do not ask two or more questions involving the argument principle. This type of request may seem strange but it gives us more power to control the randomization process. To accomplish it, we include the group
```
<group>
    <section weight="2">
        <filter xpath="//topics/argumentPrinciple"/>
    </section>
    <section weight="3">
        <filter xpath=""/>
    </section>
</group>
```

On 40% of the tests generated with this configuration the first section will be used, collecting all problems marked with the argument principle topic into a group together. In these tests, if an argument principle problem is chosen then all the rest of the argument principle questions will be made unavailable. On the remaining 60% of the tests the second section will be chosen, which is an empty group and so has no effect on the test. Thus we have argument principle grouping but only 40% of the time.