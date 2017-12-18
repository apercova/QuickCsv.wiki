### You can create a CsvWriter instance and reusing it on further writing.
***
  
### Up to Java 1.6
```java
    //Unique CsvWriter for reusing
    CsvWriter csvWriter = null;
    Writer writer = null, writer2 = null;
    
    try {
        //Getting a writer for Countries.csv
        writer = new BufferedWriter(new OutputStreamWriter(
                    new FileOutputStream("Countries.csv"), 
                    Charset.forName("utf-8")));
        
        //Getting a writer for Countries2.csv
        writer2 = new BufferedWriter(new OutputStreamWriter(
                    new FileOutputStream("Countries2.csv"), 
                    Charset.forName("utf-8")));
        
        List<List<String>> values = new LinkedList<List<String>>();
        values.add(Arrays.asList(new String[] {"ISO_CODE","NAME","CAPITAL"}));
        values.add(Arrays.asList(new String[] {"US","United States of America",""}));
        values.add(Arrays.asList(new String[] {"MX","Estados Unidos Mexicanos","Ciudad de México, \"CDMX\""}));
        values.add(Arrays.asList(new String[] {"AU","Austalia","Sidney"}));
        
        csvWriter = new CsvWriter();
        
        //Configuring CsvWriter
        csvWriter.to(writer)
        .withLines(values)
        .setAutoFlush(true);
        
        //Writing out values
        csvWriter.write();
        
        //Configuring CsvWiter (Reusing with diferent writer)
        csvWriter.to(writer2)
        .withLines(values)
        .setAutoFlush(true);
        
        //Writing out values
        csvWriter.write();
        
    } catch(IOException e) {
        logger.log(Level.SEVERE, "Can't perform reading", e);
    } catch (CsvWriterException e) {
        logger.log(Level.SEVERE, "Can't perform reading", e);
    } finally {
        try {
            csvWriter.close();
            csvWriter = null;
            if(writer != null)
                writer.close();
            if(writer2 != null)
                writer2.close();
            writer = null;
        } catch (IOException e) {
            logger.log(Level.FINE, "Failed to close resource", e);	
        }
    }
```
### Using java 1.7+
```java
    try (
        //Getting a writer for Countries.csv
        Writer writer = new BufferedWriter(new OutputStreamWriter(
                    new FileOutputStream("Countries.csv"), 
                    Charset.forName("utf-8")));
        //Getting a writer for Countries2.csv
        Writer writer2 = new BufferedWriter(new OutputStreamWriter(
                    new FileOutputStream("Countries2.csv"), 
                    Charset.forName("utf-8")));
        
        //Unique CsvWriter for reusing
        CsvWriter csvWriter = new CsvWriter();
        ){
        
        List<List<String>> values = new LinkedList<List<String>>();
        values.add(Arrays.asList(new String[] {"ISO_CODE","NAME","CAPITAL"}));
        values.add(Arrays.asList(new String[] {"US","United States of America",""}));
        values.add(Arrays.asList(new String[] {"MX","Estados Unidos Mexicanos","Ciudad de México, \"CDMX\""}));
        values.add(Arrays.asList(new String[] {"AU","Austalia","Sidney"}));
        
        //Configuring CsvWriter
        csvWriter.to(writer)
        .withLines(values)
        .setAutoFlush(true);
        
        //Writing out values
        csvWriter.write();
        
        //Configuring CsvWiter (Reusing with diferent writer)
        csvWriter.to(writer2)
        .withLines(values)
        .setAutoFlush(true);
        
        //Writing out values
        csvWriter.write();
        
    } catch(IOException | CsvWriterException e) {
        logger.log(Level.SEVERE, "Can't perform reading", e);
    }
```