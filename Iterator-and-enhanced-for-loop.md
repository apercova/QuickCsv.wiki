### Csv reader leverages on an <a href="https://apercova.github.io/QuickCsv/apidocs/com/apercova/quickcsv/util/IterableLineNumberReader.html">IterableLineNumberReader</a> for file line traversing.
This offers some capabilities for reading a file:  
> - Use of iterator pattern.
> - Use enhanced for loop.
> - Limit the number of rows that will be read.
> - Get line number when traverse the file.
> - <a href="https://github.com/apercova/QuickCsv/wiki/Lazy-Reading">Lazy reading</a>
  
> Note that if an exception occurs at iterating it won't be thrown because of the Iterator API definition. Instead, a Throwable list with souch excaptions is available to be read after iteration is complete.  

***
### Up to java 1.6  
> Using an Iterator:
```java
    Reader reader = null;
    CsvReader csvReader = null;
    try {
    	//Getting a reader for CsvFile.csv
        reader = new InputStreamReader(
                new FileInputStream("CsvFile.csv"), 
                Charset.forName("utf-8"));
        
        csvReader = new CsvReader(reader);
        
        //Max number of rows to be read
        int maxRead = 2000;
        
        //Iterator example
        int c = 0;
        while(csvReader.hasNext() && c++ <= maxRead) {
        	
            //Get next row/line from reader
            List<String> nextRow = csvReader.next();
        	
            //Get row/line number from reader
            int rowNum = csvReader.getLineNumber();
        	
            logger.info(String.format("Row #%d : %s", rowNum, nextRow));
        }
        
        //Get suppressed exceptions
        List<Throwable> suppressed = csvReader.getSuppressed();
                
    } catch (IOException e) {
        logger.log(Level.SEVERE, "Can't perform reading", e);
       
    } finally {
        try {
            if(reader != null)
                reader.close();
            if(csvReader != null)
                csvReader.close();
            reader = null;
            csvReader = null;
        } catch (IOException e) {
            logger.log(Level.FINE, "Unable to close reader", e);	
        }
    }
```
> Using enhanced for loop:
```java
    Reader reader = null;
    CsvReader csvReader = null;
    try {
    	//Getting a reader for CsvFile.csv
        reader = new InputStreamReader(
                new FileInputStream("CsvFile.csv"), 
                Charset.forName("utf-8"));
        
        csvReader = new CsvReader(reader);
        
        //Max number of rows to be read
        int maxRead = 2000;
        
        //Enhanced for loop example
        int c = 0;
        for(List<String> nextRow: csvReader) {
            if(c++ > maxRead)
            break;
        	
            //Get row/line number from reader
            int rowNum = csvReader.getLineNumber();
        	
            logger.info(String.format("Row #%d : %s", rowNum, nextRow));       
        }
        
        //Get suppressed exceptions
        List<Throwable> suppressed = csvReader.getSuppressed();
        
    } catch (IOException e) {
        logger.log(Level.SEVERE, "Can't perform reading", e);
        
    } finally {
        try {
            if(reader != null)
                reader.close();
            if(csvReader != null)
                csvReader.close();
            reader = null;
            csvReader = null;
        } catch (IOException e) {
            logger.log(Level.FINE, "Unable to close reader", e);	
        }
    }
```
### Using java 1.7+
> Using an iterator:
```java
    try (
        //Getting a reader for CsvFile.csv
        Reader reader = new InputStreamReader(
                new FileInputStream("CsvFile.csv"), 
                Charset.forName("utf-8"));
                CsvReader csvReader = new CsvReader(reader);
        ){
        //Max number of rows to be read
        int maxRead = 2000;
        
        //Iterator example
        int c = 0;
        while(csvReader.hasNext() && c++ <= maxRead) {
        
            //Get next row/line from reader
            List<String> nextRow = csvReader.next();
            
            //Get row/line number from reader
            int rowNum = csvReader.getLineNumber();
	        	
            logger.info(String.format("Row #%d : %s", rowNum, nextRow));
        }
        
        //Get suppressed exceptions
        List<Throwable> suppressed = csvReader.getSuppressed();
        
    } catch (IOException e) {
        logger.log(Level.SEVERE, "Can't perform reading", e);
    }
```
> Using enhanced for loop:
```java
    try (
        //Getting a reader for CsvFile.csv
        Reader reader = new InputStreamReader(
                new FileInputStream("CsvFile.csv"), 
                Charset.forName("utf-8"));
	    		
        CsvReader csvReader = new CsvReader(reader);
        ){
        //Max number of rows to be read
        int maxRead = 2000;
        
        //Enhanced for loop example
        int c = 0;
        for(List<String> nextRow: csvReader) {
            if(c++ > maxRead)
                break;
            
            //Get row/line number from reader
            int rowNum = csvReader.getLineNumber();
            
            logger.info(String.format("Row #%d : %s", rowNum, nextRow));       
        }
        
        //Get suppressed exceptions
        List<Throwable> suppressed = csvReader.getSuppressed();
        
    } catch (IOException e) {
        logger.log(Level.SEVERE, "Can't perform reading", e);
    }
```