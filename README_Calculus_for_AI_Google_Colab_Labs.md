# Calculus for AI --- Google Colab Labs

## README: How to use the 20 practical notebooks in Google Colab

**Book:** *Calculus for AI: An Intuitive and Practical Guide to the
Mathematics Behind Machine Learning and Deep Learning*\
**Author:** Satya Sekhar Das Mandal

This README explains how to open, run, save and troubleshoot the
companion Jupyter notebooks in **Google Colab**.

------------------------------------------------------------------------

## 1. What is included?

The companion material consists of 20 individual `.ipynb` notebooks.
Each notebook contains explanations, mathematical formulations,
executable Python code, plots, experiments and practical exercises.

  -----------------------------------------------------------------------
                                       Lab Subject
  ---------------------------------------- ------------------------------
                                        01 Learning problem and why AI
                                           needs calculus

                                        02 Mathematical foundations and
                                           notation

                                        03 Graphs, slope and rate of
                                           change

                                        04 Limits and the derivative

                                        05 Derivative rules

                                        06 Chain rule and composite
                                           functions

                                        07 Partial derivatives and
                                           multivariable functions

                                        08 Gradients and gradient descent

                                        09 Linear regression from a
                                           calculus perspective

                                        10 Logistic regression and the
                                           sigmoid function

                                        11 Loss functions, cross-entropy
                                           and softmax

                                        12 Neural networks and
                                           backpropagation

                                        13 Curvature, second derivatives
                                           and Hessians

                                        14 Automatic differentiation and
                                           PyTorch

                                        15 Integrals, probability and
                                           expected value

                                        16 Calculus behind transformers
                                           and attention

                                        17 Diffusion models, score
                                           functions and reinforcement
                                           learning

                                        18 Numerical computing, stability
                                           and gradient diagnostics

                                        19 Hands-on Python labs /
                                           practical work as organised in
                                           the book

                                        20 Capstone: build, train,
                                           evaluate and explain an
                                           end-to-end learning model
  -----------------------------------------------------------------------

**Note:** Use the actual notebook filenames supplied with your lab
package as the definitive lab-to-file mapping. The notebook title at the
top of each file identifies its subject.

------------------------------------------------------------------------

## 2. What you need

-   A Google account.
-   A modern web browser.
-   Internet access.
-   The downloaded `.ipynb` notebook files.
-   No local Python installation is required.

Open Google Colab:

**https://colab.research.google.com/**

Google Colab runs Jupyter notebooks in a hosted environment. You can
execute Python code without installing Python or Jupyter on your
computer.

------------------------------------------------------------------------

## 3. Open a notebook in Google Colab

Repeat these steps for each lab:

1.  Download the required `.ipynb` file to your computer.
2.  Open **https://colab.research.google.com/**.
3.  Select **File → Upload notebook**.
4.  Choose the downloaded `.ipynb` file.
5.  Wait for the notebook to open.
6.  If prompted, connect to a hosted runtime by clicking **Connect** in
    the top-right corner.

Alternative: from the Colab welcome screen, choose the **Upload** tab
and select the notebook file.

The notebook is now open in Colab. You do not need to convert the file
or copy its code into a new notebook.

------------------------------------------------------------------------

## 4. Understand the notebook layout

A notebook contains two main cell types:

-   **Text / Markdown cells:** explanations, equations, instructions and
    exercises. These are not Python commands.
-   **Code cells:** executable Python code. They display an output area
    after execution.

Read the explanatory text before running the code that follows it.
Plots, printed results and model outputs appear below the relevant code
cell.

Some notebooks use a sequence of code cells where later cells depend on
variables created earlier. For that reason, the safest approach is to
run cells from top to bottom.

------------------------------------------------------------------------

## 5. Run the notebook

### Run one cell

-   Click inside a code cell.
-   Click the play icon on the left of the cell, or press **Shift +
    Enter**.
-   Colab executes the cell and moves to the next one.

### Run the complete notebook

For a first run, use:

**Runtime → Run all**

Wait for each cell to finish. Some training and plotting cells may take
longer than others.

### Recommended first-run procedure

1.  Open the notebook.
2.  Read its objectives and prerequisites.
3.  Connect to the runtime.
4.  Choose **Runtime → Run all**.
5.  Wait until execution completes.
6.  Review the printed results and graphs.
7.  Return to the exercises and modify the parameters as instructed.
8.  Run the changed cell again and compare the results.

