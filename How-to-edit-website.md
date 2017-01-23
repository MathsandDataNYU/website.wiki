How to edit website:


  - Download Hugo [here](https://gohugo.io/overview/quickstart/)

  - Clone this repository locally (for example in ~/Documents/madsite):

```
git clone git@github.com:MathsandDataNYU/website.git <your_local_folder> 
```

  - Add this line to your ~/.bashrc (assuming mac os x or linux and that you used the default local folder choice): 

``` 
alias madpublish='cd ~/Documents/madsite/public && (cd ..; hugo ) && git add --all && git commit -m "update" && git push -f origin gh-pages' 
```

  - BASIC: To create a new post, you simply do 

```
hugo new news/<title_of_your_announcement> 
```
This creates a new markdown file .md in ``` <local_folder>/content/news/ ```. You can edit the file using any editor of your choice, using markdown format (see for example [here](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) for how to format things). 

Once you are done editing, type ```madpublish```.

  - BASIC: To edit an existing page (for example seminar, people, etc), simply edit the corresponding .md file (which is always in ```<local_folder>/content/``` ). Once you are done editing, type ```madpublish```.


  - BASIC: To create a new subpage that is accessible from the sidebar, do
```
hugo new <title_of_your_subpage> 
```
and follow the previous instructions. 


 