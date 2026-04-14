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

# Task 2

🔐 Full Working Process of Password Manager
🟢 Step 1: Install Required Library

In Colab, first run:

!pip install cryptography

👉 This installs the encryption library used for AES-256 security

🟢 Step 2: Run the Main Code
Execute the full Python code cell
Program will start like:
🔐 PASSWORD MANAGER (COLAB VERSION)
Enter Master Password:

🟢 Step 3: Enter Master Password
This is your main key
Used to:
Encrypt data
Decrypt data

🟢 Step 4: Menu Options Appear
1. Add Entry
2. Get Entry
3. List Entries
4. Delete Entry
5. Exit
🔄 Detailed Flow of Each Operation
