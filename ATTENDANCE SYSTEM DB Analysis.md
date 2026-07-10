**ATTENDANCE SYSTEM DB Analysis**



**Students**
1.Id
3.Names(full names)
4.Sex(M \& F)
5.DOB
6.phone No
7.Reg Number(year-0001)ex:2026-0001,2026-0002
8.Address(province,district,sector,cell,village)
9.Parent's Names
10.Parent's phone nbr
11.user added
12.DateAdded
13.Status(active,weekend,dismissed,inactive)





&#x20;***VALUE-OBJECTS***



*EDU-lEVEL
1.Id
2.Name(primary,secondary,etc)*



*FACULTY
1.Id
3.names(PCB)*



*DEPARTMENTS
1.Id
2.name(SCIENCE,LANGUAGES)*



**CLASSES**
1.ID

2.edulevelId
3.faculty
4.Department

5.name


**Class-Student**

1.idClass
2.IdStudent



**Attendance**
1.id
2.studentId
3.classeId
4.Date\&Time
5.status(absent,present)






