# Problem 1: Why Keep Conda Environments Separate?

**Student Name:** Osama Ahmed Al-Ahdal  
**Student ID:** 671431028  
**Course:** Artificial Intelligence Fundamentals  

---

## Explanation

Using separate Conda environments helps keep Python projects organized. Different projects can need different versions of Python and its libraries. If we install all packages in the default `base` environment, updating one package may cause another project to stop working. Creating a dedicated environment such as `aiml_env` keeps the packages for an AI project separate and reduces these conflicts.

We can also export the packages and versions to an `environment.yml` file. Other students or the instructor can use this file to create a similar environment on their computers. This makes sharing and running the project easier.
