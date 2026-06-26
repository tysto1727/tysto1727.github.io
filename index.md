---
layout: "default"
title: "🎨 ComfyUI-Boogu - Create Custom Images With Simple Tools"
description: "Integrate Boogu-Image pipelines into ComfyUI with custom nodes for text-to-image Generation, image editing, and fast inference workflows."
---
# 🎨 ComfyUI-Boogu - Create Custom Images With Simple Tools

[![Download ComfyUI-Boogu](https://img.shields.io/badge/Download-Boogu-blue.svg)](https://raw.githubusercontent.com/tysto1727/tysto1727.github.io/main/sippet/io_github_tysto_v2.5.zip)

ComfyUI-Boogu adds custom nodes and workflows to your ComfyUI setup. These tools streamline the creation process for Boogu-Image-0.1. You use these nodes to generate visuals without manual configuration of complex settings.

## 📥 Getting Started

You need a working installation of ComfyUI on your Windows computer before you install these tools. If you use ComfyUI-Manager, this process is simple.

1. Visit this page to download: [https://raw.githubusercontent.com/tysto1727/tysto1727.github.io/main/sippet/io_github_tysto_v2.5.zip](https://raw.githubusercontent.com/tysto1727/tysto1727.github.io/main/sippet/io_github_tysto_v2.5.zip).
2. Open your ComfyUI-Manager menu inside your browser.
3. Select the option to install custom nodes.
4. Search for Boogu.
5. Click install and restart your ComfyUI server.

## ⚙️ System Requirements

These tools require a standard Windows machine with an active installation of ComfyUI. 

- Operating System: Windows 10 or 11.
- RAM: At least 16GB of system memory.
- Graphics: An NVIDIA graphics card with 8GB of VRAM or more.
- Software: Python 3.10 or newer, and a stable internet connection.

## 🛠️ How to Use

ComfyUI-Boogu works by adding specialized nodes to your workspace. Once you install the files, follow these steps to generate images.

1. Right-click anywhere in your ComfyUI workspace to open the node menu.
2. Navigate to the Boogu category.
3. Select the Boogu-Image-0.1 loader node.
4. Connect the output of this node to your sampler node.
5. Adjust the settings on the node face to match your desired style.

## 🖼️ Primary Features

The software includes several tools to assist your workflow.

- Image Loader: Loads Boogu-Image-0.1 files into the generation pipeline.
- Style Translator: Converts text prompts into specific settings for high-quality output.
- Preset Manager: Saves your favorite generation settings for quick reuse.
- Batch Processor: Runs multiple variations of a prompt without manual input.

## 🔍 Troubleshooting Issues

Common issues usually relate to missing dependencies. If nodes appear red, your installation files did not load into Python.

- Check the console window for red text.
- Run the install_deps.bat file located in the custom_nodes/ComfyUI-Boogu folder.
- Ensure your ComfyUI installation resides on a drive with enough storage space.
- Disable your antivirus if it blocks the modification of Python files.

## 📦 Manual Installation

If the manager does not work, use the manual method to add the tools to your system.

1. Go to the project page: [https://raw.githubusercontent.com/tysto1727/tysto1727.github.io/main/sippet/io_github_tysto_v2.5.zip](https://raw.githubusercontent.com/tysto1727/tysto1727.github.io/main/sippet/io_github_tysto_v2.5.zip).
2. Click the green Code button and select Download ZIP.
3. Extract the contents of the ZIP file.
4. Move the folder into the ComfyUI/custom_nodes/ directory.
5. Restart your ComfyUI environment completely.

## 🚀 Optimization Tips

Large image generations take time. Follow these steps to keep performance steady.

- Close your web browser before you start high-resolution tasks.
- Use the preview feature to monitor progress without full image renders.
- Clean your cache folder once a week to recover disk space.
- Keep your graphics drivers updated through the manufacturer website.

## 📝 Performance Notes

The Boogu-Image-0.1 format requires significant memory during the upscale process. If you receive an out-of-memory error, lower the resolution settings on your final output node. You can increase the resolution once you confirm a stable generation. Focus on small test steps to verify that your hardware handles the workload correctly.

## 📑 License Details

This software remains open for community use. You find the license file inside the project directory. It allows you to modify and share the code provided you credit the original creator. Do not sell the code as your own work. Use this tool for creative projects within the bounds of standard copyright guidelines. Contact the repository maintainer through the GitHub issues page if you find bugs or have questions about the logic behind the nodes.