If you change an early cell, rerun the later cells that depend on it. If
the notebook becomes inconsistent, use **Runtime → Restart session**,
then run the notebook again from the top.

------------------------------------------------------------------------

## 6. Select CPU or GPU

Most labs can run on a CPU. A GPU may speed up neural-network training,
but it is not mandatory for every exercise.

To select an accelerator:

1.  Open **Runtime → Change runtime type**.
2.  Under **Hardware accelerator**, select **GPU** if one is available
    and appropriate.
3.  Click **Save**.
4.  Reconnect and run the notebook from the beginning.

Availability of GPUs depends on Google's current Colab limits and
account settings. A GPU option may not always be available.

Several notebooks automatically detect the available device. They may
print `cpu` or `cuda` near the beginning. If a notebook uses CPU, it can
still run; larger training jobs may simply take longer.

Do not assume that every cell will run faster on a GPU. Small examples
and data-preparation tasks can be faster on CPU.

------------------------------------------------------------------------

## 7. Install libraries when required

Many common packages are already available in Colab, including NumPy,
Matplotlib, scikit-learn and PyTorch. Some notebooks may install or
require additional libraries.

If a notebook displays an error such as
`ModuleNotFoundError: No module named 'package_name'`, add a code cell
near the beginning and install the missing package:

``` python
%pip install package_name
```

Replace `package_name` with the exact package named in the error. Then
rerun the affected cells.

For example:

``` python
%pip install numpy matplotlib scikit-learn torch
```

Do not reinstall every package unnecessarily. Installing packages can
take time and may change the runtime environment. If the notebook
already contains a setup cell, run that cell first.

------------------------------------------------------------------------

## 8. Save your work

A Colab notebook can be saved to Google Drive or downloaded to your
computer.

### Save a copy in Google Drive

1.  In Colab, select **File → Save a copy in Drive**.
2.  Colab creates a copy in your Google Drive.
3.  Rename it clearly, for example
    `Calculus_for_AI_Lab_08_My_Work.ipynb`.
4.  Continue working in your copy.

### Download a copy to your computer

Select **File → Download → Download .ipynb**.

You can also download a PDF version through Colab's print workflow, but
the `.ipynb` file is the recommended format for preserving executable
code and cell structure.

### Important: runtime storage is temporary

Files stored only in the Colab runtime may disappear when the runtime is
reset or disconnected. Save notebooks and important outputs to Google
Drive or download them before ending your session.

------------------------------------------------------------------------

## 9. Recommended way to work through all 20 labs

The labs are designed to build knowledge progressively.

-   Work through the labs in numerical order where possible.
-   Read the mathematical explanation before running the implementation.
-   Run every code cell at least once.
-   Inspect every graph and printed result.
-   Change one parameter at a time when experimenting.
-   Record what changed and why you think it changed.
-   Attempt the exercises before reading the suggested answers.
-   Keep a separate saved copy of your completed notebook.

A useful naming convention for your own copies is:

``` text
Calculus_for_AI_Lab_01_Completed.ipynb
Calculus_for_AI_Lab_02_Completed.ipynb
...
Calculus_for_AI_Lab_20_Completed.ipynb
```

For each lab, maintain short notes on: - What concept you learned. -
What the code demonstrated. - What happened when you changed a
parameter. - Any error you encountered and how you resolved it. - Your
answers to the exercises.

------------------------------------------------------------------------

## 10. How to approach the exercises

Exercises are intended to be hands-on. Do not only run the provided
example unchanged.

For each exercise:

1.  Find the exercise heading.
2.  Read the task and identify the variable, function or model to
    change.
3.  Modify the relevant code cell.
4.  Run the cell.
5.  Compare the output with the original result.
6.  Explain the mathematical reason for the difference.
7.  Save your completed notebook.

When an exercise asks you to compare two approaches, keep the data,
random seed and other settings consistent wherever possible. This makes
the comparison more meaningful.

------------------------------------------------------------------------

## 11. Troubleshooting

### A. `ModuleNotFoundError`

A required package is missing.

Try:

``` python
%pip install package_name
```

Then rerun the affected cells.

### B. `NameError: name 'variable' is not defined`

A cell that creates the variable may not have been run, or the runtime
may have restarted.

-   Run the notebook from the top, or
-   Find and rerun the cell that defines the missing variable.

### C. `Runtime disconnected` or session reset

Colab runtimes can disconnect after inactivity or when usage limits are
reached.

