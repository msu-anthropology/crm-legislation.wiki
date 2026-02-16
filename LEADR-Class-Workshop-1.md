## First Workshop on GitHub in LEADR

### GitHub Workflow

For this project, you and your partner(s) will be creating a code repository that is a copy of the semester's main Cultural Resource Management Legislation repository. Since everyone in the group will be working on the same repository, somebody will have to create and be the owner of that repository. This person will be referred to as Partner A in this worksheet, and will have a few more responsibilities that Partner B(s) will be unable to perform. But don’t worry, everyone will have a chance to code! Tasks specific to Partner A will have an “(A)” in front of them. 

<strong>BEFORE ANYTHING</strong> - Make a folder on their desktop for their repository! This is very important, you can save all of their information and data there and will not have to go searching for it

### Part A - GitHub.com

1. Go to [GitHub.com](github.com)
2. Search for crm-legislation-ss26 in the search bar at the top left
3. You should be able to click on the repository name to get to its main page where there are 2 especially important tabs:  
    * **Code**: The Code tab is the main page of a repo where you can see all of the files and folders that make up the digital project. 
    * **Wiki**: The Wiki tab often provides useful information developers want you to know. The wiki tab in **msu-anthropology/crm-legislation** links to the original crm-legislation's Wiki, where there is a lot of useful information for working in this project. This is a convenient place to start looking for answers to any questions you may have. 
      * [_Tip: The Wiki for this project will only be available on the main [Cultural Resource Management Legislation Repository](https://github.com/msu-anthropology/crm-legislation/wiki), and not your individual repository. Your repository's wiki will be empty unless you add something to it yourself._]
    * **Settings**: This third tab will only be visible to the owner of the repository, so will only be visible to Partner A in the repository that your group is about to fork. It is here that you can adjust many administrative tasks for your repo, such as inviting collaborators or putting your code on the web through GitHub Pages.
4. Fork your repo (**must decide who is Partner A (A) and who is/are partner B (B) at this point**). Partner A will be the owner of the repository, which means they’ll be responsible for a few tasks Partner B will be unable to perform such as the Settings, Pull Requests, etc.
    1. (A) In the top right hand corner of the repo, press the Fork button
    2. This should create a new forked repo named: “_(A)username_/crm-legislation-ss26_”
    * Underneath your repo's name, it will state that it was forked from your semester's msu-anthropology/crm-legislation-ss26
       * [_Tip: you can click on this to to get back to your class's repo_]
5. (A) The repository owner will add any collaborators (give your group members permission to work in the repo)
    1. (A) Go to **Settings** [_remember only Partner A will have access to settings_]
    2. (A) Go to the **Manage access** tab 
    3. (A) Click the green **Add people** button 
    4. (A) Search for your teammate’s GitHub username and add them to your repository.
    5. (B) Partner B(s) should get a notification in their email (check your junk folder) asking them to join the repo - accept the notification
    6. Now all teammates are able work with the repository (partner A will be able to tell if the link was accepted by checking the **collaborator** tab (refresh the page))
6. (A) The repository owner will then set up GitHub Pages. 
    1. Go to **Settings** 
    2. Go to the **pages** tab towards the bottom
    3. Change the source from _None_ to _main_ **not** gh-pages
    4. Don’t change anything else, and click the **Save** button. A link should automatically be created for a website showing <u>your</u> forked repository (takes a while to update). Put this URL in the description of your repository for easy access. 
7. (A & B) Both Partners should now clone the new repository to their local computer
    1. Go to the **Code** tab
    2. Click the green **Code** button and select **Open with GitHub Desktop** 
    3. Follow any prompts to open GitHub Desktop, not ZIP 

### Part B - GitHub Desktop
1. Your GitHub Desktop application should automatically open after opening it with github.com
2. Familiarize yourself with the application
    * **Fetch Origin** - clicking makes sure that you’re working in the most current form of your forked repo – good for avoiding conflicts
    * **Changes & History** - lets you keep track of current differences in your local repository from the online repository, as well as the history of those changes.
    * **Current Repository** - shows the current repository you are working in. There should only be the repository you just cloned, unless you have worked in GitHub before. 
3. Make sure that visual studio code is the default text editor
    * **PC**: File -> Options -> Advanced -> External Editor set to visual studio code
    * **MAC**: Github Desktop -> Preferences -> integrations -> External Editor set to visual studio code
    * Don't forget to save this setting
4. Click the **Open in Visual Studio Code** button while in your repository

### Part C - Workflow in Visual Studio Code

Now that each of you have a copy of the repository on your computer, you can start making changes to the project. These initial steps could be completed by either partner, but to get used to things, only one person should be making changes at a time.
1. Familiarize yourself with Atom
    * Notice that the folders and files are the same here as on GitHub.com
    * Notice the the controls at the bottom right of the application, especially **Fetch** and **Git**. 
2. Partners A & B will now take turns creating the necessary folders and files under the **Project** tab in the **sites** folder 
    1. (A) Partner A will start by creating the project folder (this is all Partner A): 
        1. Right click the AA-template folder – select Duplicate 
            * <u>Do not delete or rename this folder!</u>
        2. Give the new folder the name of your project (you can make a temporary title and change it later)
            * Right click on the new folder, select **rename**
            * No spaces or capital letters (e.g. Tel el-Amarna = tel-el-amarna)
            * Must press enter after typing in name
        3. Click on your new “_project-name_” folder to open it 
            * Right click on AA-template.html and rename it to _project-name_.html (the same as the folder name)
            * Should now have two items within _project-name_.html:
              * img (folder) & _project-name_.html
                * The **img** folder has a placeholder image in it. 
        4. Now push these changes using the following directions:
            * open up the git tab at the bottom right of the window
            * Fetch & Pull any changes (there shouldn’t be any since this is the first change to the repo, but it is a good habit to get into. (Pull will not appear this time with no changes to pull)). 
            * click **Stage All** at the top, next to your unstaged changes
            * Enter a commit message like “creating project folder”
            * click the blue **Commit to main** button
            * click the **Push** button that appears at the bottom
              * _[troubleshoot: Try restarting vs code & GH Desktop. Put a red sticky note up if this doesn’t work.]_
