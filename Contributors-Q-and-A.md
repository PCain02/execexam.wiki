# Contributors Q and A

This is a page to put common questions and answers for contributors

**Q1) How do I set up a local version of Execexam?**

**A1)** 

Steps:

1. Clone your fork of the execexam repo 
2. Go to the repo you are testing execexam in (solution repo) and delete the current poetry.lock
3. Update your pyproject.toml (in the solution repo) file to lead to the path for our execexam you cloned
4. Poetry Install in test directory
5. Put a `print` statement in main of your execexam fork and run `poetry run execexam . tests/` (you should get the print statement)

**Q2) How do I tag my releases?**