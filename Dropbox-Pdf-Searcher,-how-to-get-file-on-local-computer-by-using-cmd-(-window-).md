Welcome to the dropbox-pdf-searcher wiki!

download all files from the GitHub repository sheetforscript-ops/dropbox-pdf-searcher  using the command line, you can follow these steps:


**# 🧰 Prerequisites**

Ensure you have the following installed:

Git: For cloning the repository.

Python 3: To run the script.

pip: Python's package installer.

_**_# 📥 Step 1: Clone the Repository_**_

Open your terminal and run: 
git clone https://github.com/sheetforscript-ops/dropbox-pdf-searcher.git
cd dropbox-pdf-searcher

**# 📦 Step 2: Install Dependencies**

pip install -r requirements.txt

pip install -r requirements.txt

**# 🔐 Step 3: Configure Dropbox Access**

Create a Dropbox App to obtain your API credentials:

Visit the Dropbox App Console
.

Choose "Scoped access" and "Full dropbox" permissions.

Once created, note down the App key and App secret.

Run the script to authenticate:

python dropbox_helper.py

Follow the prompts to authorize and obtain an access token.

**# **# 🗂️ Step 4: List and Download PDFs****

Run the script to list and download PDF files:
python main.py

This will display a list of PDFs stored in your Dropbox.

To download a specific PDF:

python dropbox_helper.py download <file_id>


Replace <file_id> with the ID of the PDF you wish to download.

**# 🧪 Optional: Search PDFs by Keyword**

To search for a keyword within your PDFs:

python pdf_search.py <keyword>


Replace <keyword> with your search term.

**# 📌 Notes**

Ensure your Dropbox account has the necessary permissions for the app.

For batch downloading or advanced features, consider modifying the scripts or using Dropbox's API directly.

If you encounter issues, refer to the repository's [README.md](https://github.com/sheetforscript-ops/dropbox-pdf-searcher/blob/main/README.md)
 for detailed instructions and troubleshooting.

If you need assistance with automating downloads or integrating this with other tools, feel free to ask!
Email on - sheetforscript@gmail.com



