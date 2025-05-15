### Create a remote repo
* On github.com, make a new rep (WITHOUT A README)
* Go to Code->SSH and copy the https://github.com/AJ-Work-Smoothie/Notebook.git
### Initialize the repo
* cd path/to/your/project
* `git init`
### Stage and commit everything
* `git add .`
* `git commit -m "First Commit Message"`
### Connect Github & push
* `git branch -M main`
* `git remote add origin <ssh address>`
* `git push -u origin main`
##### If it doesn't upload, it's because you already have file. Erase them and force upload with `--force` as an arg on `git push`