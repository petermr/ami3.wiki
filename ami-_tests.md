# AMI tests

AMI has several thousand `Junit` tests. Many are true unit tests (e.g. in `euclid`), others are Test-Driven-Development, others are Regression Tests, and some are educational. Because much of `ami`'s input and output is complex and unpredictable a significant fraction is fragile and tends to break over time. PMR is now gradually trying to weed out obsolete tests and tests which are hard to maintain. I am gradually building testing tools to compare outputs with expected content.

## AMI module design

The bulk of new Tests is aimed at supporting `ami` and `amidict` commands; one class per AMITool command and so one Test class per command. (This is independent of the many legacy tests such as `euclid`, `pdf2svg2`, `svg` etc. which may be necessary when the higher level tests break.)  

Ideally each `ami` Tool module will have a test of the form `<class>Test`. These tests are now inherited in the hierarchy:
```
AbstractAMITest
   ... AMIFooTest
   ... AMIBarTest
and 
   ... AbstractAMIDictTest
       ... AMIPlughTest
       ... AMIBazTest
```
The hierarchy means that test-helper code (e.g. to name and interrogate content) can be inherited for each test. (There may be a time when we refactor this to new classes).

## helper tools

### CMineTestFixtures

`org.contentmine.cproject.util.CMineTestFixtures` contains utilities:

#### public static boolean cleanAndCopyDir(File sourceDir, File targetDir)
pre-deletes `targetDir` and copies a directory (usually from `src/test/resources/` ) into it.

#### public static ProjectSnippetsTree createProjectSnippetsTree(File testFile, String snippetsName) 
Creates snippets tree. Maybe obsolete.




