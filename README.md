# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 




# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations
## Create a directory named "my-folder"

## COMMAND AND OUTPUT
<img width="677" height="87" alt="image" src="https://github.com/user-attachments/assets/a560c35f-269c-4c30-b674-3175b9b9b3c0" />

## Remove the directory "my-folder"

## COMMAND AND OUTPUT
<img width="717" height="75" alt="image" src="https://github.com/user-attachments/assets/070a5832-409c-4e0f-910f-d8edd64be0c7" />


## Create the file Rose.txt

## COMMAND AND OUTPUT

<img width="766" height="67" alt="image" src="https://github.com/user-attachments/assets/2424e8a4-8a9d-464c-a942-30790ac379b8" />

## Create the file hello.txt using echo and redirection

## COMMAND AND OUTPUT
<img width="638" height="77" alt="image" src="https://github.com/user-attachments/assets/35c3eb47-f513-4ce8-bf57-890bc194f454" />

## Copy the file hello.txt into the file hello1.txt

## COMMAND AND OUTPUT
<img width="622" height="95" alt="image" src="https://github.com/user-attachments/assets/5c37a547-b055-43ba-ab0f-a5b28137051e" />

## Remove the file hello1.txt

## COMMAND AND OUTPUT
<img width="418" height="67" alt="image" src="https://github.com/user-attachments/assets/16b23bdf-adb3-429e-810f-dd1f5bc140c3" />

## List out the file hello1.txt in the current directory

## COMMAND AND OUTPUT
<img width="606" height="172" alt="image" src="https://github.com/user-attachments/assets/21a4cf83-7517-49e7-b404-42dac376f6cf" />

## List out all the associated file extensions 

## COMMAND AND OUTPUT
<img width="717" height="906" alt="image" src="https://github.com/user-attachments/assets/09838d1e-9637-474d-806e-f0137e1051d1" />

<img width="861" height="1087" alt="image" src="https://github.com/user-attachments/assets/d2ee94aa-1d82-43ab-a224-b9168c213851" />

<img width="912" height="1086" alt="image" src="https://github.com/user-attachments/assets/3af0f953-2efe-4ad2-b3c6-ff2c9e8c75b3" />

<img width="777" height="1088" alt="image" src="https://github.com/user-attachments/assets/858ed433-bff7-4595-b0c1-71455ec67e6b" />


<img width="864" height="1092" alt="image" src="https://github.com/user-attachments/assets/700390bd-1603-456e-aafb-6a024516f4d4" />





## Compare the file hello.txt and rose.txt

## COMMAND AND OUTPUT
<img width="562" height="153" alt="image" src="https://github.com/user-attachments/assets/479cd842-30ca-456b-8aeb-eadacd896ec6" />


## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".

## Batch Program:
```c
@echo off
set name=John
echo Hello, %name%
pause
```



## OUTPUT

<img width="471" height="131" alt="image" src="https://github.com/user-attachments/assets/57bd45a8-46fc-4a84-91ef-3fec6827ab13" />


##  Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.

## Batch Program:
```c
@echo off
:loop
set /p num=Enter a number: 
set /a rem=%num% %% 2

if %rem%==0 (
    echo %num% is Even
) else (
    echo %num% is Odd
)

:ask
set /p ans=Do you want to check another number? (Y/N): 
if /I "%ans%"=="Y" goto loop
if /I "%ans%"=="N" goto end
echo Invalid input. Please enter Y or N.
goto ask

:end
echo Thank you!
pause
```

## OUTPUT

<img width="688" height="241" alt="image" src="https://github.com/user-attachments/assets/890530f8-ad8c-46d5-9456-7efcbaad6f47" />



## Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.


## Batch Program:
```c
@echo off
for /L %%i in (1,1,5) do (
    echo Number: %%i
)
pause
```

## OUTPUT


<img width="831" height="261" alt="image" src="https://github.com/user-attachments/assets/8fdada6b-bc6e-494a-8c91-5aafbfdd3331" />


## Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

## Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

## Batch Program:
```c
@echo off
if exist sample.txt (
    echo sample.txt exists.
) else (
    echo sample.txt does not exist.
)
pause
```

## OUTPUT
<img width="599" height="93" alt="image" src="https://github.com/user-attachments/assets/760fcd8f-e3de-4afb-949c-812a1c61ad4a" />


## Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.

## Batch Program:
```c
@echo off
:menu
cls
echo 1. Say Hello
echo 2. Create a File
echo 3. Exit
set /p choice=Choose an option (1-3): 

if "%choice%"=="1" goto hello
if "%choice%"=="2" goto create
if "%choice%"=="3" goto exit
echo Invalid choice.
pause
goto menu

:hello
echo Hello, World!
pause
goto menu

:create
echo This is a new file > newfile.txt
echo File newfile.txt created.
pause
goto menu

:exit
echo Goodbye!
pause
exit
```



## OUTPUT

<img width="411" height="147" alt="image" src="https://github.com/user-attachments/assets/68f3bf6f-94dd-42bb-a366-727acea01ad5" />

<img width="742" height="242" alt="image" src="https://github.com/user-attachments/assets/74ef5558-43ca-4709-b9cd-7ed2a4e129ef" />

<img width="643" height="171" alt="image" src="https://github.com/user-attachments/assets/64bb48b8-ff74-482f-8e85-713a5380eae4" />


# RESULT:
The commands/batch files are executed successfully.
