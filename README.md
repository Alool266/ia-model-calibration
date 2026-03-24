# 🚀 Enterprise AI Project Starter Template

This is a standardized initialization framework designed to serve as a robust foundation for building modern AI and Machine Learning projects in Python. 

The workspace setup is optimized for **Windows Native** development using **Visual Studio Code**, but the architecture can be easily ported to Linux/macOS by replacing the script triggers with Bash equivalents.

---

### 📋 Project Setup Workflow

To get your development workspace running smoothly, follow these steps in order:

1. **Hardware Acceleration (Optional):** Follow the instructions in `cuda_installation_guide.md` to configure NVIDIA CUDA and GPU drivers for local compute.
2. **Execution Permissions:** Review `init.md` for environment setup instructions and PowerShell execution policy workarounds.
3. **Automated Workspace Setup:** Run the `setup_env.ps1` script using **PowerShell (Run as Administrator)** to auto-generate the folder structure, provision the virtual environment (`.venv`), install dependencies, and register Jupyter kernel bindings.
4. **Validation Test:** Execute `test_imports.py` to verify that all core neural network libraries and workspace modules are correctly functional.

---

### ⚠️ Critical Architecture Note

> **❌ Avoid WSL (Windows Subsystem for Linux) Path Mounting:** When mounting native Windows paths through `/mnt` in WSL, virtual environment binaries (`.venv`) can fail to bind correctly or corrupt symlinks. 
>
> **✅ Best Practice:** It is highly recommended to run standard PowerShell in **Administrator Mode on native Windows** to ensure flawless environment isolation and fast file indexing.

---