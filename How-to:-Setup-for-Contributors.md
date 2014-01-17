# Public
This documentation aim to help people with commit access to both source and generated content  

# Prerequisite
You need a platform [supported by jekyll](http://jekyllrb.com/docs/installation/)  
```$ gem install jekyll```
  
# Setup  
Create a directory to hold them all.  
```$ mkdir opencompany```  
```$ cd opencompany```  
  
Clone both directory  
```$ git clone https://github.com/opencompany/opencompany.github.io.git```  
```$ git clone https://github.com/opencompany/www.opencompany.org.git```  

Create a symlink between the finished product of jekyll into the github-pages repo:  
```$ cd www.opencompany.org```  
```$ ln -s ../opencompany.github.io _site```  

Working result should look like:  
```_site -> ../opencompany.github.io```  

# Publishing
It is as easy as doing a git push within both directory.  
Make sure that you will not override someone else work, by pulling before pushing like so:  
```$ cd www.opencompany.org```  
```$ git pull```  
If there is conflict, merge, **regenerate the content**, and push your commit to github.  
```$ git push```

Once done, push the generated content too:  
```$ cd ../opencompany.github.io```  
```$ git push```  