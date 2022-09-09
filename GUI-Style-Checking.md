# GUI Style Checking Guide
We will be using eslint to style check our vue codebase. To run the style check run the following command:
```bash
./node_modules/.bin/eslint . --ext .vue,.js --fix
```
This will invoke eslint and will automatically fix style and warn you of other errors that it cannot fix automatically. We use the local install inside of the gui folder, which is why we run it using a file path like this.

It also highly reccomended that you install the eslint vscode extension:
<br/>
![image](https://user-images.githubusercontent.com/71604997/189390418-14eb99b4-2f9d-4b3c-a5d8-6ceca7c86835.png)
<br/>
This will allow you to auto fix files as you are writing them and will highlight style issues so you can write good code the first time.
<br/>
![image](https://user-images.githubusercontent.com/71604997/189390871-627af863-d3a1-4be0-984b-419242746ca4.png)
<br/>
![image](https://user-images.githubusercontent.com/71604997/189390897-7c081f15-e9b4-49dc-9028-64d5d0dc83ee.png)
<br/>
You can auto fix your files by opening command palette with F1 and searching for the auto fix files function:
<br/>
![image](https://user-images.githubusercontent.com/71604997/189391384-344dcb0d-c3c4-4d1a-8d2e-c5d158c717bf.png)
 

# Style rules to be aware of
- All variables must use camel case
- No unused imports or variables
- Vue component names cannot be single words so as to avoid potentially having the same name as an html element