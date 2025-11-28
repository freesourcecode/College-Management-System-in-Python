# College Management System in Python With Source Code

The **College Management System in Python** is developed in Python programming language and it is a desktop application.

**College Management System** is an integrated console based application that handles various academic activities of a College. 

It is a mini python project that is used to keep and maintain the complete record of Students. It was developed using Python Tkinter and used sqlite3.

## What's included?

- __Login__: This Login window prevent unauothrised access.
- __Menu__: A Menu page which helps in easy access of other segmetns.
- __Student Profile__: Over here we can see all the general informations related to students. Furthermore, we can add, remove and update the informations.
- __Library Management System__: In this window we can see all the issued book related details. It additionally provides a book issue feature where we can check all the present books and issue them.
- __Marksheet__: Over here we can search students mark sheet via roll number and also we can instantly add new mark sheet too into the local database.

## Getting Started with Development

##### Clone Git respository:
```
git clone https://github.com/Prashant1099/College-Management-System.git
```
Great! now you can work on it :tada:

---


The **College Management System** has a feature that includes a menu, student profile, library management system, and marksheet.

Talking approximately the system includes all of the required features which consist of adding, viewing, deleting, updating, searching, and looking a student information lists.

Anyway, if you want level up your knowledge in programming especially games in Python, try this new article I’ve made for you Code For Game in Python: **[Python Game Projects With Source Code](https://itsourcecode.com/free-projects/python-projects/code-for-game-in-python/)**.

Before you start creating this **College Management System in Python**, make sure that you have PyCharm IDE and SQLite3 installed on your computer.

By the way, if you are new to Python programming and don’t know what Python IDE to use, I have here a list of the **[Best Python IDE for Windows, Linux, and Mac OS](https://itsourcecode.com/blogs/best-python-ide-for-windows-2021/)** that will suit you.


## How to create a College Management System in Python?

Here’s a step-by-step guide to creating a **College Management System in Python** with source code.

1. **Create a project name**

First, when you finished installing the Pycharm IDE on your computer, open it and then create a “project name.” After creating a project name click the “create” button.

2. **Create a python file**.

Second, after creating a project name, “right click” your project name and then click “new” after that click the “python file”.

3. **Name your python file**.

Third, after creating a Python file, Name your Python file after that click “enter”.

4. **The actual code**.

This is the actual coding on how to create a **College Management System in Python**, and you are free to copy this code and download the full source code given below.

### Importing Tkinter Module

Tkinter is the standard GUI library for Python. 

Python when combined with Tkinter provides a fast and easy way to create GUI applications.

```
from tkinter import*
```

### Importing the Sqlite3 Module

SQLite is a C library that provides a lightweight disk-based database that doesn’t require a separate server process and allows accessing the database using a nonstandard variant of the SQL query language.

```
import sqlite3
```

## This module is for the design of the menu

The code given below, which is for the design of the main menu of the system. 

The menu of the **College Management System** consists of a student profile, a fee report library system, and a mark sheet.

```
 from tkinter import*
import random
import os

def __marksheet__():
filename = 'College_Search_Page.py'
os.system(filename)
os.system('notepad'+filename)

def __Library__():
filename = 'College_Library_Frontend.py'
os.system(filename)
os.system('notepad'+filename)

def __information__():
filename = 'College_Std_info_FrontEnd.py'
os.system(filename)
os.system('notepad'+filename)

def __FeeReport__():
filename = 'College_Fee_Frontend.py'
os.system(filename)
os.system('notepad'+filename)


def menu():
root = Tk()
root.title('Menu')
root.geometry('1350x750')
root.config(bg = 'navajo white')

Menu_title_Frame = LabelFrame(root, font = ('arial',50,'bold'), width = 1000, height = 100, bg = 'navajo white', relief = 'raise', bd = 13)
Menu_title_Frame.grid(row = 0, column = 0, pady = 50)

Menu_title_Label = Label(Menu_title_Frame, text = 'MENU', font = ('arial',30,'bold'), bg = 'navajo white')
Menu_title_Label.grid(row = 0, column = 0, padx = 150)

Menu_Frame_1 = LabelFrame(root, font = ('arial',17,'bold'), width = 1000, height = 100, bg = 'navajo white', relief = 'ridge', bd = 10)
Menu_Frame_1.grid(row = 1, column = 0, padx = 280)
Menu_Frame_2 = LabelFrame(root, font = ('arial',17,'bold'), width = 1000, height = 100, bg = 'navajo white', relief = 'ridge', bd = 10)
Menu_Frame_2.grid(row = 2, column = 0, padx = 130, pady = 7)
Menu_Frame_3 = LabelFrame(root, font = ('arial',17,'bold'), width = 1000, height = 100, bg = 'navajo white', relief = 'ridge', bd = 10)
Menu_Frame_3.grid(row = 3, column = 0, pady = 7)
Menu_Frame_4 = LabelFrame(root, font = ('arial',17,'bold'), width = 1000, height = 100, bg = 'navajo white', relief = 'ridge', bd = 10)
Menu_Frame_4.grid(row = 4, column = 0, pady = 7)



Label_1_STUDENTINFO = Label(Menu_Frame_1, text = 'STUDENT PROFILE', font = ('arial',25,'bold'), bg = 'navajo white')
Label_1_STUDENTINFO.grid(row = 0, column = 0, padx = 50, pady = 5)
Label_2_FEEREPORT = Label(Menu_Frame_2, text = 'FEE REPORT', font = ('arial',25,'bold'), bg = 'navajo white')
Label_2_FEEREPORT.grid(row = 0, column = 0, padx = 100, pady = 5)
Label_3_LIBRARYSYSTEM = Label(Menu_Frame_3, text = 'LIBRARY SYSTEM', font = ('arial',25,'bold'), bg = 'navajo white')
Label_3_LIBRARYSYSTEM.grid(row = 0, column = 0, padx = 60, pady = 5)
Label_4_MARKSHEET = Label(Menu_Frame_4, text = 'MARKSHEET', font = ('arial',25,'bold'), bg = 'navajo white')
Label_4_MARKSHEET.grid(row = 0, column = 0, padx = 101, pady = 5)



Button_1_VIEWINFO = Button(Menu_Frame_1, text = 'VIEW', font = ('arial',16,'bold'), width = 8, command = __information__)
Button_1_VIEWINFO.grid(row = 0, column = 3, padx = 50)
Button_2_VIEWREPORT = Button(Menu_Frame_2, text = 'VIEW', font = ('arial',16,'bold'), width = 8, command = __FeeReport__)
Button_2_VIEWREPORT.grid(row = 0, column = 3, padx = 50)
Button_3_VIEWLIBRARY = Button(Menu_Frame_3, text = 'VIEW', font = ('arial',16,'bold'), width = 8, command = __Library__)
Button_3_VIEWLIBRARY.grid(row = 0, column = 3, padx = 50)
Button_4_VIEWMARKSHEET = Button(Menu_Frame_4, text = 'VIEW', font = ('arial',16,'bold'), width = 8, command = __marksheet__)
Button_4_VIEWMARKSHEET.grid(row = 0, column = 3, padx = 50)

root.mainloop()

if __name__ == '__main__':
menu()
```
### This module is for the student profile

In the code given below, which is for the function of the student profile. 

In the student profile, you can see all the details of a student’s data.

Also, you can add, view, search, update, and delete student data.

```
from tkinter import*
import tkinter.messagebox
import random
import College_Std_info_BackEnd
from tkinter import ttk

class Student_Information():
def __init__(self, master):
self.master = master
self.master.title('Student Information')
self.master.geometry('1350x750')
self.master.config(bg = 'navajowhite')

def information():

self.name = StringVar()
self.father_name = StringVar()
self.mother_name = StringVar()
self.address = StringVar()
self.mobileno = StringVar()
self.email_address = StringVar()
self.date_of_birth = StringVar()
self.gender = StringVar()



def Student_Record(event):
try:
global selected_tuple

index = self.listbox.curselection()[0]
selected_tuple = self.listbox.get(index)

self.Text_Entry_name.delete(0, END)
self.Text_Entry_name.insert(END, selected_tuple[1])
self.Text_Entry_Father_Name.delete(0, END)
self.Text_Entry_Father_Name.insert(END, selected_tuple[2])
self.Text_Entry_Mother_Name.delete(0, END)
self.Text_Entry_Mother_Name.insert(END, selected_tuple[3])
self.Text_Entry_address.delete(0, END)
self.Text_Entry_address.insert(END, selected_tuple[4])
self.Text_Entry_mobileno.delete(0, END)
self.Text_Entry_mobileno.insert(END, selected_tuple[5])
self.Text_Entry_email_address.delete(0, END)
self.Text_Entry_email_address.insert(END, selected_tuple[6])
self.Text_Entry_date_of_birth.delete(0, END)
self.Text_Entry_date_of_birth.insert(END, selected_tuple[7])
self.Text_Entry_gender.delete(0, END)
self.Text_Entry_gender.insert(END, selected_tuple[8])
except IndexError:
pass


def Add():
if(len(self.name.get()) != 0):
College_Std_info_BackEnd.insert(self.name.get(), self.father_name.get(), self.mother_name.get(), self.address.get(), self.mobileno.get(), self.email_address.get(), self.date_of_birth.get(), \
self.gender.get())
self.listbox.delete(0, END)
self.listbox.insert(END, (self.name.get(), self.father_name.get(), self.mother_name.get(), self.address.get(), self.mobileno.get(), self.email_address.get(), self.date_of_birth.get(), \
self.gender.get()))

def Display():
self.listbox.delete(0, END)
for row in College_Std_info_BackEnd.view():
self.listbox.insert(END, row, str(' '))


def Exit():
Exit = tkinter.messagebox.askyesno("Login System", "Confirm if you want to Exit")
if Exit > 0:
self.master.destroy()
return


def Reset():
self.name.set('')
self.father_name.set('')
self.mother_name.set('')
self.address.set('')
self.mobileno.set('')
self.email_address.set('')
self.date_of_birth.set('')
self.gender.set('')
self.listbox.delete(0, END)



def Delete():
if(len(self.name.get()) != 0):
College_Std_info_BackEnd.delete(selected_tuple[0])
Reset()
Display()


def Search():
self.listbox.delete(0, END)
for row in College_Std_info_BackEnd.search(self.name.get(), self.father_name.get(), self.mother_name.get(), self.address.get(), self.mobileno.get(), self.email_address.get(), self.date_of_birth.get(), self.gender.get()):
self.listbox.insert(END, row, str(' '))


def Update():
if(len(self.name.get()) != 0):
College_Std_info_BackEnd.delete(selected_tuple[0])
if(len(self.name.get()) != 0):
College_Std_info_BackEnd.insert(self.name.get(), self.father_name.get(), self.mother_name.get(), self.address.get(), self.mobileno.get(), self.email_address.get(), self.date_of_birth.get(), \
self.gender.get())

self.listbox.delete(0, END)
self.listbox.insert(END, (self.name.get(), self.father_name.get(), self.mother_name.get(), self.address.get(), self.mobileno.get(), self.email_address.get(), self.date_of_birth.get(), \
self.gender.get()))





self.Student_Main_Frame = LabelFrame(self.master, width = 1300, height = 500, font = ('arial', 20, 'bold'), \
bg = 'navajowhite', bd = 15, relief = 'ridge')
self.Student_Main_Frame.grid(row = 0, column = 0, padx = 10, pady = 20)

self.Student_Frame_1 = LabelFrame(self.Student_Main_Frame, width = 600, height = 400, font = ('arial', 15, 'bold'), \
relief = 'ridge', bd = 10, bg = 'navajowhite', text = 'STUDENT INFORMATION ')
self.Student_Frame_1.grid(row = 1, column = 0, padx = 10)

self.Student_Frame_2 = LabelFrame(self.Student_Main_Frame, width = 750, height = 400, font = ('arial', 15, 'bold'), \
relief = 'ridge', bd = 10, bg = 'navajowhite', text = 'STUDENT DATABASE')
self.Student_Frame_2.grid(row = 1, column = 1, padx = 5)

self.Student_Frame_3 = LabelFrame(self.master, width = 1200, height = 100, font = ('arial', 10, 'bold'), \
bg = 'navajowhite', relief = 'ridge', bd = 13)
self.Student_Frame_3.grid(row = 2, column = 0, pady = 10)




self.lbl_Name = Label(self.Student_Frame_1, text ='Name', font = ('arial', 20, 'bold'), bg ='navajowhite')
self.lbl_Name.grid(row = 0, column = 0, sticky = W, padx = 20, pady = 10)
self.lbl_father_name = Label(self.Student_Frame_1, text ='Father Name', font = ('arial', 20, 'bold'), bg ='navajowhite')
self.lbl_father_name.grid(row = 1, column = 0, sticky = W, padx = 20)
self.lbl_mother_name = Label(self.Student_Frame_1, text ='Mother Name', font = ('arial', 20, 'bold'), bg ='navajowhite')
self.lbl_mother_name.grid(row = 2, column = 0, sticky = W, padx = 20)
self.lbl_address = Label(self.Student_Frame_1, text ='Address', font = ('arial', 20, 'bold'), bg ='navajowhite')
self.lbl_address.grid(row = 3, column = 0, sticky = W, padx = 20)
self.lbl_mobileno = Label(self.Student_Frame_1, text ='Mobile Number', font = ('arial', 20, 'bold'), bg ='navajowhite')
self.lbl_mobileno.grid(row = 4, column = 0, sticky = W, padx = 20)
self.lbl_email_address = Label(self.Student_Frame_1, text ='Email Address', font = ('arial', 20, 'bold'), bg ='navajowhite')
self.lbl_email_address.grid(row = 5, column = 0, sticky = W, padx = 20)
self.lbl_dateOf_birth = Label(self.Student_Frame_1, text ='Date of Birth', font = ('arial', 20, 'bold'), bg ='navajowhite')
self.lbl_dateOf_birth.grid(row = 6, column = 0, sticky = W, padx = 20)
self.lbl_gender = Label(self.Student_Frame_1, text ='Gender', font = ('arial', 20, 'bold'), bg ='navajowhite')
self.lbl_gender.grid(row = 7, column = 0, sticky = W, padx = 20, pady = 10)



self.Text_Entry_name = Entry(self.Student_Frame_1, font = ('arial', 17, 'bold'), textvariable = self.name)
self.Text_Entry_name.grid(row = 0, column = 1, padx = 10, pady = 5)
self.Text_Entry_Father_Name = Entry(self.Student_Frame_1, font = ('arial', 17, 'bold'), textvariable = self.father_name)
self.Text_Entry_Father_Name.grid(row = 1, column = 1, padx = 10, pady = 5)
self.Text_Entry_Mother_Name = Entry(self.Student_Frame_1, font = ('arial', 17, 'bold'), textvariable = self.mother_name)
self.Text_Entry_Mother_Name.grid(row = 2, column = 1, padx = 10, pady = 5)
self.Text_Entry_address = Entry(self.Student_Frame_1, font = ('arial', 17, 'bold'), textvariable = self.address)
self.Text_Entry_address.grid(row = 3, column = 1, padx = 10, pady = 5)
self.Text_Entry_mobileno = Entry(self.Student_Frame_1, font = ('arial', 17, 'bold'), textvariable = self.mobileno)
self.Text_Entry_mobileno.grid(row = 4, column = 1, padx = 10, pady = 5)
self.Text_Entry_email_address = Entry(self.Student_Frame_1, font = ('arial', 17, 'bold'), textvariable = self.email_address)
self.Text_Entry_email_address.grid(row = 5, column = 1, padx = 10, pady = 5)
self.Text_Entry_date_of_birth = Entry(self.Student_Frame_1, font = ('arial', 17, 'bold'), textvariable = self.date_of_birth)
self.Text_Entry_date_of_birth.grid(row = 6, column = 1, padx = 10, pady = 5)
self.Text_Entry_gender = ttk.Combobox(self.Student_Frame_1, values = (' ', 'Male', 'Female', 'Others'), \
font = ('arial',17,'bold'), textvariable = self.gender, width = 19)
self.Text_Entry_gender.grid(row = 7, column = 1, padx = 10, pady = 5)





self.SAVE_BUTTON = Button(self.Student_Frame_3, text ='SAVE', font = ('arial', 17, 'bold'), width = 8, command = Add)
self.SAVE_BUTTON.grid(row = 0, column = 0, padx = 10, pady = 10)
self.BUTTON_DISPLAY = Button(self.Student_Frame_3, text ='DISPLAY', font = ('arial', 17, 'bold'), width = 8, command = Display)
self.BUTTON_DISPLAY.grid(row = 0, column = 1, padx = 10, pady = 10)
self.BUTTON_RESET = Button(self.Student_Frame_3, text ='RESET', font = ('arial', 17, 'bold'), width = 8, command = Reset)
self.BUTTON_RESET.grid(row = 0, column = 2, padx = 10, pady = 10)
self.BUTTON_UPDATE = Button(self.Student_Frame_3, text ='UPDATE', font = ('arial', 17, 'bold'), width = 8, command = Update)
self.BUTTON_UPDATE.grid(row = 0, column = 3, padx = 10, pady = 10)
self.BUTTON_DELETE = Button(self.Student_Frame_3, text ='DELETE', font = ('arial', 17, 'bold'), width = 8, command = Delete)
self.BUTTON_DELETE.grid(row = 0, column = 4, padx = 10, pady = 10)
self.BUTTON_SEARCH = Button(self.Student_Frame_3, text ='SEARCH', font = ('arial', 17, 'bold'), width = 8, command = Search)
self.BUTTON_SEARCH.grid(row = 0, column = 5, padx = 10, pady = 10)
self.BUTTON_EXIT = Button(self.Student_Frame_3, text ='EXIT', font = ('arial', 17, 'bold'), width = 8, command = Exit)
self.BUTTON_EXIT.grid(row = 0, column = 6, padx = 10, pady = 10)




self.scrollbar = Scrollbar(self.Student_Frame_2)
self.scrollbar.grid(row = 0, column = 1, sticky = 'ns')

self.listbox = Listbox(self.Student_Frame_2, width = 75, height = 20, font = ('arial', 12, 'bold'))
self.listbox.bind('<<ListboxSelect>>', Student_Record)
self.listbox.grid(row = 0, column = 0)
self.scrollbar.config(command = self.listbox.yview)

information()


root = Tk()
obj = Student_Information(root)
root.mainloop()
```

### This module is for the fee report

In the code given below, which is for the function of fee report. 

In the fee report, you can add, view, search, update, and delete, and you can also see the design of the fee report.

```
from tkinter import*
from tkinter import ttk
import tkinter.messagebox
import datetime
import College_Fee_Backend


class college_fee():
def __init__(self, master):
self.master = master
self.master.title('Fee Report')
self.master.geometry('1350x750')
self.master.config(bg='Navajo white')


self.receipts = StringVar()
self.name = StringVar()
self.admin = StringVar()
self.date = StringVar()
self.branch = StringVar()
self.semister = StringVar()
self.total = DoubleVar()
self.paid = DoubleVar()
self.due = DoubleVar()


def Tuple(event):
try:
global studentInfo
index = self.list.curselection()[0]
studentInfo = self.list.get(index)

self.receipts_entry.delete(0, END)
self.receipts_entry.insert(END, studentInfo[1])
self.studentname_entry.delete(0, END)
self.studentname_entry.insert(END, studentInfo[2])
self.collegeAdmin_entry.delete(0, END)
self.collegeAdmin_entry.insert(END, studentInfo[3])
self.Date_entry.delete(0, END)
self.Date_entry.insert(END, studentInfo[4])
self.collegeBranch_entry.delete(0, END)
self.collegeBranch_entry.insert(END, studentInfo[5])
self.semister_entry.delete(0, END)
self.semister_entry.insert(END, studentInfo[6])
self.tot_entry.delete(0, END)
self.tot_entry.insert(END, studentInfo[7])
self.moneyPaid_entry.delete(0, END)
self.moneyPaid_entry.insert(END, studentInfo[8])
self.studdenDdue_entry.delete(0, END)
self.studdenDdue_entry.insert(END, studentInfo[9])
except IndexError:
pass

def Insert():
if (len(self.admin.get()) != 0):
College_Fee_Backend.insert(self.receipts.get(), self.name.get(), self.admin.get(), self.date.get(),
self.branch.get(), self.semister.get(), self.total.get(), self.paid.get(),
self.due.get())
self.list.delete(0, END)
self.list.insert(END, (self.receipts.get(), self.name.get(), self.admin.get(), self.date.get(),
self.branch.get(), self.semister.get(), self.total.get(), self.paid.get(),
self.due.get()))

def View():
self.list.delete(0, END)
for row in College_Fee_Backend.view():
self.list.insert(END, row, str(' '))

def Reset():
self.receipts.set(' ')
self.name.set(' ')
self.admin.set(' ')
#self.date.set(' ')
self.branch.set(' ')
self.semister.set(' ')
self.paid.set(' ')
self.due.set(' ')
self.Display.delete('1.0', END)
self.list.delete(0, END)

def Delete():
College_Fee_Backend.delete(studentInfo[0])
Reset()
View()

def Receipt():
self.Display.delete('1.0', END)
self.Display.insert(END, '\t\tRECEIPT' + '\n\n')
self.Display.insert(
END, '\tReceipt No.\t :' + self.receipts.get() + '\n')
self.Display.insert(END, '\tStudent Name :' +
self.name.get() + '\n')
self.Display.insert(END, '\tAdmission No.\t:' +
self.admin.get() + '\n')
self.Display.insert(
END, '\tDate\t :' + self.date.get() + '\n')
self.Display.insert(
END, '\tBranch\t :' + self.branch.get() + '\n')
self.Display.insert(
END, '\tSemester \t :' + self.semister.get() + '\n\n')

x1 = (self.var_1.get())
x2 = (self.paid.get())
x3 = (x1 - x2)

self.Display.insert(END, '\tTotal Amount :' + str(x1) + '\n')
self.Display.insert(END, '\tPaid Amount :' + str(x2) + '\n')
self.Display.insert(END, '\tBalance\t :' + str(x3) + '\n')

self.due.set(x3)

def Search():
self.list.delete(0, END)
for row in College_Fee_Backend.search(self.receipts.get(), self.name.get(), self.admin.get(), self.date.get(),
self.branch.get(), self.semister.get(), self.total.get(), self.paid.get(),
self.due.get()):
self.list.insert(END, row, str(' '))

def Update():
College_Fee_Backend.delete(studentInfo[0])
Insert()

def Exit():
Exit = tkinter.messagebox.askyesno(
'Attention', 'Confirm, if you want to Exit')
if Exit > 0:
root.destroy()
return


College_Main_Frame = Frame(self.master, bg='Navajo white')
College_Main_Frame.grid()

College_Title_Frame = LabelFrame(
College_Main_Frame, width=1350, height=100, bg='Navajo white', relief='ridge', bd=15)
College_Title_Frame.pack(side=TOP)

self.lblTitle = Label(College_Title_Frame, font=('arial', 40, 'bold'), text='FEE REPORT',
bg='navajowhite', padx=13)
self.lblTitle.grid(padx=400)

College_Data_Frame = Frame(College_Main_Frame, width=1350, height=350,
bg='Navajo white', relief='ridge', bd=15)
College_Data_Frame.pack(side=TOP, padx=15)

College_Frame_1 = LabelFrame(College_Data_Frame, width=850, height=350, bg='Navajo white', relief='ridge', bd=8,
text='Informations', font=('arial', 15, 'bold'))
College_Frame_1.pack(side=LEFT, padx=10)

College_Frame_2 = LabelFrame(College_Data_Frame, width=495, height=350, bg='Navajo white', relief='ridge', bd=8,
text='Fee Receipt', font=('arial', 15, 'bold'))
College_Frame_2.pack(side=RIGHT, padx=10)

College_List_Frame = Frame(College_Main_Frame, width=1350, height=150,
bg='Navajo white', relief='ridge', bd=15)
College_List_Frame.pack(side=TOP, padx=15)

Btn_Frame = Frame(College_Main_Frame, width=1350, height=80,
bg='Navajo white', relief='ridge', bd=15)
Btn_Frame.pack(side=TOP)


self.receipts_lbl = Label(College_Frame_1, text='Receipt No. : ', font=(
'arial', 14, 'bold'), bg='Navajo white')
self.receipts_lbl.grid(row=0, column=0, padx=15, sticky=W)

self.studentName_lbl = Label(College_Frame_1, text='Student Name : ', font=(
'arial', 14, 'bold'), bg='Navajo white')
self.studentName_lbl.grid(row=1, column=0, padx=15, sticky=W)

self.collegeAdmin_lbl = Label(College_Frame_1, text='Admission No. : ', font=(
'arial', 14, 'bold'), bg='Navajo white')
self.collegeAdmin_lbl.grid(row=2, column=0, padx=15, sticky=W)

self.Date_lbl = Label(College_Frame_1, text='Date : ', font=(
'arial', 14, 'bold'), bg='Navajo white')
self.Date_lbl.grid(row=3, column=0, padx=15, sticky=W)

self.college_branch_lbl = Label(College_Frame_1, text='Branch : ', font=(
'arial', 14, 'bold'), bg='Navajo white')
self.college_branch_lbl.grid(row=4, column=0, padx=15, sticky=W)

self.semister_lbl = Label(College_Frame_1, text='Semester : ', font=(
'arial', 14, 'bold'), bg='Navajo white')
self.semister_lbl.grid(row=5, column=0, padx=15, sticky=W)

self.total_lbl = Label(College_Frame_1, text='TOTAL AMOUNT : ', font=(
'arial', 14, 'bold'), bg='Navajo white')
self.total_lbl.grid(row=2, column=2, padx=5, sticky=W)

self.paid_lbl = Label(College_Frame_1, text='PAID AMOUNT : ', font=(
'arial', 14, 'bold'), bg='Navajo white')
self.paid_lbl.grid(row=3, column=2, padx=5, sticky=W)

self.due_lbl = Label(College_Frame_1, text='BALANCE : ', font=(
'arial', 14, 'bold'), bg='Navajo white')
self.due_lbl.grid(row=4, column=2, padx=5, sticky=W)


self.var_1 = DoubleVar(College_Frame_1, value='36265')
d1 = datetime.date.today()
self.date.set(d1)

self.receipts_entry = Entry(College_Frame_1, font=(
'arial', 14), textvariable=self.receipts)
self.receipts_entry.grid(row=0, column=1, padx=15, pady=5)

self.studentname_entry = Entry(College_Frame_1, font=(
'arial', 14), textvariable=self.name)
self.studentname_entry.grid(row=1, column=1, padx=15, pady=5)

self.collegeAdmin_entry = Entry(College_Frame_1, font=(
'arial', 14), textvariable=self.admin)
self.collegeAdmin_entry.grid(row=2, column=1, padx=15, pady=5)

self.Date_entry = Entry(College_Frame_1, font=(
'arial', 14), textvariable=self.date)
self.Date_entry.grid(row=3, column=1, padx=15, pady=5)

self.collegeBranch_entry = ttk.Combobox(College_Frame_1, values=(' ', 'CSE', 'IT', 'ETC/ET&T', 'Mechanical Engineer', 'Civil Engineer', 'IT/CT', 'Electrical Engineer'),
font=('arial', 14), width=19, textvariable=self.branch)
self.collegeBranch_entry.grid(row=4, column=1, padx=15, pady=5)

self.semister_entry = ttk.Combobox(College_Frame_1, values=(' ', 'FIRST', 'SECOND', 'THIRD'), font=('arial', 14), width=19,
textvariable=self.semister)
self.semister_entry.grid(row=5, column=1, padx=15, pady=5)

self.tot_entry = Entry(College_Frame_1, font=(
'arial', 14), width=10, textvariable=self.var_1, state='readonly')
self.tot_entry.grid(row=2, column=3, padx=8, pady=5)

self.moneyPaid_entry = Entry(College_Frame_1, font=(
'arial', 14), width=10, textvariable=self.paid)
self.moneyPaid_entry.grid(row=3, column=3, pady=5)

self.studdenDdue_entry = Entry(College_Frame_1, font=(
'arial', 14), width=10, textvariable=self.due)
self.studdenDdue_entry.grid(row=4, column=3, pady=7)


self.Display = Text(College_Frame_2, width=42, height=12,
font=('arial', 14, 'bold'))
self.Display.grid(row=0, column=0, padx=3)

sb = Scrollbar(College_List_Frame)
sb.grid(row=0, column=1, sticky='ns')

self.list = Listbox(College_List_Frame, font=(
'arial', 13, 'bold'), width=140, height=8)
self.list.bind('<<ListboxSelect>>', Tuple)
self.list.grid(row=0, column=0)
sb.config(command=self.list.yview)


button_Save = Button(Btn_Frame, text='SAVE', font=(
'arial', 14, 'bold'), width=10, command=Insert)
button_Save.grid(row=0, column=0, padx=5, pady=5)

button_display = Button(Btn_Frame, text='DISPLAY', font=(
'arial', 14, 'bold'), width=10, command=View)
button_display.grid(row=0, column=1, padx=5, pady=5)

button_Reset = Button(Btn_Frame, text='RESET', font=(
'arial', 14, 'bold'), width=10, command=Reset)
button_Reset.grid(row=0, column=2, padx=5, pady=5)

button_Reset = Button(Btn_Frame, text='UPDATE', font=(
'arial', 14, 'bold'), width=10, command=Update)
button_Reset.grid(row=0, column=3, padx=5, pady=5)

button_Search = Button(Btn_Frame, text='SEARCH', font=(
'arial', 14, 'bold'), width=10, command=Search)
button_Search.grid(row=0, column=4, padx=5, pady=5)

button_Delete = Button(Btn_Frame, text='DELETE', font=(
'arial', 14, 'bold'), width=10, command=Delete)
button_Delete.grid(row=0, column=5, padx=5, pady=5)

button_Receipt = Button(Btn_Frame, text='RECEIPT', font=(
'arial', 14, 'bold'), width=10, command=Receipt)
button_Receipt.grid(row=0, column=6, padx=5, pady=5)

button_Exit = Button(Btn_Frame, text='EXIT', font=(
'arial', 14, 'bold'), width=10, command=Exit)
button_Exit.grid(row=0, column=7, padx=5, pady=5)


root = Tk()
obj = college_fee(root)
root.mainloop()
```
### 📌 Here's the full documentation for the [College Management System in Python](https://itsourcecode.com/free-projects/python-projects/college-management-system-in-python-with-source-code/)
---
## Related Articles
* **[College Management System Project in PHP and MySQL](https://itsourcecode.com/free-projects/php-project/college-management-system-project-in-php-and-mysql/)**
* **[College Management System Using Django](https://itsourcecode.com/free-projects/python-projects/college-management-system-project-in-django-with-source-code/)**
* **[College Management System Project in Laravel with Source Code](https://itsourcecode.com/free-projects/laravel/college-management-system-project-in-laravel-with-source-code/)**
* **[College Management System in C with Source Code](https://itsourcecode.com/free-projects/c-projects/college-management-system-project-in-c-language-with-source-code/)**
* **[College Management System in React JS](https://itsourcecode.com/free-projects/reactjs/college-management-system-project-in-react-js-with-source-code/)**
* **[DFD for College Management System](https://itsourcecode.com/uml/college-management-system-dfd-level-0-1-2-best-data-flow-diagrams/)**
* **[College Management System Class Diagram](https://itsourcecode.com/uml/college-management-system-class-diagram-uml/)**
* **[College Management System Use Case Diagram](https://itsourcecode.com/uml/college-management-system-use-case-diagram/)**
* **[College Management System Sequence Diagram](https://itsourcecode.com/uml/college-management-system-sequence-diagram-uml/)**
* **[Activity Diagram of College Management System](https://itsourcecode.com/uml/activity-diagram-for-college-management-system/)**
* **[College Management System ER Diagram](https://itsourcecode.com/uml/college-management-system-er-diagram-entity-relationship-diagrams/)**



