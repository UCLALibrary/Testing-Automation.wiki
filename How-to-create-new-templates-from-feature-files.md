# Creating a template from a feature file
Things you'll need:
* at least one .feature file
* a variables.csv file
* [maketemp.py](https://github.com/UCLALibrary/Testing-Automation/tree/master/scripts), found in /scripts
* a Makefile (optional)

A makefile is simply a text file in the current directory named Makefile that helps automate instructions. It is most helpful when dealing with a large number of files that all need to be processed in the same exact way.

[Making a template WITH a Makefile](#making-a-template-with-a-makefile)

[Making a template WITHOUT a Makefile](#making-a-template-without-a-makefile)

# Making a template WITH a Makefile

Use the Makefile available in the /working folder from this repo. For your convenience, here is the code reproduced below:

```
default:
	./maketemp.py variables.csv DRUP-???.feature

alltemp:
	ls *.feature | xargs -n1 ./maketemp.py variables.csv

cleanfeat:
	rm DRUP-???.feature

cleantemp:
	rm DRUP-???-template.feature

clean:
	rm *.feature

move:
	mv *-template.feature ~/Testing-Automation/templates/

.PHONY: default alltemp cleanfeat cleantemp clean move
```

### Specify name format of test files (optional)
Update .feature file name formats in lines 2, 5, 8, and 11 above if the feature file name reflects a different format. Take advantage of regex wildcards to help select all relevant files you need. Some refreshers on regex wildcards:
* ? - replaced by a single character. E.G. ???.txt = abc.txt, 123.txt, &*^.txt
* \* - replaced by 0 or more characters. E.G. *.txt = .txt, a.txt, 123.txt
* [] - replaced by range of characters. E.G. [1-3].txt = 123.txt
* {} - replaced by formats. E.G. {?.pdf,?.txt} = a.pdf, b.txt

### Specify variables (optional)

If using a new variables sheet with a name other than variables.csv, update line 2 accordingly.

### Specify move location (optional)

If you would like to move all template files to another folder after they are created, update line 17 with path of destination folder.

### Make templates
```
$ make alltemp
```
This command will attempt to turn all files with the .feature suffix into a template file.

Check working directory for a number of \<FILE\>-template.feature files after command is complete.

### Delete templates

To remove all .feature files from working directory only, use:
```
$ make cleanfeat
```
To remove all -template.feature files from working directory only, use:
```
$ make cleantemp
```
To remove all files with .feature suffix, use:
```
$ make clean
```
### Move finished templates to another folder en masse

To move all -template.feature files into pre-specified folder, use
```
$ make move
```

# Making a template WITHOUT a Makefile

### Make 1 template

```
$ ./maketemp variables.csv <FILE>
```

### Make many templates

```
$ ls *.feature | xargs -n1 ./maketemp variables.csv
```