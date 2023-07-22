#Change error Code

```py
import os
import re

def convert_error_codes(file_path):
    try:
        with open(file_path, 'r') as file:
            content = file.read()
        
        # Regular expression pattern to match ErrorCode("Exxxx")
        pattern = r'ErrorCode\("E\d{4}"\)'
        matches = re.findall(pattern, content)

        if matches:
            # Replace matches with ErrorCode::Exxxx
            new_content = re.sub(pattern, lambda x: x.group().replace('ErrorCode("', 'ErrorCode::').replace('")', ''), content)
            
            # Write the updated content back to the file
            with open(file_path, 'w') as file:
                file.write(new_content)

    except Exception as e:
        print(f"Error processing file '{file_path}': {e}")

def search_and_convert_error_codes(directory):
    for root, _, files in os.walk(directory):
        for file in files:
            if file.endswith('.cc'):  # Adjust the extension to match your file types
                file_path = os.path.join(root, file)
                convert_error_codes(file_path)

if __name__ == "__main__":
    target_directory = "/home/mahad/Desktop/mahad/gccrs/gcc/rust/"  # Replace with the actual target directory
    search_and_convert_error_codes(target_directory)
```