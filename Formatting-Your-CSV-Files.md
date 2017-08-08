There are various CSV Files that are required as input to the algorithm. These files must be formatted very specifically such that the program can read in the data contained in them.

# Student File

The student file should contain information about what classes every student wants to take. It should contain both the student's requests and their alternative course options. Each student should have his/her own line. The line should start with an unique identifier (could be a first and last name or an id number), followed by all the course codes of the courses the student is requesting, each item separated by a comma. Alternate requests, if present, should be placed after all the requested courses.

## Sample
      221080,1001,2707,0842CE,1730A,2301,2031CC,1201A,1113AAF,0397A,1162DPPA,1122CT
      221083,1001,2707,0842CE,1730A,2301,2031CC,1205A,0397A,1122CT,1113AAF,0833
      221086,1001,2707,0842CE,1730A,2301,2031CC,1201A,1162DPPA,1122CT,0833,0397A
      221089,1001,2707,0842CE,1730A,2301,2031CC,1281A,1122CT,1113AAF,1162DPPA,0397A
      221092,1001,2707,0842CE,1730A,2301,2031CC,1205A,1122CT,0397A,1162DPPA,0833

In this example the six digit codes are student identifiers, and following these identifiers are the course codes. This data set assumes eight school periods for the student as well as two alternates.

# Teacher File

The teacher file should contain information about what classes each teacher is qualified to teach. Each teacher should have his/her own line. Each line should start with an unique identifier (could be a number or a last name), followed by the course codes of every course the teacher is qualified to teach. Each item should be separated by a comma. The number of course codes following a teacher does not have to be uniform.

## Sample
     mduchow,1730A,1731,1723B,1731U
     tesbensen,2031CC,3034CC,2041,2053,2058AP
     jgalbraith,0397A,0397HNB,0397HNC,0397HND
     khigbee,1001,1002,1003,0842CE
     jhockett,2301,1401
In this example, the names of the teachers are first initials followed by a last name, and all the following codes represent the courses that the teachers are allowed to teach. Not all of the teachers are qualified to teach the same number of courses.


# Course File
The course file should contain information about the attributes of every course. The file should contain the course code and whether or not the course is required. Each course should have its own line. The line should begin with the course code. This file should contain the course code for every course code in your teacher and student files. Separated from the course code by a comma, the required status should follow. This value should be true if the course is required and false if the course is not required.

##Sample

     1715AP,true
     2058AP,true
     1205C,true
     1201D,true
     1905B,false
     1905H,false

The leading code is the course code which is followed by the true/false value that indicates whether a course is required.