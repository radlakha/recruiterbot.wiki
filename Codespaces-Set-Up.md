Instructions to run the GitHub Repo using Codespaces have been outlined below. 

1. In the repo on GitHub while on the code tab select Code button and switch to the Codespaces option. Click `Create codespace on main1
2. Launch the desktop VS Code from browser-based vs code that codespaces opened for you
3. Create a Python Virtual Environment python3 -m venv ~/.venv
4. Source the virtual env created every time a new terminal session is started by adding source command to .bashrc for quick start
5. Edit my .bashrc vim ~/.bashrc and add source ~/.venv/bin/activate
6. While you are here might as well add your API Key in the .bashrc file. so you do not have to enter the key anywhere in the code 
   add export OPENAI_API_KEY="paste your key here"
7. Save .bashrcusing ESC :wq
8. Start a new terminal session so that the recently edited .bashrc is in effect. Notice (.venv) in the prompt. Also, check for your OpenAI API key using the command echo $OPENAI_API_KEY
9. Issue command make install