# Creating a template from a feature file
Things you'll need:
* at least one .feature file
* a variables.csv file
* a Makefile (optional)

A makefile is simply a text file in the current directory named Makefile that helps automate instructions. It is most helpful when dealing with a large number of files that all need to be processed in the same exact way.

[Making a template WITH a Makefile](#making-a-template-with-a-makefile) - for making many templates at once

[Making a template WITHOUT a Makefile](#making-a-template-without-a-makefile) - for making one or two templates at a time

# Making a template WITH a Makefile ([Back up to top](#creating-a-template-from-a-feature-file))

Use the Makefile available in the /working folder from this repo. For your convenience, here is the code reproduced below:

```
default:
	./maketemp.py variables.csv DRUP-???.feature

alltemp:
	xargs -n1 DRUP-???.feature | ./maketemp.py variables.csv

cleanfeat:
	rm DRUP-???.feature

cleantemp:
	rm DRUP-???-template.feature

clean:
	rm *.feature

move:
	mv *-template.feature ~/Testing-Automation/templates/

.PHONY: default clean
```

### Update name format of test files (optional)
Update .feature file name formats in lines 2, 5, 8, and 11 above if the feature file name reflects a different format. Take advantage of regex wildcards to help select all relevant files you need. Some refreshers on regex wildcards:
* ? - replaced by a single character. E.G. ???.txt = abc.txt, 123.txt, &*^.txt
* \* - replaced by 0 or more characters. E.G. *.txt = .txt, a.txt, 123.txt
* [] - replaced by range of characters. E.G. [1-3].txt = 123.txt
* {} - replaced by formats. E.G. {?.pdf,?.txt} = a.pdf, b.txt

### Update variables (optional)
If using a new variables sheet with a name other than variables.csv, update line 2 accordingly.

### Make 1 template
```
$ make <FILE>.feature
```
Replace "\<FILE\>" with title of your .feature file.

Check working directory for a "\<FILE\>-template.feature" file after running make.

### Make many templates
```
$ make alltemp
```
Check working directory for a number of "\<FILE\>-template.feature" files after running make alltemp.

# Making a template WITHOUT a Makefile ([Back up to top](#creating-a-template-from-a-feature-file))
