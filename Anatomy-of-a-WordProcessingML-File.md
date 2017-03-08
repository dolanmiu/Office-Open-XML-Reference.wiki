## Package Structure

A WordprocessingML or docx file is a zip file (a package) containing a number of "parts", typically UTF-8 or UTF-16 encoded XML files, though strictly defined, a part is a stream of bytes. The package may also contain other media files, such as images and video. The structure is organized according to the Open Packaging Conventions.

You can look at the file structure and the files by simply renaming any docx file to a zip file and unzipping the file.

![anatomy of WordProcessingML file](http://i.imgur.com/15zkCjj.gif)

## Content Types

Every package must have a `[Content_Types].xml`, found at the root of the package. This file contains a list of all of the content types of the parts in the package. Every part and its type must be listed in `[Content_Types].xml`. The following is a content type for the main document part:

```xml
<Override PartName="/word/document.xml" ContentType="application/vnd.openxmlformats-officedocument.wordprocessingml.document.main+xml"/>
```

It's important to keep this in mind when adding new parts to the package.