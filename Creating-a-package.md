# Creating a package

Creating packages is a very simple process.<br>
All you have to do is create an archive of your code, and within said archive there must be an `install.sh` file. <br>
The script will be the only thing the package manager runs that you provide, so it must set up your package by itself, or call other files. <br>
<br>
By default, the only location packages are installed from is our repo's tags. To add your own package to our repo, make a pull request adding it as a tag.