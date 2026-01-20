## Creating First Executable File 
![alt text](image.png)
In this folder, we create our very first shell script and understand how Linux executes commands from a file.

A shell script is simply a text file that contains Linux commands.
Each line in the script is treated as an individual command and executed one after another.

## 📝 Step 1: Create a directory and file
```bash
mkdir shell
cd shell
vi first
```

Now inside first, you wrote:
```bash
echo "Hello World"
echo "This is Sarath.V"
pwd
ls
```

Explanation of each command:

Command	Purpose
echo "Hello World"	Prints text to the terminal
echo "This is Sarath.V"	Prints your name
pwd	Shows current working directory
ls	Lists files in the current directory

When executed, these commands will run one after another, exactly in the order written.

## 🔍 Step 2: Check file permissions
```bash
ls -la
```

Output before execution permission:
```bash
-rw-rw-r-- 1 ubuntu ubuntu 54 Jan 20 16:01 first
```

Meaning:

Symbol	Meaning
-	Regular file
rw-	Owner can read & write
rw-	Group can read & write
r--	Others can only read
❌	No execute permission

Linux will not allow execution without x permission.

### 🔓 Step 3: Make the file executable
```bash
chmod +x first
```
Now check again:
```bash
ls -la
```
You will see:
```bash
-rwxrwxr-x 1 ubuntu ubuntu 54 Jan 20 16:01 first
```

Now:

x → execute permission is added

File becomes runnable as a program

### ▶️ Step 4: Execute the script
```bash
./first
```

Output:

Hello World
This is Sarath.V
/home/ubuntu/shell
first


Explanation:

./ → means run from current directory

Shell reads and executes each line inside first

Commands run sequentially

# 📌 Key Learnings

Shell scripts are just text files with commands.

Linux treats each line as a separate executable instruction.

Files need execute permission to run.

chmod +x is mandatory for script execution.

./filename runs scripts from current directory.

