The test generator is a major feature of this website. A test author makes a test configuration file (an XML file) which designs a type of test. The test generator then takes that configuration and generates random tests by choosing from the problems repository problems which match the configuration requirements. This wiki is about how the configuration files are structured and used. You may want to see the [XPath](https://github.com/MathPeople/MathPeople.github.io/wiki/XPath) wiki for an introduction on using XPath to organize/select problems based on their metainformation.

Note that tests only ask questions which have answers, so the test generator will only pull from problems which have solutions (at the problem file level). This does not mean that a solution needs to be written, only that the problem needs to have beeen saved in pair mode and not solo act mode. Solo act mode does not include a place for a solution so these files will be ignored by the test generator. In a (pair mode) problem the spot for a solution can be empty or not and the test generator won't care.

On a related note, it probably goes without saying but the test generator will not show the solution of any problem when typesetting the practice test it generates. It only displays the question part of the problem, withholding the metainformation and solution.

Also the test generator will not duplicate a problem. This baseline duplication avoidance algorithm is on id only, though; we will see later how to group problems together to allow for more sophisticated duplication avoidance.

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

Tests are often split into sections, each with some number of questions. We address this by making each child of the root node represent a section. Naming follows the same convention as naming the configuration (the root node), but we don't need to declare which qual on each section.

Each section has some number of questions which we fix in the configuration. This is done by setting the `numQuestions` attribute on the section node. We can optionally require a smaller amount than what is offered, commonly done on tests. We set this with the `numDoQuestions` attribute. For example, the configuration for a real analysis test with 4-choose-3 questions from each part of the sequence, along with 2 required undergraduate level questions, could start by looking like
```
<classicQual displayName="Classic Practice Qual" qual="real">
    <Undergrad numQuestions="2"/>
    <partA displayName="Part A" numQuestions="4" numDoQuestions="3"/>
    <partB displayName="Part B" numQuestions="4" numDoQuestions="3"/>
    <partC displayName="Part C" numQuestions="4" numDoQuestions="3"/>
</classicQual>
```

If, for some reason, you would like a section to be unnamed in the generated test then add the attribute `noName=""` to the section. It will be treated the same way as a named section by the generator, but the display will be different. Named sections get section titles and, if `numDoQuestions` is present, instructions on how many questions are required. Unnamed sections render as just the questions, hiding the sectional structure from the test taker. This hiding feature offers one pathway to ensuring that a certain topic gets covered without telling the test taker that a certain topic is being singled out, for example.

## Simple Problem Filter

The easiest way to populate a section with problems is to add a simple problem filter. This step consists of declaring an XPath expression to filter the problems, then picking the problems randomly from what is left. The syntax for these filters looks like
```
<classicQual displayName="Classic Practice Qual" qual="real">
    <Undergrad numQuestions="2">
        <filter xpath="//part/undergrad"/>
    </Undergrad>
    <partA displayName="Part A" numQuestions="4" numDoQuestions="3">
        <filter xpath="//part/a"/>
    </partA>
    <partB displayName="Part B" numQuestions="4" numDoQuestions="3">
        <filter xpath="//part/b"/>
    </partB>
    <partC displayName="Part C" numQuestions="4" numDoQuestions="3">
        <filter xpath="//part/c"/>
    </partC>
</classicQual>
```