How to edit website:


  - Download Hugo [here](https://gohugo.io/overview/quickstart/)

  - Clone this repository locally. 

  - Add this line to your ~/.bashrc (assuming mac os x or linux): 

``` 
alias madpublish='cd ~/Documents/madsite/public && (cd ..; hugo ) && git add --all && git commit -m "update" && git push -f origin gh-pages' 
```

 