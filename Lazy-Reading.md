### Csv reader leverages on an <a href="https://apercova.github.io/QuickCsv/apidocs/com/apercova/quickcsv/util/IterableLineNumberReader.html">IterableLineNumberReader</a> for file line traversing.
This feature brings the ability to lazy read file rows on demand.  
> Holding a single row reference just as it's being iterated and processed (process and forget) performs very well on large files.

***
### Up to java 1.6
```java
    Reader reader = null;
    CsvReader csvReader = null;
    try {
    	//Getting a reader for VeryBigFile.csv
        reader = new InputStreamReader(
                new FileInputStream("VeryBigFile.csv"), 
                Charset.forName("utf-8"));
        
        csvReader = new CsvReader(reader);
        
        //Single reference for next row read!
        List<String> nextRow = null;
        
        //Using an iterator lets you read subsequent rows on demand instead of whole file
        while(csvReader.hasNext()) {
        	
            nextRow = csvReader.next();
        	
            //Get row/line number from reader
            int rowNum = csvReader.getLineNumber();
        	
            logger.info(String.format("Row #%d : %s", rowNum, nextRow));
            processRowAndForget(nextRow);
        }
        
        
        //Get suppressed exceptions
        List<Throwable> suppressed = csvReader.getSuppressed();
        
        
    } catch (IOException e) {
        logger.log(Level.SEVERE, "Can't perform reading", e);
        
    } finally {
        try {
            if(reader != null)
                reader.close();
            reader = null;
        } catch (IOException e) {
            logger.log(Level.FINE, "Unable to close reader", e);	
        }
    }
```
### Using java 1.7+
```java
    try (
        //Getting a reader for VeryBigFile.csv
        Reader reader = new InputStreamReader(
                    new FileInputStream("VeryBigFile.csv"), 
                    Charset.forName("utf-8"));
        CsvReader csvReader = new CsvReader(reader);
        ){

        //Single reference for next row read!
        List<String> nextRow = null;
        
        //Using an iterator lets you read subsequent rows on demand instead of whole file
        while(csvReader.hasNext()) {
            
            nextRow = csvReader.next();
            
            //Get row/line number from reader
            int rowNum = csvReader.getLineNumber();
	        	
            logger.info(String.format("Row #%d : %s", rowNum, nextRow));
            processRowAndForget(nextRow);
        }
	        
        //Get suppressed exceptions
        List<Throwable> suppressed = csvReader.getSuppressed();
	        
    } catch (IOException e) {
        logger.log(Level.SEVERE, "Can't perform reading", e);
    }
```