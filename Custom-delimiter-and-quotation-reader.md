### In a simple way you can set custom delimiter and quotation characters.
***
  
### Up to java 1.6
```java
    Reader reader = null;
    try {
    	//Getting a reader for CsvFile.csv
        reader = new InputStreamReader(
                new FileInputStream("CsvFile.csv"), 
                Charset.forName("utf-8"));
        
        //Custom delimiter an quotation chars from CsvCons
        List<List<String>> values = CsvReader.read(reader, CsvCons.PIPE, CsvCons.SINGLE_QUOTE);
        
        //Custom delimiter an quotation chars from char values
        values = CsvReader.read(reader, '|', '\'');
        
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

        //Custom delimiter an quotation chars from CsvCons
        List<List<String>> values = CsvReader.read(reader, CsvCons.PIPE, CsvCons.SINGLE_QUOTE);
        
        //Custom delimiter an quotation chars from char values
        values = CsvReader.read(reader, '|', '\'');
        
    } catch (IOException | CsvReaderException e) {
        logger.log(Level.SEVERE, "Can't perform reading", e);
    }
```