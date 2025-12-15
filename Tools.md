`llama.qtcreator` offers to the assistant the following tools:

| # | Function (tool) | What it does |
|---|-----------------|--------------|
| 1 | **ask_user** | Prompt you for clarification or additional input and wait for your reply. |
| 2 | **build_project** | Invoke Qt Creator’s build system on a given *.pro*, *.qmlproject* or *CMakeLists.txt* file. |
| 3 | **create_directory** | Make a new folder inside the workspace (or the generic projects folder). |
| 4 | **edit_file** | Create, replace, insert, delete, or completely remove a file; also edit specific line ranges. |
| 5 | **list_issues** | Retrieve the current list of compiler / linter errors and warnings that Qt Creator knows about. |
| 6 | **list_project_files** | List every source/header/resource file that belongs to a particular Qt project file. |
| 7 | **open_project** | Open a Qt project file so that subsequent operations (build, list‑issues, etc.) act on it. |
| 8 | **python** | Run a short piece of Python code in a sandbox and get the result back. |
| 9 | **read_file** | Read a portion (or the whole) of a file, line‑by‑line, up to 250 lines at a time. |
| 10 | **regex_search** | Perform a fast, regex‑based search across the code base and return matching file‑line snippets. |
| 11 | **run_project** | Execute the built Qt application and capture its standard output. |
