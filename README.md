# 🗂️ Tar Implementation in C  

A custom implementation of the classic `tar` utility, built in **C** with **Linux system calls** and a **Makefile** for compilation.  
The project supports creating and extracting archive files while ensuring compatibility with the official GNU `tar` tool.  

---

## 🚀 Features  
- 📦 Create and extract `.tar` archives  
- ⚙️ Supports multiple standard `tar` options (append, list, extract)  
- ✅ Ensures generated archives are **compatible with GNU tar**  
- 🧩 Written in **C**, using low-level **file descriptors, system calls, and bitwise operations**  
- 🛠️ Includes a **Makefile** for building and testing  

---

## 🖥️ Tech Stack  
- **Language:** C  
- **Platform:** Linux  
- **Tools:** GCC, Makefile  

---

## 📊 Example Usage  

```bash
# Build the project
make

# Create an archive
./mytar -cf archive.tar file1.txt file2.txt

# List contents of an archive
./mytar -tf archive.tar

# Extract files
./mytar -xf archive.tar
