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

 