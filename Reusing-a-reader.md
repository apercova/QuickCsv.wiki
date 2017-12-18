### You can create a CsvReader instance and reusing it on further reading.
***
  
### Up to Java 1.6
```java
    //Unique CsvReader for reusing
    CsvReader csvreader = null;
    Reader reader = null, reader2 = null;
    
    try {
        
        //Getting a reader for CsvFileOne.csv
        reader = new InputStreamReader(
                    new FileInputStream("CsvFileOne.csv"), 
                    Charset.forName("utf-8"));
        
        //Getting a reader for CsvFileTwo.csv
        reader2 = new InputStreamReader(
                    new FileInputStream("CsvFileTwo.csv"), 
                    Charset.forName("utf-8"));
        
        csvreader = new CsvReader();
        csvreader.from(reader);
        
        //Getting CsvFileOne value list
        List<List<String>> CsvFileOneValues = csvreader.read();
        
        //Customizing for further read
        csvreader
        .from(reader2)
        .withDelimiter(CsvCons.PIPE)
        .withQuote(CsvCons.SINGLE_QUOTE);
	        
        //Getting CsvFileTwo value list
        List<List<String>> CsvFileTwoValues = csvreader.read();
	        
    } catch (IOException e) {
        logger.log(Level.SEVERE, "Can't perform reading",     
    } catch (CsvReaderException e) {
        logger.log(Level.SEVERE, "Can't perform reading", e);
    } finally {
        try {
            if(csvreader != null)
                csvreader.close();
            if(reader != null)
                reader.close();
            if(reader2 != null)
                reader2.close();
		
            csvreader = null;
            reader = null;
        } catch (IOException e) {
            logger.log(Level.FINE, "Unable to close reader", e);	
        }
    }
```
### Using java 1.7+
```java
    try (
        //Getting a reader for CsvFileOne.csv
        Reader reader = new InputStreamReader(
                    new FileInputStream("CsvFileOne.csv"), 
                    Charset.forName("utf-8"));
        //Getting a reader for CsvFileTwo.csv
        Reader reader2 = new InputStreamReader(
                    new FileInputStream("CsvFileTwo.csv"), 
                    Charset.forName("utf-8"));
        
        //Unique CsvReader for reusing        
        CsvReader csvreader = new CsvReader().from(reader);
        ){
        
        //Getting CsvFileOne value list
        List<List<String>> CsvFileOneValues = csvreader.read();
        
        //Customizing for further read
        csvreader
        .from(reader2)
        .withDelimiter(CsvCons.PIPE)
        .withQuote(CsvCons.SINGLE_QUOTE);
	        
        //Getting CsvFileTwo value list
        List<List<String>> CsvFileTwoValues = csvreader.read();
        
    } catch (IOException | CsvReaderException e) {
        logger.log(Level.SEVERE, "Can't perform reading", e);   
    }
```