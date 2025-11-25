# Networking Socket in C++

This assigment is to create a UDP/TCP socket locally to send an image. The purpose is to simulate what happens over the internet when packets are sent and how multiple packets come together to form a single message.

## Setup

**Requirements:**

- IDE of choice
- C++ compiler
- C++ plugins (Optional)

*MinGW Installer: [mingw](https://www.msys2.org/)*

*VSCode C++: [docs](https://code.visualstudio.com/docs/languages/cpp)*

### Run

- Navigate active directory in console to the respective file path from the files in the repo. Ex.`~/UDP_SOCKET/UDP_Server`
- Run the following commmand to compile
- Replace `main` with the file name where the `cpp` file resides in (Ex. `UDP_Server`'s cpp file should follow the output flag as `-o udp_server`)

```bash
//For g++
g++ main.cpp -o main

//For gcc
gcc main.cpp -o main

//To compile multiple cpp files (versions given)
g++ *.cpp -o main
gcc *.cpp -o main
```

- Run the following command to run the file

```bash
./main

//Another option
main.exe

//main is synonymous with what you named the output file to be after the -o flag
```

### VScode Run Option

- press `F5` to run with debugging by default or `Ctrl+F5` to run without debugging
- If different keybinds look for the ribbon at the top and look for `Run` and look at the dropdown for the run commands
- Select `Run Without Debugging` or `Start Debugging`

### Terminate

- Focus on the terminal window in the IDE
- Press the following keystrokes `Ctrl+c` to terminate the program

## HOW TO USE

### TCP

- Navigate to each folder in the `TCP_SOCKET` folder and run the executable file starting with the `TCP_Server` then the `TCP_Client`
- The concsole will prompt to enter the name of the image
- Ensure the image is correctly spelled (case sensitive) and make sure the image exists in the same directory as the `TCP_Client`
- Otherwise type the path entirely in the console where the image lies Ex. (`C:\Users\Default\Desktop\image.jpg`)
- The image will be saved in the same file as the server executable and it is hard coded as a jpg

### UDP

- Navigate to each folder in the `UDP_SOCKET` folder and run the executable file starting with the `UDP_Server` then the `UDP_Client`
- The concsole will prompt to enter the name of the image
- Ensure the image is correctly spelled (case sensitive) and make sure the image exists in the same directory as the `UDP_Client`
- Otherwise type the path entirely in the console where the image lies Ex. (`C:\Users\Default\Desktop\image.jpg`)
- The image will be saved in the same file as the server executable and it is hard coded as a jpg
