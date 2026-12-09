# Problem 3: Resolving the Missing `sklearn` Error in KNIME

**Student Name:** Osama Ahmed Al-Ahdal  
**Student ID:** 671431028  
**Course:** Artificial Intelligence Fundamentals  

---

## Explanation

The error `ModuleNotFoundError: No module named 'sklearn'` means the Python environment used by KNIME cannot find the **scikit-learn** package. This can happen when KNIME uses the `base` environment or a different Python installation instead of the project's `aiml_env` environment. The package may also be missing from `aiml_env` itself.

### Steps to Resolve the Issue:

1. Open **Preferences → KNIME → Conda** and check that the Anaconda or Miniconda installation path is correct.
2. Activate `aiml_env` in a terminal and install the missing package if needed, for example with `conda install scikit-learn`.
3. Add a **Conda Environment Propagation** node before the **Python Script** node, and select `aiml_env`.
4. Connect the propagated environment to the Python Script node using the flow-variable connection, and make sure the node uses that environment.
5. Run the Python Script node again. A simple test is `import sklearn`.

*Note: Some KNIME versions have different Python environment settings, so the menu names may vary.*
