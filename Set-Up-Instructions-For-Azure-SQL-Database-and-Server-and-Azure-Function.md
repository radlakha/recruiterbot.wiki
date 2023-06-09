**Step 1:**
In codespaces you will need to install the Azure CLI
Run the following command in the terminal 
`curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash`

**Step 2:**
Go ahead and login to your Azure account by running `az login` in the terminal
![image](https://github.com/radlakha/recruiterbot/assets/80118039/a1041f89-f148-4916-935e-8ba83ada9b82)
Here's what it should look like if the login was successful. 

**Step 3:**
We will now create a SQL database and server. This part has been automated using ARM template. 
Run the following lines in the terminal

`templateFile="/workspaces/RecruiterBot/DatabaseFunction/IaC/azuredeploy.json"` <br> <br>
`az deployment group create --name *template_name*--resource-group *resource_group_name* --template-file $templateFile --parameters serverName=*hiresmith12* sqlDBName=*chatMessages* administratorLogin=*username* administratorLoginPassword=*password* `

Points to note: <br>
A. Please replace the values marked by * with the actual values corresponding to your Azure account, SQL sever and database name (Remove the *). Also make sure to set an administrator login and password (and remember it!) <br>
B. Please note that the path in templateFile is an absolute path (I tried a relative path but it wasn't working). While it won't matter if you run it on Codespaces, you will have to change it if you run it locally.<br>

If your commands have been executed successfully, you should see this message in your terminal:
![image](https://github.com/radlakha/recruiterbot/assets/80118039/0f8e82b6-991c-4f73-8577-06b74597c484)