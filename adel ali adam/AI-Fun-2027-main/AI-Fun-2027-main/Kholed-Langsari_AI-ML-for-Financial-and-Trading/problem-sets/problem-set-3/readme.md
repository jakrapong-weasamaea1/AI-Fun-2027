# Problem Set 3: Environment Setup – Installing and Configuring KNIME and Anaconda

**Student Name:** __________________

## Part 1: Installing and Configuring Anaconda

### 1. Installation and Verification

Anaconda is a Python distribution used for data science and machine learning. It provides tools to manage Python environments and packages.

**Verification Command:**

```bash
conda --version
```

**Result:** To be completed after installation.

**Screenshot:** To be added.

### 2. Create a Dedicated Environment

Create a separate environment named `aiml_env` using Python 3.11.

```bash
conda create -n aiml_env python=3.11
conda activate aiml_env
```

This environment keeps machine learning packages separate from other Python projects.

### 3. Install Core ML Packages

Install the required packages:

```bash
conda install numpy pandas scikit-learn matplotlib jupyterlab
```

These packages are used for:
- NumPy: Numerical calculations.
- Pandas: Data analysis.
- Scikit-learn: Machine Learning.
- Matplotlib: Creating charts.
- JupyterLab: Writing and running Python code.

**Python Verification Code:**

```python
import numpy
import pandas
import sklearn
import matplotlib

print("NumPy:", numpy.__version__)
print("Pandas:", pandas.__version__)
print("Scikit-learn:", sklearn.__version__)
print("Matplotlib:", matplotlib.__version__)
```

**Screenshot:** To be added after execution.

### 4. Export Environment

Use this command to export the environment settings:

```bash
conda env export --from-history > environment.yml
```

The `environment.yml` file helps other users create the same Python environment.

**Deliverable:** environment.yml

---

## Part 2: Installing and Configuring KNIME

### 1. Install KNIME

KNIME Analytics Platform is a visual tool used for data analysis and machine learning without writing much code.

A separate workspace named `KNIME_AIML_Workspace` will be created.

**Screenshot:** To be added after installation.

### 2. Install Essential Extensions

The following extensions are required:

1. KNIME Python Integration.
2. KNIME Statistics Nodes.

These extensions allow users to connect Python with KNIME and perform data analysis.

**Screenshot:** To be added after installation.

---

## Part 3: Integrating Anaconda with KNIME

### 1. Configure Conda in KNIME

Open KNIME Preferences and select the Conda settings.

Set the Anaconda installation path and select the `aiml_env` environment.

This allows KNIME to use the Python environment created in Anaconda.

**Screenshot:** To be added after configuration.

### 2. Build a Verification Workflow

Create a workflow named `PS3_Setup_Check`.

The workflow contains three main nodes:

**1. Table Creator**

Create a sample dataset with five rows and two numerical columns.

**2. Python Script**

Use Python and Pandas to calculate the sum of the two columns.

**Example Python Code:**

```python
import pandas as pd

df = input_table.copy()

df["Total"] = df["Number 1"] + df["Number 2"]

output_table = df
```

**3. Table View**

Display the final table with the new Total column.

**Expected Output Example:**

| Number 1 | Number 2 | Total |
|---:|---:|---:|
| 10 | 20 | 30 |
| 15 | 25 | 40 |
| 5 | 10 | 15 |
| 30 | 20 | 50 |
| 12 | 8 | 20 |

**Screenshot:** To be added after running the workflow.

**Deliverable:** PS3_Setup_Check.knwf

---

## Part 4: Conceptual Understanding and Troubleshooting

### Question 1: Environment Isolation

Installing all packages in the base environment is not a good practice because different projects may need different package versions. This can cause conflicts. The `environment.yml` file helps other users create the same environment with the required packages.

### Question 2: Low-Code vs. Code-Based Tools

KNIME is a visual tool that uses nodes to build workflows. Python and JupyterLab use code to perform tasks.

KNIME is better for visual data workflows and connecting different tools. Python is better when writing custom algorithms or performing complex calculations.

### Question 3: Troubleshooting Scenario

The most likely problem is that KNIME is using a different Python environment from the terminal.

To fix this problem:

1. Open KNIME Preferences.
2. Go to KNIME Python Integration and Conda settings.
3. Select the `aiml_env` environment.
4. Make sure `scikit-learn` is installed in that environment.
5. Restart KNIME and run the Python Script node again.

---

## Conclusion

This project helps students prepare a machine learning environment using Anaconda and KNIME. Anaconda manages Python packages and environments, while KNIME provides a visual way to build data workflows.

Connecting both tools makes machine learning projects easier to organize, develop, and reproduce.
