# 🛠️ Environment Setup Guide

Follow these steps to initialize the project directory, configure the virtual environment, and link the Jupyter kernel for local development.

---

### 📋 1. Running the Automated Setup Script

The `setup_env.ps1` PowerShell script automates the workspace setup. It builds the directory tree (`data/`, `src/`, `notebooks/`), provisions a `.venv`, dynamically checks for **CUDA** to install the correct **PyTorch** version (falling back to CPU if absent), and registers the Jupyter kernel.

**Step-by-step Execution:**

1. Open **PowerShell** within the root of your project directory.
2. If your system blocks local script executions, bypass the execution policy by running:
   ```powershell
   Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy Bypass
3. Execute the automated setup script:
        .\setup_env.ps1

📓 2. Selecting the Workspace Kernel in VS Code

Once the script finishes building the environment, you must map your VS Code notebook interface to the newly minted .venv.

    Launch your Jupyter Notebook (.ipynb) inside VS Code.

    Locate the Kernel Selector in the top-right corner of the IDE.

    Choose the kernel environment alias: env.

    💡 Troubleshooting: If the env kernel does not populate in the dropdown menu, simply reload your VS Code window (Ctrl + R or Cmd + R) to force an environment refresh.
     Gemini said

Here is the exact code block you can copy. It is written in Markdown, which is the standard language for GitHub README.md files.

Click the "Copy" button at the top right of the black box below, and paste it directly into your GitHub file:
Markdown

# 🛠️ Environment Setup Guide

Follow these steps to initialize the project directory, configure the virtual environment, and link the Jupyter kernel for local development.

---

### 📋 1. Running the Automated Setup Script

The `setup_env.ps1` PowerShell script automates the workspace setup. It builds the directory tree (`data/`, `src/`, `notebooks/`), provisions a `.venv`, dynamically checks for **CUDA** to install the correct **PyTorch** version (falling back to CPU if absent), and registers the Jupyter kernel.

**Step-by-step Execution:**

1. Open **PowerShell** within the root of your project directory.
2. If your system blocks local script executions, bypass the execution policy by running:
   ```powershell
   Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy Bypass

    Execute the automated setup script:
    PowerShell

    .\setup_env.ps1

📓 2. Selecting the Workspace Kernel in VS Code

Once the script finishes building the environment, you must map your VS Code notebook interface to the newly minted .venv.

    Launch your Jupyter Notebook (.ipynb) inside VS Code.

    Locate the Kernel Selector in the top-right corner of the IDE.

    Choose the kernel environment alias: env.

    💡 Troubleshooting: If the env kernel does not populate in the dropdown menu, simply reload your VS Code window (Ctrl + R or Cmd + R) to force an environment refresh.

✅ 3. Verifying Installation & Runtime

To validate that PyTorch, solo-learn, and your workspace dependencies are successfully bound to the notebook runtime, run this test cell inside your Jupyter Notebook:
import torch
import solo_learn

print(f"✅ PyTorch version: {torch.__version__}")
print(f"⚙️ CUDA hardware acceleration available: {torch.cuda.is_available()}")
print("🚀 solo-learn library imported successfully!")

If the output displays successfully without module path errors, your local sandbox is live and ready for training pipelines.
---

### 🚀 Our Interactive Next Step:
