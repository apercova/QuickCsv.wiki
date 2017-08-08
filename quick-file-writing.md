# Quick file writing
  
***
## Writing a file the quickest way:
  
> - First the imports...
```java
import java.io.BufferedWriter;
import java.io.FileOutputStream;
import java.io.IOException;
import java.io.OutputStreamWriter;
import java.io.Writer;
import java.nio.charset.Charset;
import java.util.Arrays;
import java.util.LinkedList;
import java.util.List;
import java.util.logging.Level;
import java.util.logging.Logger;
import com.quickcsv.CsvCons;
import com.quickcsv.CsvWriter;
import com.quickcsv.CsvWriterException;
```
> - java up to 1.6...
```java
    Writer writer = null;
    try {
        writer = new BufferedWriter(new OutputStreamWriter(
                new FileOutputStream("CsvFile.csv"), 
                Charset.forName("utf-8")));
        
        List<List<String>> values = new LinkedList<List<String>>();
        values.add(Arrays.asList(new String[] {"ISO_CODE","NAME","CAPITAL"}));
        values.add(Arrays.asList(new String[] {"US","United States of America",""}));
        values.add(Arrays.asList(new String[] {"MX","Estados Unidos Mexicanos","Ciudad de México, \"CDMX\""}));
        values.add(Arrays.asList(new String[] {"AU","Austalia","Sidney"}));
        
        CsvWriter.write(writer, values, CsvCons.COMMA, CsvCons.DOUBLE_QUOTE);
        
    } catch(IOException e) {
        logger.log(Level.SEVERE, "Can't perform reading", e);
    } catch (CsvWriterException e) {
        logger.log(Level.SEVERE, "Can't perform reading", e);
    } finally {
        try {
            writer.close();
            writer = null;
        } catch (IOException e) {
            logger.log(Level.FINE, "Failed to close resource", e);	
        }
    }
```
> - Using java 1.7+...
```java
    try (
        Writer writer = new BufferedWriter(new OutputStreamWriter(
                new FileOutputStream("CsvFile.csv"), 
                Charset.forName("utf-8")));
        ) {

        
        List<List<String>> values = new LinkedList<List<String>>();
        values.add(Arrays.asList(new String[] {"ISO_CODE","NAME","CAPITAL"}));
        values.add(Arrays.asList(new String[] {"US","United States of America",""}));
        values.add(Arrays.asList(new String[] {"MX","Estados Unidos Mexicanos","Ciudad de México, \"CDMX\""}));
        values.add(Arrays.asList(new String[] {"AU","Austalia","Sidney"}));
        
        CsvWriter.write(writer, values, CsvCons.COMMA, CsvCons.DOUBLE_QUOTE);
        
    } catch(IOException | CsvWriterException e) {
        logger.log(Level.SEVERE, "Can't perform reading", e);
    }
```