# Custom delimiter and quote characters.
In a simple way you can st custom delimiter and quotation characters.
***
  
> - The imports...
```java
import java.io.FileInputStream;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.Reader;
import java.nio.charset.Charset;
import java.util.List;
import java.util.logging.Level;
import java.util.logging.Logger;
import com.apercova.quickcsv.CsvReader;
import com.apercova.quickcsv.CsvReaderException;
import com.apercova.quickcsv.util.IterableLineNumberReader;
```
> - java up to 1.6...
```java
    Reader reader;
    try {
        reader = new InputStreamReader(
                new FileInputStream("CsvFile.csv"), 
                Charset.forName("utf-8"));
        
        //Can useCsvCons class forpredefined char values 
        List<List<String>> values = CsvReader.read(reader, CsvCons.PIPE, CsvCons.SINGLE_QUOTE);
        
        //Also can set any character
        values = CsvReader.read(reader, '|', '\'');
        
    } catch (IOException e) {
        logger.log(Level.SEVERE, "Can't perform reading", e);
        
    } catch (CsvReaderException e) {
        logger.log(Level.SEVERE, "Can't perform reading", e);
        
    } finally {
        try {
            reader.close();
            reader = null;
        } catch (IOException e) {
            logger.log(Level.FINE, "Unable to close reader", e);	
        }
    }
```
> - Using java 1.7+...
```java
    try (Reader reader = new InputStreamReader(
            new FileInputStream("CsvFile.csv"), 
            Charset.forName("utf-8"))
        ) {
        
        //Can useCsvCons class forpredefined char values 
        List<List<String>> values = CsvReader.read(reader, CsvCons.PIPE, CsvCons.SINGLE_QUOTE);
        
        //Also can set any character
        values = CsvReader.read(reader, '|', '\'');
        
    } catch(IOException | CsvReaderException e) {
        logger.log(Level.SEVERE, "Can't perform reading", e);
    }
```