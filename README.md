mport java.net.*;
import java.io.*;
import java.util.*;

public class DisplayHTTPHeaders {
    public static void main(String[] args) {
        try {
            
            URL url = new URL("https://www.example.com");

    
            URLConnection connection = url.openConnection();

            
            connection.connect();

            
            Map<String, List<String>> headers = connection.getHeaderFields();

            
            System.out.println("----- HTTP Header Information -----");
            for (Map.Entry<String, List<String>> entry : headers.entrySet()) {
                String headerKey = entry.getKey();
                List<String> headerValues = entry.getValue();

                if (headerKey != null) {
                    System.out.println(headerKey + ": " + String.join(", ", headerValues));
                } else {
                    // For the HTTP status line (like HTTP/1.1 200 OK)
                    System.out.println("Status: " + String.join(", ", headerValues));
                }
            }
        } catch (MalformedURLException e) {
            System.out.println("Invalid URL: " + e.getMessage());
        } catch (IOException e) {
            System.out.println("Error reading from URL: " + e.getMessage());
        }
    }
}
