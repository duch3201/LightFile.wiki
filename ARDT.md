# ARDT (pronounced: "ART") is a translation technology that makes translating the app eazy!

## How to add a laungage to LightFile

1. create a folder in the "lang" directory with the name of the language but written in short I.e ENG, PL, POR etc (please keep the folder name to max three characters)

2. Then go to the config.py file and add/edit

here add the language to the print statement so the user will know what options are there
```
print("english=ENG, polish=PL, YOUR TEXT HERE")
```
after that add this IF statement, please keep in mind that both of these "YOUR LANGUAGE HERE" should be uppercase
```
if(config1 == "YOUR LANGUAGE HERE"):
    config_languages.write("YOUR LANGUAGE HERE")
```

and now here comes the fun part

3. Go to the comrfile.py file and find **variables**
```
#----|variables|----
File_ext = ".lfc"
chunksize = 1024
root_path = '/'
languages_folder = "lang"
languageENG = "ENG"
languagePL = "PL"
```
here add your language as a variable like languageLANGCODEHERE = "LANGCODEHERE"

just replace the LANGCODEHERE with the same name as the folder before

4. Go to the comrfile.py file once again and find ****ARDT config file check****
in there add this code below

```
try:
    if(config_file == "LANGCODEHERE"):
        os.chdir(root_path)
        os.chdir(app_root_path)
        os.chdir(languages_folder)
        os.chdir(languageLANGCODEHERE)
except FileNotFoundError:
    print("could not find the config file!")
    time.sleep(5)
    exit()
```

5. Now all you have to do is to translate the text that is in the app. here is everything that needs to be translated

`Selected to compress. Enter the input file > 88.txt`

`Enter the path to the output folder > 90.txt`

`This Directory does not exist! > 111.txt`

`is not a directory! > 114.txt`

`You do not have permissions to change this file > 117.txt `

`raw size: > 125.txt`

`**comppresed size: > 140.txt**`

`**Insert the new compressed file name > 145.txt**`

`**do you want to delete the original file? > 181.txt**`




the > 181.txt is the filename that this line should have in the lang folder
***
So now that you followed all these steps your translated version should work
however if you encounter any bugs please report them
i hope that this was easy to setup, also if you are going to translate the app it would be great if you would push your change to github!