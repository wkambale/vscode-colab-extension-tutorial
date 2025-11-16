# Mastering the VS Code Google Colab Extension: Tutorial Code

![VS Code with Colab](https://i.imgur.com/your-placeholder-image.png) <!-- Placeholder for a banner image -->

This repository contains the official source code and Jupyter notebooks for the "From Local to Cloud: A Developer's Guide to Mastering the VS Code Colab Extension" tutorial.

Here, you'll find practical, hands-on examples that demonstrate how to leverage Google Colab's powerful GPU runtimes directly within your local Visual Studio Code environment.

## 🚀 Getting Started

To use these notebooks, you will need to set up the Google Colab extension in VS Code.

### Prerequisites
1.  **Visual Studio Code**: Ensure you have the latest version installed.
2.  **Google Colab Extension**: Install the [official Google Colab extension](https://marketplace.visualstudio.com/items?itemName=Google.colab) from the VS Code Marketplace. The extension will automatically install its dependency, the official **Jupyter** extension.

### Instructions
1.  **Clone the Repository**:
    ```bash
    git clone https://github.com/your-username/vscode-colab-extension-tutorial.git
    cd vscode-colab-extension-tutorial
    ```

2.  **Open in VS Code**:
    Open the cloned repository folder in Visual Studio Code.

3.  **Open a Notebook**:
    Click on either of the `.ipynb` files in the VS Code Explorer.

4.  **Connect to a Colab Runtime**:
    - In the top-right corner of the notebook, click **Select Kernel**.
    - Choose **Select Another Kernel...** -> **Colab**.
    - Sign in with your Google Account and create a **New Colab Server**.
    - **Important**: Make sure to select a **GPU** hardware accelerator when prompted. Both notebooks require a GPU to run.

5.  **Run the Cells**:
    You can now run the cells in each notebook sequentially to see the results.

---

##  notebooks

This repository includes two tutorial notebooks:

### 1. `01-gpu-data-analysis-rapids.ipynb`
This notebook demonstrates how to perform high-speed data analysis on a large dataset using the **RAPIDS cuDF** library. It showcases how a task that is slow on a CPU can be completed in milliseconds by leveraging a Colab GPU.

**Key Learnings:**
- Enabling the `cudf.pandas` accelerator.
- Loading and processing over 3 million rows of data instantly.
- Performing a complex `groupby` aggregation on the GPU.

### 2. `02-creative-ai-stable-diffusion.ipynb`
This notebook walks you through the process of generating AI art using the **Stable Diffusion** model. It shows how you can run powerful, memory-intensive generative AI models without needing a high-end local GPU.

**Key Learnings:**
- Installing and setting up the Hugging Face `diffusers` library.
- Loading a pre-trained text-to-image model onto a Colab GPU.
- Generating and displaying a high-quality image from a text prompt directly in VS Code.

---

## 💡 Learn More

For a full explanation of this code and a step-by-step guide, please refer to the full tutorial article [**[Link to your article here]**].

## Contributing

Feel free to open an issue or submit a pull request if you have suggestions for improvements or find any bugs.
