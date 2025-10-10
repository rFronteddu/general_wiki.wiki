## Scanner Basics
```
public class ExampleClass {
    public static void main (String[] args) {
        Scanner sc = new Scanner(System.in);

        // while (sc.hasNext()) { ... } keep going as long as there are inputs
        // sc.useDelimiter(","); define custom delimiter, by default uses any whitespace (spaces, tabs, newlines) as a delimiter.


        String inputLine = sc.nextLine(); // reads a full line
        int inputInt = sc.nextInt(); // reads an int
        String word = sc.next(); // read next token
        sc.close();
    }
}
```

## You can feed a String to scanner
```
    // (...) Alice is 23 years old and weighs 65.5 kg.

    String data = "Alice 23 65.5";
    Scanner sc = new Scanner(data);
    String name = sc.next();
    int age = sc.nextInt();
```

## You can feed a File to scanner

```
import java.io.File;
import java.io.FileNotFoundException;
import java.util.Scanner;
    (...)
    try {
        File file = new File("data.txt");
        Scanner sc = new Scanner(file);
        (...)
    } catch(FileNotFoundException e) { ... }
```

## Reading a CSV-like Multi-line Input
Input:
```
John,25,Engineer
Sara,30,Designer
Mike,28,Developer
```

Code
```
    Scanner sc = new Scanner(input);
    while (sc.hasNextLine()) {
         String line = sc.nextLine();
         Scanner lineScanner = new Scanner(line);
         lineScanner.useDelimiter(","); // you can use regex ("[,;\\s]+"); for example comma, semicolon, or whitespace
         
         String name = lineScanner.next();
         int age = lineScanner.nextInt();
         String job = lineScanner.next();
         // use line
         lineScanner.close();
    }
    sc.close();
```

## Blocks Separated By Keyword
```
    String input = """
        name=Alice;age=23
        name=Bob;age=31
        END
        name=Carol;age=29
        END
    """;

    Scanner sc = new Scanner(input);
    sc.useDelimiter("[=;\\n]+"); // split by '=', ';', or newlines

    while (sc.hasNext()) {
        String token = sc.next().trim();
        if (token.equals("END")) {
            System.out.println("-- End of block --");
            continue;
        }
        String next = sc.hasNext() ? sc.next().trim() : "";
        System.out.println(token + " -> " + next);
    }
    sc.close();
```

