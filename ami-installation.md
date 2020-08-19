
## Building from source

see https://github.com/petermr/ami3/blob/master/INSTALL.md
 

## Releases and packages

### PMR notes
The RELEASES contain source code but not Repos or binary
All Releases are available
The PACKAGE contains the latest bin/ and repos/ but no previous ones.
The releases are used by those who want to build the system using mvn
The Package should be downloaded and unzipped. Then the use must edit their PATH

### RELEASES Remko Popma Notes
PMR> The RELEASES contain source code but not Repos or binary

Kind of, yes. For `ami` users, the GitHub Releases are not that useful. A GitHub Release is essentially a git tag, with some release notes.  One useful function is that Releases provide a documented history.
We could upload/attach binaries to a Release, but we use PACKAGEs for that instead.
About history: indeed, the GitHub web site has a Releases link showing the full history of all past Releases. For PACKAGES there is only the latest version.
We expect ami users to download and unzip the latest Package.
(Building from source is for people who want to contribute to ami; they would clone the ami3 repo and start from there - most contributors don't need to worry about Releases.)


### PATH: (Remko Popma)
Strictly speaking, setting the PATH is optional.
Users could just navigate into the path/to/ami-yyyy.mm.dd_hh.mm.ss/bin directory and execute the ami and ami-dict scripts from that directory. That would work fine, but users would need to execute the ami commands using the absolute path to the data files and directories.
If $AMI_HOME/bin is in their PATH, users can execute the ami commands anywhere, so they can navigate to the directory that holds their data, and execute the ami commands using very short, relative paths to the data files and directories. This is good for advanced users.

For beginning users, it may be best to not set the PATH, but run the ami commands from the $AMI_HOME/bin directory. Users will then need to specify the full absolute path of the data files and directories. This way it is very clear where the data live