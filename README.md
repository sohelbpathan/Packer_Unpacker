# Packer-Unpacker

## 📌 Project Description
Packer-Unpacker is a Java-based file management project that demonstrates how multiple files can be stored in a single packed file and extracted when required.

The project uses Java File Handling and Stream classes to read, write, and extract file data. It also uses a header containing file information, such as the file name and file size, to identify and restore individual files.

## 🚀 Features
- File packing and unpacking concept.
- Supports file handling using Java.
- Reads and writes data using byte streams.
- Stores file name and file size in the header.
- Extracts files from a packed file.
- Checks whether the packed file exists.
- Demonstrates efficient file management.

## 🛠️ Technologies Used
- **Programming Language:** Java
- **Core Concepts:** File Handling, Byte Streams, OOP
- **Libraries:** `java.io.*`, `java.util.*`
- **Tools:** JDK, VS Code / Eclipse

## 📂 Project Structure

```text
Packer_Unpacker/
│
├── Packing.java
├── Unpacking.java
└── README.md
```

## ⚙️ How It Works

### Packing
- Reads file information.
- Uses file names and file sizes as metadata.
- Stores file data in a packed-file format.

### Unpacking
- Reads the packed file.
- Extracts the file name and file size from the header.
- Reads the original file data.
- Creates new files and restores their contents.

## ▶️ How to Run the Project

**Step 1: Clone the repository**

```bash
git clone https://github.com/sohelbpathan/Packer_Unpacker.git
```

**Step 2: Open the project folder**

```bash
cd Packer_Unpacker
```

**Step 3: Compile the Java files**

```bash
javac Packing.java
javac Unpacking.java
```

**Step 4: Run the programs**

```bash
java program733
```

```bash
java program732
```

## 🎯 Learning Outcomes
- Understanding Java File Handling.
- Working with FileInputStream and FileOutputStream.
- Understanding byte-based file operations.
- Learning how file metadata is stored and retrieved.
- Understanding file packing and unpacking concepts.

## 👨‍💻 Developer

**Sohel Pathan**

GitHub: https://github.com/sohelbpathan

## 📜 License
This project is created for educational and learning purposes.
