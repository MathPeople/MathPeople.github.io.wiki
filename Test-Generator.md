The test generator is a major feature of this website. A test author makes a test configuration file (an XML file) which designs a type of test. The test generator then takes that configuration and generates random tests by choosing from the problems repository problems which match the configuration requirements. This wiki is about how the configuration files are structured and used. You may want to see the [XPath](https://github.com/MathPeople/MathPeople.github.io/wiki/XPath) wiki for an introduction on using XPath to organize/select problems based on their metainformation.

The test generator will not show the solution of any problem when typesetting the practice test it generates. It only displays the question part of the problem, withholding the metainformation and solution. Also in this wiki we try to use "problem" to mean the problem as it exists in the repository and "question" to mean what is ultimately displayed in the finished practice test.

The test generator will not duplicate a question. This baseline duplication avoidance algorithm is on problem id only, though; we will see later how to do more sophisticated duplication avoidance.

With all the power available in making test configuration files, it is not guaranteed that a test will be possible to match all the requirements. If the generator cannot make a test to satisfy your configuration, it will try telling you what went wrong.

# Test Configurations

Test configurations are XML files, described in this wiki, which live in the problems repository `practiceTests` folder. You can write a configuration using the [problems editor](https://mathpeople.github.io/content/tex.html), itself described in the [Making the Problems](https://github.com/MathPeople/MathPeople.github.io/wiki/Making-the-Problems) wiki.

For now you have to just write the configuration files by hand -- there is no GUI to help out. The editor is the best place to write these configuration files because it tells you if there is a compilation error and it lets you see examples of tests generated using the new configuration file. Also the editor makes it easy to save everything in the right spot in the problems repository.

Configurations which are properly stored in the problems repository will be offered as practice tests to those on the qual site.

# Components of a Configuration File

Now we see what goes into any particular configuration file.

## Test Globals

First and foremost, each test configuration must have a name. This is a name of the configuration, not a name of the test, so something like `Week 1 Practice Test` is not as useful as `Just Part C Material`. When we write a configuration, we don't know when the student will use this configuration to generate tests. We do, however, know what material will be offered on it because that is the purpose of a configuration.

The test configuration name must be valid nodeName syntax as it is given as the root element of the test configuration file. An optional display name can be given as the value of the `displayName` attribute on the root node. For example a practice test configuration named `Classic Real Practice Qual` would start with the XML file
```
<classicQual displayName="Classic Real Practice Qual"/>
```

We will develop this example into a full-fledged configuration file through the course of this wiki.

Another global property of the test is which list of problems the test pulls from. The test generator is only loaded after the browser has set up an internal problems repository, and it is this one which the practice test generator uses. That means that test generators on the various qual pages pull from the corresponding qual repositories and the generator on the editor page pulls from the same problems the editor shows. Although you could use any configuration on any problems repository, it is unlikely to work unless the correct qual has been imported.

## Sections

Sections are the fundamental unit of a test configuration, providing the primary organizational tool. Sections are the recursive part of structure (sections can be nested). Ultimately questions will reside inside sections. Sections are declared with the `section` element.

Sections can optionally be named by assigning a value to the `displayName` attribute. A named section will typeset with the given name as well as any testing instructions collected from the generated questions, an example of which is the classic choose-3-from-4 situation (covered later). Unnamed sections are not visibly demarcated in the finished test. Unnamed sections are instead used to offer us control over what types of questions are chosen when we are configuring the test.

Here is the example test configuration with the named sections ready:
```
<classicQual displayName="Classic Real Practice Qual">
    <section displayName="Undergrad Section"/>
    <section displayName="Part A"/>
    <section displayName="Part B"/>
    <section displayName="Part C"/>
</classicQual>
```

## Questions

The way to put a question in the test is to put a `question` element in a section of the configuration. This step consists of declaring an XPath expression, declared as the `xpath` attribute, which the generator uses to pick a question. We can give our example configuration some questions like so:
```
<classicQual displayName="Classic Real Practice Qual">
    <section displayName="Undergrad">
        <question xpath="//problem[part/undergrad and topics/continuousFunctions]"/>
        <question xpath="//problem[part/undergrad and not(topics/continuousFunctions)]"/>
    </section>
    <section displayName="Part A">
        <question xpath="//problem[part/A and topics/measureTheory]"/>
        <question xpath="//problem[part/A and topics/measureTheory]"/>
        <question xpath="//problem[part/A]"/>
        <question xpath="//problem[part/A]"/>
    </section>
    <section displayName="Part B">
        <question xpath="//problem[part/B and topics/RadonNikodym]"/>
        <question xpath="//problem[part/B and not(topics/RadonNikodym)]"/>
        <question xpath="//problem[part/B and not(topics/RadonNikodym)]"/>
        <question xpath="//problem[part/B and not(topics/RadonNikodym)]"/>
    </section>
    <section displayName="Part C">
        <question xpath="//problem[part/C and topics/explicitFourier]"/>
        <question xpath="//problems[part/C and not(topics/explicitFourier)]"/>
        <question xpath="//problems[part/C and not(topics/explicitFourier)]"/>
        <question xpath="//problems[part/C and not(topics/explicitFourier)]"/>
    </section>
</classicQual>
```

Here the practice test really takes shape. We even have some control over what is asked. Our practice test is split into 4 sections and each one is guaranteed to have a question of a certain type (like how the part A section is forced to choose two measure theory questions).

## Randomizing Question Order

In the example above, the first two questions of the part A section will always be about measure theory, no matter how many practice tests are generated with this configuration. Therefore a student can spot that a question is about measure theory based solely on the location of the question as one of the first two in the part a section. This is a problem which we can address by randomizing the question order.

Simply add the tag `<shuffle/>` to do this. When such a tag is discovered, the test generator will generate the test first in the order given in the configuration. As it does the typesetting, any section which has a `<shuffle/>` tag will be processed to randomize the order of questions in that section before the final typesetting.

It may still be possible for a student to notice that every test generated by this configuration has two measure theory questions in the part A section, but at least now they won't be able to tell which two it is based solely on position of the questions within that section.

Shuffling is done after the questions have been chosen and after the unnamed subsections have been stripped away, so in the case where we have
```
<section displayName="Three Questions">
    <section>
        <question xpath="type 1"/>
        <question xpath="type 2"/>
    </section>
    <question xpath="type 3"/>
    <shuffle/>
<section>
```
the shuffling will affect all three questions of the `Three Questions` section. If instead we had
```
<section displayName="Three Questions">
    <section displayName="Question Pair">
        <question xpath="type 1"/>
        <question xpath="type 2"/>
    </section>
    <question xpath="type 3"/>
    <shuffle/>
<section>
```
then the only possible orders would be 1,2,3 or 3,1,2. The pair in the `Question Pair` section are shielded from the shuffle.

## Weighting

We have seen how to ensure that a certain type of question is covered, but that is still a fairly rigid treatment. What if there is a type of question which we want to be a particularly common occurrence in the tests but which we don't want to require to be on every single test generated by the configuration? We can do this with a weighting process.

### Weighting Questions

Weighting is done to a group of questions which we call a weight group. Specifically a weight group is a sequence of adjacent `question` tags which each has a `weight` attribute. The compiler performs a weighted random choice for each weight group of questions it encounters. Weight groups look like this:
```
<question xpath="type 1 problems" weight="2"/>
<question xpath="type 2 problems" weight="0.6"/>
```

In the example above the type 1 problem would be chosen 77% (2/2.6) of the time and type 2 problem would be chosen 23% (0.6/2.6) of the time. This allows for a little variability in the problems chosen while still giving us control over what is put on the test.

Depending on what types 1 and 2 mean, there may be some problems which match both types. What happens then? The specific algorithm is that all type 1 problems are gathered, each is given a weight of 2, and those are thrown into the weight group's pool. Then all type 2 problems are gathered, each is given a weight of 0.6, and those are thrown into the same pool. Duplicates are allowed. Once the pool is completed, a problem is chosen according to probabilities dictated by weights.

We can even use scale metainformation in our question weights. The syntax is inspired by XPath's attribute selector. If our problems repository is using a scale metainformation called `difficulty` and we want to ensure that a difficult problem is chosen, one way to do this would be to use the question
```
<question xpath="//difficulty[@scale>5]"/>
```

This would gather all problems with a `difficulty` larger than 5 and then choose one at random. We can make this more flexible by instead weighting each problem based on its difficulty value and then choosing from that, so something like
```
<question xpath="*" weight="@difficulty"/>
```

This one first collects all problems and then uses the difficulty as a weight to select from that list. Any problems which are not given a difficulty will be treated as having the value 0, the default scale value. Another usage of attribute-dependent weights could be
```
<question xpath="//problem[part/A and topics/measureTheory]" weight="10-@difficulty"/>
<question xpath="//problem[part/A]" weight="5"/>
```

This one chooses part A problems with mostly equal probability, but it favors measure theory questions. Moreover it favors easy measure theory questions more than it favors hard measure theory questions. If we happen to have a really hard measure theory problem, one which has been given a difficulty of more than 10, then the weight is cutoff at 0 and that problem is given no advantage for involving measure theory. It is still possible to choose that problem, but only through the second set where it is treated equally along with the rest of the part A problems.

There may potentially be conflicts with metainformation names and arithmetic operations. For example, it is possible to have a metainformation named `meta-name` which uses the same symbol as arithmetic subtraction. What happens in this case? In processing the `weight` attribute, the generator first runs through all known metainformation and replaces the appropriate substrings with the value of that piece of metainformation on the problem being considered. In this example, every occurrence of `@meta-name` in the `weight` attribute is replaced by the string `(#)` where `#` is the actual number of that metainformation on that problem. After all these replacements are done it evaluates the remaining expression and gets a number out of it which it assigns as the weight to the problem.

A side effect of this process is that unrecognized scale metainformation in a `weight` attribute will not be replaced by the default value of 0 but will instead throw a compilation error, because the corresponding string won't get replaced by a number and so can't be processed.

### Weighting Subsections

Weighting subsections is similar to weighting questions; an example of a weighted subsection is
```
<section displayName="Part A">
    <section weight="1">
        <question xpath="//problems[part/A and topics/measureTheory]"/>
        <question xpath="//problems[part/A and topics/measureTheory]"/>
    </section>
    <section weight="2">
        <question xpath="//problems[part/A and topics/measureTheory]"/>
        <question xpath="//problems[part/A and topics/measureTheory and topics/σAlgebras]"/>
    </section>
    <question xpath="//problems[part/A and not(topics/measureTheory)]"/>
</section>
```

This configuration favors σ-algebra questions more than a configuration which just chooses from all measure theory questions, but it does not force σ-algebras into every test it generates. The exact behavior is that 2/3 of the time it forces a σ-algebra question, while the remaining 1/3 of the time it chooses measure theory questions with equal distribution.

Subsection weights are constant; they don't have the metainformation-fetching feature that question weights do.

## Grouping Problems to Avoid Duplicates

What with all the control we have over choosing specific types of problems, and the fact that most problems repositories will have at least a few questions with different ids but similar concepts, how do we make sure that our tests are not too repetitive? The grouping tool is useful  here.

A group is a collection of problems which will be treated as one in the duplicate removal stage. Specifically, if the test generator chooses any member of the group then it will remove all members from future consideration.

How do we declare a group? We still use the `question` tag and its `xpath` attribute. Both sections and groups collect all problems which match the XPath, but where a section proceeds to pick one problem from that list, a group just keeps the whole list. An example of a group would be 
```
<rootNode>
    <section>...</section>
        ⋮
    <section>...</section>
    <group>
        <question xpath="one group of problems which are very similar to each other"/>
    </group>
    <group>
        <question xpath="another group of problems which are very similar to each other"/>
    </group>
</rootNode>
```

One way to utilize groups easily is to add a radio metainformation called `group`, with default value `none`. Then the xpath for each group selector could simply be `//problem[group/whichGroup]`, with one for each group. Of course you can use any organizational scheme you want, this is not the only one which works.

Groups also have a flexibility feature, we could consider it an advanced-use feature, which we describe now. Groups and sections are closely related and the section weighting algorithm actually works inside a group too. The algorithm is executed the exact same way, and this allows us to make groups which are recalculated each time the configuration is used to generate a practice test.

For example, suppose that we want 60% of the tests using our template to absolutely ensure that we do not ask two or more questions involving the fundamental theorem of calculus. This type of request may seem strange but it gives us more power to control the randomization process. To accomplish it, we include the group
```
<group>
    <section weight="3">
        <question xpath="//topics/FTC"/>
    </section>
    <section weight="2">
        <question xpath=""/>
    </section>
</group>
```

On 60% of the tests generated with this configuration the first section will be used, collecting all problems marked with the argument principle topic into a group together. In these tests, if an argument principle question is chosen then all the rest of the argument principle problems will be made unavailable to the rest of the test. On the remaining 40% of the tests the second section will be chosen, which leads to an empty group and so has no effect on the test. Thus we have FTC grouping but only 60% of the time.

## Excluding Problems from Consideration

In any given test configuration there will likely be problems which we do not want anywhere on the test. While it is possible to do this with proper XPath choices alone, it is annoying to have to explicitly tell each question to ignore the same batch of problems. We can extend the group feature to handle this situation more conveniently.

If we add the `force` attribute to our group node, like `<group force="">...</group>`, the generator will first compile the group to collect all the problems listed in it in the same way as regular groups. Instead of waiting for one of those problems to be chosen before removing them from the pool of available problems, however, the `force` attribute means remove the group's problems from the list of available problems before choosing any questions to put on the test.

For example, if we have a piece of metainformation called `testViability` and we use the value `bad` to mean it is a bad test question, we can respect that decision in our test configuration file by adding the group
```
<group force="">
    <question xpath="//testViability/bad"/>
</group>
```

Any test made from this configuration will not include a question which was marked as a bad test question.