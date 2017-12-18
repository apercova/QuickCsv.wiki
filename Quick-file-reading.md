### Reading a file the quickest way
> Csv values are read as row list and each row is also a list of column values.
***
### Up to java 1.6
```java
    Reader reader = null;
    try {
        //Getting a reader for CsvFile.csv
        reader = new InputStreamReader(
                new FileInputStream("CsvFile.csv"), 
                Charset.forName("utf-8"));
        
        //Values are read as a row list
        List<List<String>> values = CsvReader.read(reader);
        
    } catch (IOException e) {
        logger.log(Level.SEVERE, "Can't perform reading", e);
        
    } catch (CsvReaderException e) {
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
        //Getting a reader for CsvFile.csv
        Reader reader = new InputStreamReader(
                new FileInputStream("CsvFile.csv"),
                Charset.forName("utf-8"));				
        ) {
    
        //Values are read as a row list
        List<List<String>> values = CsvReader.read(reader);
    
    } catch (IOException | CsvReaderException e) {
        logger.log(Level.SEVERE, "Can't perform reading", e);
    }
```