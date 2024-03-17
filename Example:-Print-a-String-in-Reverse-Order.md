```
void print (int index, char[] str) {
    if (str == null || index >= len) {
        return;
    }    
    print (index + 1, str);
    System.out.print(str[index]);
}
```