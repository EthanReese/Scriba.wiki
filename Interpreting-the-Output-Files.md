
There will be 4 text files outputted by this program: studentOutput.txt, sectionOutput.txt, teacherOutput.txt and classListOutput.txt. Each file will have a header describing the data.

# Student Output

The student output file (studentOutput.txt) displays all of the students and their schedules. The student id of a student will be displayed on a row with the following row having their schedule. their schedule will be formatted to display the course id of their first period class and the id of the teacher in parentheses. Following this will be their second period class and teacher and so on and so on.

## Sample 
    Student:
    Per. 1(teacher), Per. 2(teacher), ...
    221080:
    0842CE(kdiamond)2031CC(jcho)1001(rmaack)1730A(jminato)0397A(New Teacher)1201A(jcoleman)2707(mcampeau)2301(dwells)
    221083:
    1730A(mduchow)1001(kanderson)1205A(amumford)2707(mcampeau)0397A(New Teacher)2301(jhockett)0842CE(kdiamond)2031CC(jcho)
    221086:
    0397A(nnohner)2301(jhockett)2031CC(jcho)1001(rmaack)0842CE(kdiamond)1730A(jminato)2707(mcampeau)1201A(jcoleman)
    221089:
    0397A(nnohner)1281A(eluther)2301(jhockett)0842CE(kdiamond)2707(mcampeau)1001(rmaack)1730A(jminato)2031CC(jcho)
    221092:
    1730A(mduchow)2031CC(jcho)2301(jhockett)0842CE(kdiamond)2707(mcampeau)1205A(amumford)0397A(New Teacher)1001(rmaack)
The first student, student 221080, has class 0842CE taught by kdiamond first period, class 2031CC taught by jcho second period etc. The second student , student 221083, has course 1730A taught by mduchow first period and 1001 taught by kanderson second period etc. The output names will match the input names, so if you input student names, course names and/or teacher names, the output will be those names instead of numbers or a mix.

# Teacher Output
The teacher output (teacherOutut.txt) displays each teacher and the classes they are teaching. On each row, a teacher's id will be displayed followed by the courses they are teaching in the order of periods. The first course that is displayed is what they are teaching first , the second course displayed is the course they are teaching second period and so on and so on.
## Sample
    Teacher,Per. 1, Per. 2, ...
    kanderson: 1001, 1001, 1002, 1002, 1001, Free, Free, Free, 
    cbartlo: 0397HNB, Free, 2058AP, 2058AP, 0397HNB, Free, Free, 0397HNC, 
    abutterfield: 1164A, 1164A, 1164B, 1164B, 1164A, 1164A, 1164B, Free, 
    ncaldwell: 1122CT, 1122CT, Free, 1122CT, Free, 1122CT, 1122CT, 1122CT, 
    mcampeau: 2707, 2707, 2707, 2707, 2707, Free, 2707, 2707,
The first teacher, kanderson, is teaching course 1001 for her first two periods, 1002 for her third and fourth periods and 1001 again for her fifth period. She also has her last three periods free. The second teacher, cbartlo, has course 0397HNB first period, doesn't have a class second period, has 2058AP third period etc.

    New Teacher: Free, 1281B, Free, Free, Free, Free, Free, Free, 
    New Teacher: Free, Free, 1201C, Free, Free, 1201C, Free, Free, 
    New Teacher: Free, Free, Free, Free, 1201D, 1201D, 1201D, Free,
This part of the teacher output displays the classes that need teachers. This data shows that course 1281B needs a teacher for second period, 1201C needs a teacher for periods three and six and 1201D needs a teacher for periods five, six and seven.

    Teachers to be Fired: 
    mcarlson
    jrishel
    generic1
    generic2
This shows that the teachers mcarlson, jrishel, generic1 and generic2 have no classes and are no longer needed

# Section Output
The section output(sectionOutput.txt) shows each of the sections, who teaches them and the number of students in that section. Organized by period, the course code, the id of the teacher teaching the class and the number of students in the class are displayed on each line.
##Sample

    Course, Teacher, # of Students
    Period: 1
    1001, kanderson, 39 students
    2707, mcampeau, 37 students
    0842CE, kdiamond, 40 students
    1730A, mduchow, 38 students
    2301, jhockett, 21 students
This shows that in period 1, kanderson is teaching 1001 to 39 students, mcampeau if teaching 2707 to 37 students, kdiamond is teaching 0842CE to 40 students etc.

# Class List Output

The class list output(classListOutput.txt) shows a more detailed view of the section output, and contains all the information that the other outputs contain. The class list output is organized by period and displays the course code and the teacher id like the section output, but instead of the number of students in that sections, it displays the id of each student.

  