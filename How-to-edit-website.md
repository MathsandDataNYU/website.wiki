### How to edit website:

### Prerequisites:

  - Download Hugo [here](https://gohugo.io/overview/quickstart/)

  - Clone this repository locally (for example in ~/Documents/madsite):

```
git clone git@github.com:MathsandDataNYU/website.git <your_local_folder> 
```

In the following, we refer to ```<local>``` the local folder (``` <local>=~/Documents/madsite``` is a good choice!).

### BASIC Creation of a new post

You simply type

```
hugo new news/<title_of_your_announcement> 
```

from ```<local>```. This creates a new markdown file .md in ``` <local>/content/news/ ```. You can edit the file using any editor of your choice, using markdown format (see for example [here](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) for how to format things). 

Once you are done editing, type ```./madpush.sh``` from ```<local>```.

 ### BASIC: Edit an existing page 

(for example seminar, people, etc), simply edit the corresponding .md file (which is always in ```<local>/content/``` ). Once you are done editing, type  ```./madpush.sh``` from ```<local>```.

### BASIC: To create a new subpage that is accessible from the sidebar

Type
```
hugo new <title_of_your_subpage> 
```
and follow the previous instructions. 


 