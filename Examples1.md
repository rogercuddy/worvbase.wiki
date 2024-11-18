[Comp Dcomp File](#compdcompfile)  
[CompDcomp](#compdcomp-)


## CompDcompFile
```python
#!/usr/bin/env python3
import sys
import gzip
import base64
import os

def compress_string(s: str) -> str:
    compressed = gzip.compress(s.encode('utf-8'))
    return base64.b64encode(compressed).decode('utf-8')

def decompress_string(compressed_str: str) -> str:
    decompressed = gzip.decompress(base64.b64decode(compressed_str))
    return decompressed.decode('utf-8')

def read_file(filepath: str) -> str:
    if not os.path.exists(filepath):
        raise FileNotFoundError(f"File not found: {filepath}")
    with open(filepath, 'r') as f:
        return f.read()

def print_usage():
    print("Usage: compress.py [comp|decomp] (-s string_to_process | -f input_file)")
    print("Examples:")
    print("  compress.py comp -s 'hello world'")
    print("  compress.py comp -f input.txt")
    print("  compress.py decomp -s H4sIAAAAAAAAA/NIzcnJVyjPL8pJUQQALYVF9wwAAAA=")
    sys.exit(1)

if __name__ == "__main__":
    if len(sys.argv) != 4:
        print_usage()
    
    command = sys.argv[1].lower()
    input_type = sys.argv[2]
    input_value = sys.argv[3]
    
    try:
        # Get input string
        if input_type == '-s':
            input_string = input_value
        elif input_type == '-f':
            input_string = read_file(input_value)
        else:
            print_usage()
            
        # Process the string
        if command == 'comp':
            result = compress_string(input_string)
            print(result)
        elif command == 'decomp':
            result = decompress_string(input_string)
            print(result)
        else:
            print_usage()
    except Exception as e:
        print(f"Error: {str(e)}", file=sys.stderr)
        sys.exit(1)

```

## CompDcomp 
```python
#!/usr/bin/env python3
import sys
import gzip
import base64

def compress_string(s: str) -> str:
    compressed = gzip.compress(s.encode('utf-8'))
    return base64.b64encode(compressed).decode('utf-8')

def decompress_string(compressed_str: str) -> str:
    decompressed = gzip.decompress(base64.b64decode(compressed_str))
    return decompressed.decode('utf-8')

def print_usage():
    print("Usage: compress.py [comp|decomp] string_to_process")
    print("Example: compress.py comp 'hello world'")
    sys.exit(1)

if __name__ == "__main__":
    if len(sys.argv) != 3:
        print_usage()
    
    command = sys.argv[1].lower()
    input_string = sys.argv[2]
    
    try:
        if command == 'comp':
            result = compress_string(input_string)
            print(result)
        elif command == 'decomp':
            result = decompress_string(input_string)
            print(result)
        else:
            print_usage()
    except Exception as e:
        print(f"Error: {str(e)}", file=sys.stderr)
        sys.exit(1)
        
```
![alt](https://www.github.com/rogercuddy/worvbase/wiki/images/temp1.jpg)
