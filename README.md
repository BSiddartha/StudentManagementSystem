# StudentManagementSystem
# 🎓 Student Management System (Java)

A console-based application built in **Java** that allows users to manage student records efficiently using **Object-Oriented Programming (OOP)** and **File Serialization** concepts.

---

## 💡 Project Overview

This **Student Management System** enables you to:
- Add new student details  
- View all registered students  
- Update student information  
- Delete student records  
- Save and retrieve data using file storage (serialization)

All data is persisted automatically between sessions — ensuring that student records are not lost when the program is closed.

---

## 🧰 Technologies Used

| Concept / Feature | Description |
|--------------------|-------------|
| **Language** | Java |
| **OOP Concepts** | Encapsulation, Abstraction |
| **File Handling** | Object Serialization (`ObjectOutputStream`, `ObjectInputStream`) |
| **Collections Framework** | `ArrayList`, `Iterator` |
| **User Interaction** | `Scanner` for console input |

---

## 🗂️ Project Structure
StudentManagementSystem/
├── Student.java # Student class with getters, setters, and toString
├── StudentManagementSystem.java # Main application class
├── students.dat # Auto-created file storing serialized data
├── README.md # Project documentation


---

## ⚙️ How to Run the Project

### 🪶 Step 1: Compile the Code
Open your terminal or command prompt and navigate to the project folder.

```bash
javac StudentManagementSystem.java
### 🪶 Step 2: Run the Program
java StudentManagementSystem

📋 Menu Options

Once you run the program, you’ll see a menu like this:

===== Student Management System =====
1. Add Student
2. View Students
3. Update Student
4. Delete Student
5. Save & Exit

💬 Example Usage

Add a Student

Enter ID: 1
Enter Name: ramu
Enter Age: 22
Enter Course: Java Programming


View Students

Student ID: 1 | Name: ramu | Age: 22 | Course: Java Programming

🧠 Key Features
✅ Uses OOP principles (Encapsulation & Classes)
✅ Persistent storage using file serialization
✅ Dynamic list management with ArrayList
✅ Clean console-based interface
✅ Error handling for invalid inputs and missing data

🚀 Future Enhancements
Add database integration (MySQL / PostgreSQL)
Develop GUI version using JavaFX or Swing
Add search and sorting functionalities
Integrate user authentication for admin access

👨‍💻 Author
B. Siddartha
linkedin.com/in/baithathagari-siddartha
