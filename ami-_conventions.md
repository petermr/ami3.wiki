# ami conventions

## wildcards
Some AMI commands use wildcards, such as for filenames
See https://github.com/petermr/ami3/blob/master/src/main/java/org/contentmine/cproject/util/CMineGlobber.java

/** uses java NIO PathMatcher to glob files
 * 
 * [Note: when * would gives a false comment we use [star]
 *
 * 
 * Returns a PathMatcher that performs match operations on the String representation of Path objects by interpreting a 
 * given pattern. The syntaxAndPattern parameter identifies the syntax and the pattern and takes the form:

     syntax:pattern
     

where ':' stands for itself.

A FileSystem implementation supports the "glob" and "regex" syntaxes, and may support others. The value of the 
syntax component is compared **without regard to case.**

When the syntax is "glob" then the String representation of the path is matched using a limited pattern language 
that resembles regular expressions but with a simpler syntax. For example:

    *.java 	Matches a path that represents a file name ending in .java
    *.* 	Matches file names containing a dot
    *.{java,class} 	Matches file names ending with .java or .class
    foo.? 	Matches file names starting with foo. and a single character extension
    /home/[star]/[star] 	Matches /home/gus/data on UNIX platforms 
    /home/[star][star] 	Matches /home/gus and /home/gus/data on UNIX platforms
    C:\\* 	Matches C:\foo and C:\bar on the Windows platform (note that the backslash is escaped; as a string literal 
    in the Java Language the pattern would be "C:\\\\*")

The following rules are used to interpret glob patterns:

    The * character matches zero or more characters of a name component without crossing directory boundaries.

    The ** characters matches zero or more characters crossing directory boundaries.

    The ? character matches exactly one character of a name component.

    The backslash character (\) is used to escape characters that would otherwise be interpreted as special characters. 
    The expression \\ matches a single backslash and "\{" matches a left brace for example.

    The [ ] characters are a bracket expression that match a single character of a name component out of a set of characters. 
    For example, [abc] matches "a", "b", or "c". The hyphen (-) may be used to specify a range so [a-z] specifies a range that 
    matches from "a" to "z" (inclusive). These forms can be mixed so [abce-g] matches "a", "b", "c", "e", "f" or "g". 
    If the character after the [ is a ! then it is used for negation so [!a-c] matches any character except "a", "b", or "c".

    Within a bracket expression the *, ? and \ characters match themselves. The (-) character matches itself if it is the 
    first character within the brackets, or the first character after the ! if negating.

    The { } characters are a group of subpatterns, where the group matches if any subpattern in the group matches. 
    The "," character is used to separate the subpatterns. Groups cannot be nested.

    Leading period/dot characters in file name are treated as regular characters in match operations. 
    For example, the "*" glob pattern matches file name ".login". The Files.isHidden(java.nio.file.Path) method may be 
    used to test whether a file is considered hidden.

    All other characters match themselves in an implementation dependent manner. This includes characters representing any name-separators.

    The matching of root components is highly implementation-dependent and is not specified.

When the syntax is "regex" then the pattern component is a regular expression as defined by the Pattern class.

For both the glob and regex syntaxes, the matching details, such as whether the matching is case sensitive, are 
implementation-dependent and therefore not specified.

### examples that work
* /ami3/src/test/resources/org/contentmine/ami/oil5
```
    ** => 880    
    **/sections/** => 696
    **/s*s/** => 701
    **/PMC439*/** => 123
    **/PMC4?9*/** => 123
    **/PMC????9*/** => 183
    **/PM*/**/*.xml => 686
    **/PM*/**/*.{html,xml} => 755
    **/PM*[4-6]*/** => 873    
    **/sections/**/*_t*/** => 26


```
