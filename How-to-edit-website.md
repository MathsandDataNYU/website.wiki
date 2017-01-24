### Prerequisites: (only do once)

  - Download Hugo [here](https://gohugo.io/overview/quickstart/).

  - Clone the web repository locally (for example in ~/Documents/madsite):

```
git clone https://github.com/MathsandDataNYU/web <your_local_folder> 
```

In the following, we refer as ```<local>``` to the local folder (``` <local>=~/Documents/madsite``` is a good choice!).

  - Clone the public web repository locally. From ```<local>```, type

```
git clone https://github.com/MathsandDataNYU/website public
```

### BASIC Creation of a new post

First pull the latest changes to your local folder by typing 

```
./madpull.sh
``` 
from ```<local>```. Then you simply type

```
hugo new news/<title_of_your_announcement>.md 
```

from ```<local>```. This creates a new markdown file .md in ``` <local>/content/news/ ```. You can edit the file using any editor of your choice, using markdown format (see for example [here](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) for how to format things). 

**Important**: by default each post is linked from the sidebar. To keep things clean, please remove the line ```menu = "main"``` from the header. 

Once you are done editing, type 

```
./madpush.sh "your awesome update" 
```

from ```<local>```. This script synchronizes your changes to the remote repository, creates the html frontend and updates the visible site. An optional argument is the update message, but it is good practice to keep things under control.

### BASIC: Edit an existing page 

First pull the latest changes to your local folder by typing 

```
./madpull.sh
```

from ```<local>```. Then to edit an existing page (for example seminar, people, etc), simply edit the corresponding .md file (which is always in ```<local>/content/``` ). Once you are done editing, type  ```./madpush.sh``` from ```<local>```.

### BASIC: To create a new subpage that is accessible from the sidebar

Type
```
hugo new <title_of_your_subpage>.md 
```
and follow the previous instructions. 


 