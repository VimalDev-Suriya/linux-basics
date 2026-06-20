# Linux basics commands

## PWD:

- Print working directory (PWD)
- Print the absolute path of the working directory
- Linux has some default environment variables, $PWD, this also includes the working directory path

```bash
pwd
echo $PWD
```

## List Directory contents

- Used to list the contents (fiels and folders) inside the directory
```
ls [options] [file or directory]
```

```bash
mkdir grand_parent_folder
# cd -> change directory
cd grand_parent_folder
mkdir parent_folder/test.txt

ls -la (i combined the l and a flag)
```

### Options of LS

1. `-R` recursively display all the nested folder & display them along with its files (on executing it will display all content of parent & grandparent folders)
2. We can directly ask to list the files and folders present in the particular folder like `ls grand_parent_folder`, display the content inside the garnd_parent folder
3. `-a`, used to display all the hidden files like .env/.bashrc etc
4. `-l` used to display the long-listing detailed of the files and folders, like size, ownership etc

## Make Directory

- Used to make the directory in the current path.
- We can create multiple folders all at once also by giving space between each others
```
mkdir [options] directory_name
```

```bash
mkdir -pv app/src/components

# used to create multiple directories at once
mkdir videos musics document

#
mkdir -p nodejs/src/{handlers, services, db}
```

### Options

1. `-p` used to create the nesting sub directories
2. `-m`, used to set the mode (read, write, read & write)
3. `-v`, verbose, used to get the confirmation message if the directory creation was successful.

## Touch

- used to create `files` in the linux
- all set of mkdir like functionalities will be applicable in touch also

```
ls [options] [file_name]
```

```
touch test1.txt

# used to create multiple directories at once
touch test1 test2 test3

#
touch t{1..3}.txt
```

## Echo:

There are lot of useful functionalities with `echo` command, some of the most important are,
- Displaying the content
- Writing the data into teh file, by creating the new file using `>`
- Writing the content to already existing file using `>>`
- We can use `cat` command to display the content

```bash
echo "hello world"

# To create the new file (t1.txt) and adding the data into it 
echo "line 1 text in t1.txt" > t1.txt

# Adding the content into the already exiting file
echo "sencon liein t1.txt" >> t1.txt

# Displaying the variable content
echo "My current working directory is $PWD"
```

## Concatenate (CAT):
A very important builtin command

- Used to display the content of the file
- We can also edit the file
- We can aslo merge the content of 2 files using cat

```
cat [options] [file_name]
```

### Options
1. `-n`, tries to number all the lines in the content of the file

```bash
# helps to display the content of the files
cat t2.txt

# Creates the file and open it, so we can add the content directly and save them using Ctrl + D,
# t1.txt file will be created
cat > t1.txt

cat -n t2.txt
```
