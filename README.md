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



# Task 3: Web Scraper with Proxy Rotation – Process
 
🔹 1. Problem Understanding
Websites block bots using:
IP tracking
Rate limiting (429 error)
CAPTCHAs

Goal: Build a scraper that avoids detection and extracts data reliably
🔹 2. System Architecture Overview

The system is divided into modules:

Proxy Manager
Request Handler
CAPTCHA Solver
Data Extractor
Retry & Stealth System


🔹 3. Step-by-Step Working Process
🟢 Step 1: Proxy Collection & Management
Collect proxies (free/paid)
Store them in a proxy pool
Check:
Speed (latency)
Availability
Remove or blacklist bad proxies

👉 Output: Valid rotating proxy list

🟢 Step 2: Request Initialization
Select:
Random proxy
Random User-Agent
Create HTTP request using requests

👉 This helps mimic real users

🟢 Step 3: Send Request via Proxy
Request sent like:
requests.get(url, proxies=proxy, headers=headers)
Website sees:
Different IP
Different browser

👉 Reduces chance of blocking

🟢 Step 4: Response Handling
Check response:
✅ 200 → Success
❌ 403 → Blocked
❌ 429 → Too many requests
If failed:
Retry using new proxy
🟢 Step 5: CAPTCHA Detection
Check if page contains:
“captcha”
“verify you are human”

👉 If detected:

Send CAPTCHA to solving API (e.g., 2Captcha)
Get solution token
🟢 Step 6: CAPTCHA Solving
Workflow:
Send CAPTCHA image/sitekey
Wait for solution
Resubmit request with solution

👉 Bypasses bot protection

🟢 Step 7: Data Extraction
Use BeautifulSoup
soup = BeautifulSoup(html, "html.parser")
Extract:
Title
Price
Links

👉 Convert into structured format (JSON/CSV)

🟢 Step 8: Retry Mechanism (Resilience)
If request fails:
Retry automatically
Use exponential backoff

👉 Example:

1st retry → wait 2 sec
2nd retry → wait 4 sec
3rd retry → wait 8 sec
🟢 Step 9: Proxy Blacklisting
If proxy fails multiple times:
Remove from pool

👉 Improves success rate

🟢 Step 10: Stealth Optimization
Add:
Random delays
Header rotation
Session handling

👉 Mimics human behavior

🟢 Step 11: Data Storage
Save output:
JSON
CSV
Database

Example:

{
  "title": "Product Name",
  "price": "500"
}
