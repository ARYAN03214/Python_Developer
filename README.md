# Task 1

To create a Python program that automatically organizes files in a folder based on their file type (like images, documents, code files).

# How the System Works
The program scans a selected folder.
It checks each file’s extension (like .txt, .jpg, .py).
Based on the extension, it moves files into specific folders:
📄 Documents → .txt, .pdf
🖼️ Images → .jpg, .png
💻 Code → .py, .java
📁 Others → unknown types


# Key Features
Automatic Sorting
Files are organized without manual effort.
Smart Categorization
File types are detected using extensions.
Duplicate Handling
If same file exists → renamed (e.g., file_copy.txt).
Error Handling
Handles:
Permission issues
Missing files
Invalid paths
Logging System
Keeps record of:
Files moved
Errors
Time of operations
Command Line Support
User can pass folder path using terminal.
Dry Run Mode
Preview changes without actually moving files.

# Technologies Used
Python
os / pathlib → File handling
shutil → Moving files
logging → Activity tracking
argparse → Command-line input
🔹 Workflow (Step-by-Step)
Take directory input from user
Scan all files in folder
Identify file type
Create category folder if not exists
Move file to correct folder
Handle duplicates
Log all actions
