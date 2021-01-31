# UCRQualPrep
MathPeople is a group of mathematicians using GitHub to do some math. This site was designed for hosting qual prep seminars, but should anyone of us come up with an idea for another project for sharing math on the world wide web this site can house it.

# Qual Prep Seminar Sites

This site offers infrastructure designed specifically for qual prep seminars, which are like classes except they are exclusively review-based, offering little to no new material. The tone in this wiki entry is that you the reader are someone running a qual prep seminar, just FYI, though of course everyone is welcome to keep reading.

Studying for a qualifying exam consists of (after the material in the courses is ingested, of course) primarily doing problem after problem until all the tricks for all the problems stick and you can answer whatever the test throws at you. Hence this site is designed for taking a large list of problems and presenting them in a way which a student can study from.

Historically, most qual prep seminar leaders have compiled long lists of problems (and solutions), and maybe even organized them in particular ways. We are certainly not trying to change that; this site is designed so that the seminar host can add their list of problems as painlessly as possible to the repositories stored on this site. It is also easy enough for a student to write their own question, or to write a solution to a problem left unanswered by the host, all with the goal of adding as many problems to the repository as possible.

Why would you care to put the effort in converting your problems into the format used by this website? Good question. The primary answer is that this site can take a problems repository and do things with it using the infrastructure here, giving you power to do things with your problems without requiring you to build the tools to do these things. What infrastructure? What things are available? Let's see.

## Searching

One such piece of infrastructure is searching through problems. The problems repositories will end up being quite large, overwhelming to look at, so searching and sifting is a necessity. Without getting into the details of it yet, each problem is saved in an XML file (XML = data language designed for happy metadata management) and includes optional metainformation such as which topics are involved, how likely the question is to come up / how often it has been asked, how long the intended solution is, etc. A student can query the problems repository based on the assigned metainformation and obtain a specific list of problems to look at.

For example, a real analysis student can request all problems which have been flagged as involving the Fubini-Tonelli theorem, or an algebra student can ask for all problems from the finite fields section. The searching is done by using the querying language XPath on the metainformation of the problems, giving the student a whole lot of control over specificity of searches. It is in fact way more control than anyone would ever need, not that that's a bad thing.

Raw searching requires learning XPath which, while not that hard, is still learning another computer language. For those of us who want to search without learning XPath, the site can offer some GUI searching tools which are intuitive to use and which still give lots of searching power to the end user / student.

## Practice Test Generation

Another (and quite major) application offered by this site is practice test generation. This feature is essentially an extension of the search feature, but the searching is all done at the stage of setting up the test configuration (done by the seminar leader). An end user will simply click a button which invokes a configuration written by the seminar leader (or an ambitious student if they so desire), and they will have a practice test with the specified number and specified types of question, chosen randomly from the repository in a way to be consistent with the test configuration.

Some examples of test configuration options are like the classic choose-3-from-4 from each section A/B/C of the series. Alternatively (or additionally) a practice test can be made to guarantee a certain type of question (where we have as much control over what "certain type" is as we do over searching), or to specifically exclude a type of question which is not really test-viable. The power available in the search feature comes in handy when designing tests, and they can be as specific as the author wants while still being randomly generated so that students can keep practicing with new practice tests to their heart's desire (or brain's capacity).

# More Information

Hopefully your interest in using this site for your qual prep seminar has been sufficiently piqued. The primary motivation in using this site is that all the tools are already built, you as the qual prep instructor just have to add your problems to the repository and learn how to make practice test templates. I even promise that writing the problems is fairly easy with little learning curve (no such promise for the practice tests, sorry, but it's still not that bad). If you are not an instructor but are a student then your job is even easier; you just have to navigate to the site and use it. If we developers did our job right it should be easy for you students to use.

More information about how everything works here can be found in the entries below:

- [Power of the Browser](https://github.com/MathPeople/MathPeople.github.io/wiki/Power-of-the-Browser): A little blurb about what the browser can and cannot do in relation to this project
- [Making the Problems](https://github.com/MathPeople/MathPeople.github.io/wiki/Making-the-Problems): How to use the TeX editor to make and edit problems
- [Saving the Problems](https://github.com/MathPeople/MathPeople.github.io/wiki/Saving-the-Problems): How to save the problems files you write using the TeX editor
- [File Format](https://github.com/MathPeople/MathPeople.github.io/wiki/File-Format): Specification of the format used by the problems files
- [XPath](https://github.com/MathPeople/MathPeople.github.io/wiki/XPath): How searching works
- [Test Generator](https://github.com/MathPeople/MathPeople.github.io/wiki/Test-Generator): How to configure the test generator for making practice tests
- [New Qual](https://github.com/MathPeople/MathPeople.github.io/wiki/New-Qual): How to create a spot for a new qual, including setting up the problems repository, making your own site, and linking to it from the home page
- [GitHub](https://github.com/MathPeople/MathPeople.github.io/wiki/GitHub): How this site gets shared and put online