1.  Reconnect.
2.  Run the notebook from the beginning.
3.  Reopen files from Drive if required.
4.  Save your work regularly.

Variables held only in memory are lost when the runtime restarts.

### D. GPU is unavailable

Switch to CPU using **Runtime → Change runtime type**. Reduce the number
of training epochs or batch size if necessary. The educational examples
are generally designed to be manageable without a GPU.

### E. A cell is taking a long time

-   Check whether the cell is training a model or generating a plot.
-   Allow the cell time to complete.
-   For experimentation, reduce epochs or dataset size.
-   Avoid repeatedly starting the same training cell before the previous
    execution finishes.

### F. Plot does not appear

Run the plotting cell again. If needed, add:

``` python
%matplotlib inline
```

near the beginning of the notebook.

### G. Results differ from the examples

Small differences can occur because of library versions, hardware,
numerical precision, random seeds and runtime configuration. Check
whether the notebook sets random seeds. Compare the overall behaviour
and learning trend, not only the last decimal place.

### H. `CUDA out of memory`

Switch to CPU or reduce batch size and model size. Restart the runtime
after a memory error if necessary, then run the notebook again.

------------------------------------------------------------------------

## 12. Special note about Lab 20 --- Capstone

Lab 20 builds an end-to-end binary-classification model using a
synthetic two-moons dataset.

The notebook demonstrates:

-   Data generation and train/validation/test splitting.
-   Feature scaling without test-set leakage.
-   Logistic regression implemented from first principles.
-   Analytical gradient verification.
-   PyTorch automatic differentiation.
-   Neural-network training and backpropagation.
-   Model comparison and decision-boundary plots.
-   Accuracy, precision, recall, F1-score and ROC-AUC.
-   Error analysis and learning-rate experiments.

The dataset is synthetic and is generated by the notebook. You do not
need to upload a separate dataset to run the core capstone.

The performance values shown in an example run are illustrative. Your
results may differ if you change the seed, architecture, training
settings or software environment. Do not interpret the synthetic-data
results as evidence of real-world model performance.

------------------------------------------------------------------------

## 13. Best practices

-   **Run top to bottom:** especially when a notebook uses variables
    created in earlier cells.
-   **Save frequently:** keep a copy in Google Drive.
-   **Change one thing at a time:** it makes experiments easier to
    understand.
-   **Keep the original notebook:** make a separate copy before major
    modifications.
-   **Record your environment:** note the runtime type and relevant
    library versions when comparing results.
-   **Avoid sharing sensitive data:** do not upload confidential
    company, customer or personal information to an experimental
    notebook.
-   **Review code before execution:** especially if you add code from
    external sources.
-   **Use test data only for final evaluation:** do not repeatedly tune
    a model against its test set.

------------------------------------------------------------------------

## 14. Quick-start checklist

-   [ ] I have downloaded the `.ipynb` lab file.
-   [ ] I have opened Google Colab.
-   [ ] I have uploaded and opened the notebook.
-   [ ] I have connected to the runtime.
-   [ ] I have read the notebook introduction.
-   [ ] I have run the setup cells.
-   [ ] I have run the notebook from top to bottom.
-   [ ] I have reviewed the plots and outputs.
-   [ ] I have attempted the exercises.
-   [ ] I have saved my completed notebook to Google Drive or downloaded
    it.

------------------------------------------------------------------------

## 15. Useful links

-   **Google Colab:** https://colab.research.google.com/
-   **Colab FAQ:** https://research.google.com/colaboratory/faq.html
-   **Google Colab overview:** https://colab.google/
-   **PyTorch tutorials:** https://pytorch.org/tutorials/
-   **NumPy documentation:** https://numpy.org/doc/
-   **Matplotlib documentation:** https://matplotlib.org/stable/
-   **scikit-learn documentation:** https://scikit-learn.org/stable/

------------------------------------------------------------------------

## Final note

These notebooks are practical companions to *Calculus for AI*. The goal
is not merely to execute Python code, but to understand the mathematics
behind each computation.

As you progress, repeatedly connect:

-   **Derivatives** to sensitivity.
-   **Partial derivatives** to multi-parameter models.
-   **The chain rule** to neural-network backpropagation.
-   **Gradients** to optimisation direction.
-   **Loss functions** to measurable learning objectives.
-   **Numerical stability** to reliable computation.
-   **Evaluation metrics** to evidence of model performance.

Work through the explanations, run the code, experiment with the
exercises and write down your observations. That is how the mathematical
ideas become practical machine-learning skills.
