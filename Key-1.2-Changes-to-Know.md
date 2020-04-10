# 1.2 Release Changes: What to Know
The 1.1 to 1.2 code base changes are significant resulting in improved organization to isolate CLI only behavior with output format and file type options from NuGet needs which require enumerable objects and standard method of getting them.  See [#191](https://github.com/microsoft/ApplicationInspector/issues/191) Enhancement Issue.  The GetResults() call now available on each Command object is the standardized way to get results back as objects and the CLI code simply wraps these calls with output options and arg checks allowing a complete separation from processing.

To achieve these goals and to improve the overall code hygiene many structural changes were needed to get from the iterative build up of functionality in 1.0 and even 1.1 related technical debt.  Several functional improvements were also made in 1.2 including support for json formatted file results for each command. The output format is slightly updated from the previous ones and in a few cases arguments have been modified.

A list of the change highlights follows.

**Unit tests Module**
* 189 passing tests added covering both NuGet and CLI entry points under separate namespaces/classes
* Improved overall code quality and reporting of invalid args/combinations

**Overall Code Structure**
* Refactoring+rework for technical debt getting to 1.0 eliminating unused code, renaming, moving to isolate to right project
* Object results-based support for NuGet callers rather than json/text strings
* **New support for First/Best** match options for results. Best match is the new default when the arg "Allow Duplicates" is false, and will search for a higher confidence match if there is one, whereas First match is used to simply determine true/false whether a rule/tag is present.
* Separation of CLI vs Operation argument options
* All file output format and writers moved to CLI project
* Cleaner isolation of functionality and readability
* Text and Json output support added for all commands (previously limited to text for all but analyze)
* Better use of inheritance to organize common arguments and override 
* Better use of polymorphism for checking arguments 

----

Detailed Code Changes

**CLI Module**
* All file writers moved to this project out of command/core module that return objects only
* All command options include output args
* All common options in base class
* Check for output file path write before running op
* Checks added for log write ability to specified path before operation starts

**Command Module**
* All arguments exclude CLI only output options 
* All write statements related to output removed = no IO other than log
* GetResult() method for each command returning Results object not json string
* Result objects include standard result code and embedded objects that are serializable and only contain methods specific to the result data including the AppProfile class which is gone now
* Renaming of classes, properties, variables for readabilty, accuracy e.g. MsgHelp, not ErrMsg, ScanResult not Issue in RulesEngine
* Tag counter support outside of CLI entry point; no dependency on preferences using "Metric" tag type as key
* RulesEngine Module
* Added support for First vs Best match (perf/quality) with AllowDuplicates option

**Security**
* Check for log path being used to overwrite non app log file
