This giude assumes you already have Shuttle installed.<br>
Installation instructions can be found inside the [Shuttle wiki](https://github.com/eiedouno/shuttle/wiki/Install).

## Opening the project

Starting a project with Shuttle is simple. It's just a more professional shell script.<br>
You can open a new project with the following command:
```
shuttle new <directory>
```
where "directory" is the directory of the new project.<br>
ex. `shuttle new ~/example`

If you already have a directory made for the project, you can initialize the directory.
```
shuttle init
```

---

With your new project opened you should see two new files: one should be called the name of the script and `src/main.bash`<br>
ex. `example; src/main.bash`

You must call your script from the command line from the directory that it is inside.<br>
So, if `/home/user/example` is the project root:
```
bash /home/user/example$ ./example
Hello, world!
bash /home/user/example$
```
