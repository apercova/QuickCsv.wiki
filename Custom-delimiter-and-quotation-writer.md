### In a simple way you can set custom delimiter and quotation characters.
***
  
### Up to java 1.6
```java
    Writer writer = null;
    try {
    	//Getting a writer for Countries.csv
        writer = new BufferedWriter(new OutputStreamWriter(
                new FileOutputStream("Countries.csv"), 
                Charset.forName("utf-8")));
        
        List<List<String>> values = new LinkedList<List<String>>();
        values.add(Arrays.asList(new String[] {"ISO_CODE","NAME","CAPITAL"}));
        values.add(Arrays.asList(new String[] {"US","United States of America",""}));
        values.add(Arrays.asList(new String[] {"MX","Estados Unidos Mexicanos","Ciudad de México, \"CDMX\""}));
        values.add(Arrays.asList(new String[] {"AU","Austalia","Sidney"}));
        
        //Writing out values
        //Custom delimiter an quotation chars from CsvCons
        CsvWriter.write(writer, values, CsvCons.PIPE, CsvCons.SINGLE_QUOTE, true);//autoflush
        
        //Custom delimiter an quotation chars from char values
        CsvWriter.write(writer, values, '|', '\'', true);//autoflush
              
    } catch(IOException e) {
        logger.log(Level.SEVERE, "Can't perform reading", e);
    } catch (CsvWriterException e) {
        logger.log(Level.SEVERE, "Can't perform reading", e);
    } finally {
        try {
            if(writer != null)
        	writer.close();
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
        ){
        List<List<String>> values = new LinkedList<List<String>>();
        values.add(Arrays.asList(new String[] {"ISO_CODE","NAME","CAPITAL"}));
        values.add(Arrays.asList(new String[] {"US","United States of America",""}));
        values.add(Arrays.asList(new String[] {"MX","Estados Unidos Mexicanos","Ciudad de México, \"CDMX\""}));
        values.add(Arrays.asList(new String[] {"AU","Austalia","Sidney"}));
	        
        //Writing out values
        //Custom delimiter an quotation chars from CsvCons
        CsvWriter.write(writer, values, CsvCons.PIPE, CsvCons.SINGLE_QUOTE, true);//autoflush
        
        //Custom delimiter an quotation chars from char values
        CsvWriter.write(writer, values, '|', '\'', true);//autoflush
        
    } catch(IOException | CsvWriterException e) {
        logger.log(Level.SEVERE, "Can't perform reading", e);
    }
```