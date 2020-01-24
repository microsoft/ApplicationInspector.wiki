# #Overview

The reports, regardless of format, are organized using a set of preference files that can be used to customize the way tags are organized for convenience and are customizable.  For the HTML report the preferences also affect the report appearance for the Features section Feature Groups and icons.  For instance, you may choose to reorder some of them under a "Security" features group.

The preferences files are located in the application directory under /preferences.  There are two of them.  In addition to tag organization, you can configure if certain features should be counted for occurrences and even displayed in the report as detailed matches or not.

The preferences approach lets you customize the look and organization of the features with **no programming** so you can easy group them how you want in minutes.

# Tag Groups

Each feature group represents a bucket to associate like features in.  Each feature includes a search pattern to locate related matches, a description and icon.  Icons are based on fontawesome.com values which are part of the application html folder.

To add a feature, simply locate a rule or tag that you would like to see that is not already shown in the report where desired and duplicate one of the existing entries.  Or customize the layout by moving existing entries as needed.

![tagreportsgroup.json](https://user-images.githubusercontent.com/47648296/73035693-f682aa00-3dfd-11ea-983b-a75ecaeee778.png)

# Counters

Some features are best described as metrics that may be interesting such as how many classes or functions are found or Logging statement.  While it may be helpful to get an idea about complexity or other aspects, we don't need to see each instance etc.  That's where counters allows you to add, remove or configure what to count or see in the report.  The file is tagcounters.json located in the preferences subdirectory of the application.

![tagcounters.json](https://user-images.githubusercontent.com/47648296/73035698-fc788b00-3dfd-11ea-8caa-3bae4dcc51b6.png)
