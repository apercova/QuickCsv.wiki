# Welcome to QuickCsv!

QuickCsv is a fast, quick and easy-of-use alternative for handling comma-separated values (CSV) in java language as described in <a href="https://tools.ietf.org/html/rfc4180">RFC 4180</a>.  
There is no special motivation to do yet another Java CSV library except for a lot of fun at coding it.  
If you find useful you may be interested on share it or take it for your own. It's free!.  
  
### Its features are:  
  
> - Reading and writing CSV files in compliance with RFC 4180.
> - Allowing to define custom delimiter and quote characters.
> - Support for lazy reading by iterating over a BufferedReader. It's very useful for handling big files ;) .
> - Java 1.5+ compliant. I encourage you to use a newer JRE/JDK version but if you need an older one it should also work.
  
#### Check out the API <a href="https://apercova.github.io/QuickCsv/apidocs/">Here!<a/>  

  
## Setting it Up
### Setup on local /.m2 repository
> At the moment, QuickCsv is not available on Maven Central.  

To setup on your local repository, you need to follow this steps:

> - <a href="https://github.com/apercova/QuickCsv.git" >Clone</a> or <a href="https://github.com/apercova/QuickCsv/archive/master.zip">download</a> the repository.  
> - Unzip the content in case of download.
> - Change your current directory to the ***QuickCsv*** dir.
> - Execute:  
```bash
        $ mvn clean install
```

***
### Setup on Maven project

Add the dependency in your pom.xml  
```xml
 	<dependency>
  		<groupId>com.apercova</groupId>
  		<artifactId>quickcsv</artifactId>
  		<version>1.0.17.8</version>
  	</dependency>
```

*** 
> Examples shows more than words, so below are some use cases to learn by example.  
  
### Csv reading examples:
> - <a href="https://github.com/apercova/QuickCsv/wiki/quick-file-reading">Quick file reading.</a>
> - <a href="https://github.com/apercova/QuickCsv/wiki/Custom-delimiter-and-quotation-reader">Custom delimiter and quotation characters.</a>
> - <a href="https://github.com/apercova/QuickCsv/wiki/Reusing-a-reader">Reusing a reader.</a>
> - <a href="https://github.com/apercova/QuickCsv/wiki/Iterator-and-enhanced-for-loop">Using Iterator and enhanced for loop.</a>
> - <a href="https://github.com/apercova/QuickCsv/wiki/Lazy-Reading">Lazy-Reading (process and forget).</a>
> - <a href="https://github.com/apercova/QuickCsv/wiki/SingleClass-Csv-Reader">Single-Class CSV reader</a> (*If you need only this*).
  
### Csv reading examples:
> - <a href="https://github.com/apercova/QuickCsv/wiki/Quick-file-writing">Quick file writing.</a>
> - <a href="https://github.com/apercova/QuickCsv/wiki/Custom-delimiter-and-quotation-writer">Custom delimiter and quote characters.</a>
> - <a href="https://github.com/apercova/QuickCsv/wiki/Reusing-a-writer">Reusing a writer.</a>
> - <a href="https://github.com/apercova/QuickCsv/wiki/SingleClass-Csv-Writer">Single-Class CSV writer</a> (*If you need only this*).