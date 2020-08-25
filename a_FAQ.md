# Frequently asked questions

## How do I know what version of `ami` I am running? Can I get the latest?
Remko Popma has created a package manager for `ami3`. 

See https://github.com/petermr/ami3/packages

Every package is date-stamped.

## Expected parameter for option 
e.g. 
```
Expected parameter for option '--type' but found 'image'
```

(and similar) 
This is because `image` is both a command and a parameter value and `picocli` cannot parse the command. The developer must ensure that the values for `--type` must not clash.