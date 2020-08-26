# Assertions 
`ami assert` emulates Assertions in Java and JUnit tests, and acts as a mechanism to debug the results of operations independently of procedural code or operating system. 

## warning
Still under active development

## background
A typical unit test runs a command and we test the expected behaviour or results. Java Example:
```
File projectDir = new File("${user.home}", "ami/");     // directory with PDFs
AMI.execute("ami --p " + projectDir + " makeproject --rawfiletypes pdf";
Assert.assertEquals("files in directory ", 33, projectDir.listFiles().size());
```
will test that the new directory has the right number of files. This tests the correctness of the code and also acts as a `regression test` to make sure that new enhancements don't introduce bugs. In `ami3` this could be:
```
ami -t my/project/PMC3211491 assert --message files_in_directory expected=33 --type=dir --count --expected=16
```
i.e 
* analyze CTree `PMC3211491` in `my/project` as a directory
* `--count` the number of files.
* compare with the `--expected` value
* throw an error if no corre 