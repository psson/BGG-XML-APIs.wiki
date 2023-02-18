To be able to easily find what needs to be done commenting should be searchable.  

# Comment format

All comments with todo info should have "TODO:" at the start of the row to facilitate search  
Work that extent throughout the project should have keywords appended, for example TODO comments regarding the configuration files should have BGGConfig appended so as to be able to search for "TODO: BGGConfig" to find all those places in the code.  

# ChatGPT answer regarding comments

How can I get Visual Studio Code to display all rows beginning with a specific comment in a list

Visual Studio Code has several features that can help you display specific rows in a list based on a particular comment. Here are a few steps you can follow to achieve this:

Open the file containing the list in Visual Studio Code.

In the search bar at the top of the editor, click the "Toggle Search" button or press the "Ctrl+Shift+F" (Windows, Linux) or "Cmd+Shift+F" (macOS) keyboard shortcut to open the search panel.

In the search panel, enter the comment that you want to filter the list by in the "Find" field. For example, if your comment is "# TODO:", enter "# TODO:" (without the quotes).

Click the "Enter" button or press the "Enter" key to perform the search.

Visual Studio Code will display a list of all the rows in the file that contain the specified comment. You can navigate through the list using the up and down arrow keys.

To highlight all the rows that contain the comment in the editor, click the "Find All" button or press the "Alt+Enter" (Windows, Linux) or "Option+Enter" (macOS) keyboard shortcut.

To collapse all other rows and show only the ones that contain the comment, click the "Collapse All" button or press the "Ctrl+K Ctrl+0" (Windows, Linux) or "Cmd+K Cmd+0" (macOS) keyboard shortcut.

By following these steps, you should be able to display all rows beginning with a specific comment in a list in Visual Studio Code.

I understand, but what I want to do is to have a list predefined searches

To perform predefined searches for a list of text strings, you can use the "Search" feature in Visual Studio Code. Here are the steps to create and use predefined searches:

Open Visual Studio Code and create a new file called "searches.code-search".

Open the "searches.code-search" file and add the text strings you want to search for, one string per line. For example:

python
Copy code
\# TODO:
\# FIXME:
\# BUG:
Save the file.

Open the folder or workspace that contains the files you want to search in Visual Studio Code.

Press "Ctrl+Shift+F" (Windows, Linux) or "Cmd+Shift+F" (macOS) to open the "Find in Files" panel.

In the "Find" input field, enter "@searches.code-search".

Press Enter to start the search.

Once the search is complete, you can view the results in the "Search Results" panel. The results will display all occurrences of the text strings in the "searches.code-search" file.

To navigate to a specific occurrence of a text string, double-click on the search result.

By following these steps, you can create and use predefined searches for a list of text strings in Visual Studio Code. This can be a useful technique for quickly searching for multiple text strings across many files in a project.




Andreas Pettersson
where should i save the searches.code-search file
You can save the searches.code-search file anywhere in your project's folder or in any folder that is included in your workspace. It is recommended to save it in the root directory of your project or in a separate folder called searches or config.

To make sure that the searches.code-search file is included in your search, make sure that the folder where the file is saved is included in the workspace. You can add a folder to your workspace by selecting "Add Folder to Workspace" from the File menu in Visual Studio Code.

Once you have added the folder containing the searches.code-search file to your workspace, you can use the "@" symbol followed by the file name (including the extension) to search for the predefined text strings in all files in your workspace. For example, if you saved the searches.code-search file in a folder called "config", you would enter "@config/searches.code-search" in the search field to search for the predefined text strings.