# Getting Started

Welcome to the Getting Started guide for Brain Spark, your AI-powered tutor! In this guide, we will walk you through the steps to install and set up Brain Spark on your local machine.

---

## Prerequisites

Before installing Brain Spark, ensure that you have the following software installed on your system:

1. **Python**: Brain Spark requires Python version 3.8 or higher. Download the latest version of Python from the [official website](https://www.python.org/downloads/).
2. **Git**: We recommend using Git to clone the Brain Spark repository. You can download Git from the [official website](https://git-scm.com/downloads).

---

## Installation

Follow these steps to install Brain Spark on your local machine:

1. **Clone the repository**: Open a terminal or command prompt and run the following command to clone the Brain Spark GitHub repository:

   ```bash
   git clone https://github.com/manuelp0116/AI-Tutor-sdev220-.git
   ```

   This command will create a new folder called `AI-Tutor-sdev220-` in your current directory, containing the source code of the Brain Spark project.

2. **Navigate to the project folder**: Change your working directory to the newly cloned repository:

   ```bash
   cd AI-Tutor-sdev220-
   ```

3. **Create a virtual environment (optional but recommended)**: We recommend creating a virtual environment to manage dependencies for Brain Spark. Run the following command to create a new virtual environment:

   ```bash
   python -m venv venv
   ```

   Activate the virtual environment by running:

   - On Windows:

     ```bash
     .\venv\Scripts\activate
     ```

   - On macOS and Linux:

     ```bash
     source venv/bin/activate
     ```

   You should see `(venv)` at the beginning of your terminal prompt, indicating that the virtual environment is active.

4. **Install dependencies**: Install the required packages for Brain Spark by running the following command:

   ```bash
   pip install -r requirements.txt
   ```

   This command will install all necessary dependencies listed in the `requirements.txt` file.

Congratulations! You have successfully installed Brain Spark on your local machine. Proceed to the [Usage](https://github.com/manuelp0116/AI-Tutor-sdev220-/wiki/usage) page to learn how to interact with your AI tutor and explore its features.