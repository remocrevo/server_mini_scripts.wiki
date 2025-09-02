# Overview

Visual Studio Code is a free Windows program that helps you work with a code project on your own computer. It includes great tools for viewing and editing code, along with tools for running and testing your changes without having to send them to GitHub and wait 5 minutes for a free server to run them (such as Render.com, which is what we use for this project). Once you've tested and perfected your code changes, VS Code also helps you commit your changes to GitHub so everyone can benefit from your brilliance.

# Setting Up VS Code
- Install from the Microsoft Store app on your Windows computer
- Install Python (3.13?) from MS store
- Test: open command prompt, run: `python -3 --version`
- Create a workspace folder, open VS code, open that folder
- Install Python extension for Visual Studio Code
- Create a virtual environment: https://code.visualstudio.com/docs/python/python-tutorial#_create-a-virtual-environment 
- Connect GitHub: [ https://code.visualstudio.com/docs/sourcecontrol/github](https://code.visualstudio.com/docs/sourcecontrol/github) 
  - Install Git, add to PATH (PortableGit\bin), add VS github extension, restart VS Code, "Publish to GitHub" button, signin, authenticate (weird Windows popup?), clone repository (add to workspace or make new workspace? CAREFUL, THIS CAN BREAK VENV), authenticate (weird Windows popup?), open README
  - Launch virtual env: `./venv/Scripts/activate`
  - Install all prerequisites: `pip install -r requirements.txt`
- Make a change, Run it, Test it
- Commit when ready

# Suggested Process for Code Changes
- Code with a partner
- Define the change you want to make (or the new project you want to create)
- What is "version 1" of that idea? Define the next step forward, not the finished product.
- Ask a chatbot for that next step, and feed in any code you already have.
- Chatbot gives you code
- First, try reading that code. Can you tell what changed? What do you think it does?
- Try testing/running that code. Any errors? Did it work as you expected?
- Before jumping to more changes, use the chatbot to help you understand. Add code comments. Explain lines you don't understand. Ask it for alternatives (to a function or the structure of the entire thing) and for pros and cons to each.