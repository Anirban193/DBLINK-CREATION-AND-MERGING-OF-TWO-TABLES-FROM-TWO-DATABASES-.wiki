_**CREATION OF PUBLIC DATABASE LINK IN SERVER PROD AND RELATING IT WITH SERVER ORACLE:**_

_**TERMINAL 1**_

_**PROD DATABASE AS SOURCE:****

login as: oracle
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.135                               │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Thu Oct 23 18:55:38 2025
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Oct 23 19:03:00 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.

Total System Global Area 1526722880 bytes
Fixed Size                  8896832 bytes
Variable Size             905969664 bytes
Database Buffers          603979776 bytes
Redo Buffers                7876608 bytes
Database mounted.
Database opened.
SQL> !netmgr

^C^Z
Network error: Software caused connection abort

─────────────────────────────────────────────────────────────────────────────────────────────────────────────

Session stopped
    - Press <Return> to exit tab
    - Press R to restart session
    - Press S to save terminal output to file

Network error: Connection timed out

─────────────────────────────────────────────────────────────────────────────────────────────────────────────

Session stopped
    - Press <Return> to exit tab
    - Press R to restart session
    - Press S to save terminal output to file
login as: oracle
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.135                               │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Thu Oct 23 19:12:22 2025 from anirbanbasak.lan
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Oct 23 19:12:53 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> !netmgr

SQL> !lsnrctl start listener

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 23-OCT-2025 19:15:18

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Starting /u01/app/oracle/product/19.0.0/dbhome_1/bin/tnslsnr: please wait...

TNSLSNR for Linux: Version 19.0.0.0.0 - Production
System parameter file is /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Log messages written to /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml
Listening on: (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=192.168.31.135)(PORT=1521)))

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=192.168.31.135)(PORT=1521)))
STATUS of the LISTENER
------------------------
Alias                     listener
Version                   TNSLSNR for Linux: Version 19.0.0.0.0 - Production
Start Date                23-OCT-2025 19:15:19
Uptime                    0 days 0 hr. 0 min. 0 sec
Trace Level               off
Security                  ON: Local OS Authentication
SNMP                      OFF
Listener Parameter File   /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora
Listener Log File         /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml
Listening Endpoints Summary...
  (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=192.168.31.135)(PORT=1521)))
Services Summary...
Service "prod" has 1 instance(s).
  Instance "prod", status UNKNOWN, has 1 handler(s) for this service...
The command completed successfully

SQL> show user
USER is "SYS"
SQL> conn scott / oracle
Connected.
SQL> show user
USER is "SCOTT"
SQL> select * from emp;

     EMPNO ENAME      JOB              MGR HIREDATE         SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7369 SMITH      CLERK           7902 17-DEC-80        800
        20

      7499 ALLEN      SALESMAN        7698 20-FEB-81       1600        300
        30

      7521 WARD       SALESMAN        7698 22-FEB-81       1250        500
        30


     EMPNO ENAME      JOB              MGR HIREDATE         SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7566 JONES      MANAGER         7839 02-APR-81       2975
        20

      7654 MARTIN     SALESMAN        7698 28-SEP-81       1250       1400
        30

      7698 BLAKE      MANAGER         7839 01-MAY-81       2850
        30


     EMPNO ENAME      JOB              MGR HIREDATE         SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7782 CLARK      MANAGER         7839 09-JUN-81       2450
        10

      7788 SCOTT      ANALYST         7566 19-APR-87       3000
        20

      7839 KING       PRESIDENT            17-NOV-81       5000
        10


     EMPNO ENAME      JOB              MGR HIREDATE         SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7844 TURNER     SALESMAN        7698 08-SEP-81       1500          0
        30

      7876 ADAMS      CLERK           7788 23-MAY-87       1100
        20

      7900 JAMES      CLERK           7698 03-DEC-81        950
        30


     EMPNO ENAME      JOB              MGR HIREDATE         SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7902 FORD       ANALYST         7566 03-DEC-81       3000
        20

      7934 MILLER     CLERK           7782 23-JAN-82       1300
        10


14 rows selected.

SQL> set lin 200 pages 200
SQL> /

     EMPNO ENAME      JOB              MGR HIREDATE         SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH      CLERK           7902 17-DEC-80        800                    20
      7499 ALLEN      SALESMAN        7698 20-FEB-81       1600        300         30
      7521 WARD       SALESMAN        7698 22-FEB-81       1250        500         30
      7566 JONES      MANAGER         7839 02-APR-81       2975                    20
      7654 MARTIN     SALESMAN        7698 28-SEP-81       1250       1400         30
      7698 BLAKE      MANAGER         7839 01-MAY-81       2850                    30
      7782 CLARK      MANAGER         7839 09-JUN-81       2450                    10
      7788 SCOTT      ANALYST         7566 19-APR-87       3000                    20
      7839 KING       PRESIDENT            17-NOV-81       5000                    10
      7844 TURNER     SALESMAN        7698 08-SEP-81       1500          0         30
      7876 ADAMS      CLERK           7788 23-MAY-87       1100                    20
      7900 JAMES      CLERK           7698 03-DEC-81        950                    30
      7902 FORD       ANALYST         7566 03-DEC-81       3000                    20
      7934 MILLER     CLERK           7782 23-JAN-82       1300                    10

14 rows selected.

SQL> update emp@dblink set name='SMITH1' where empno=7369;
update emp@dblink set name='SMITH1' where empno=7369
           *
ERROR at line 1:
ORA-02019: connection description for remote database not found


SQL>  select * from emp;

     EMPNO ENAME      JOB              MGR HIREDATE         SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH1     CLERK           7902 17-DEC-80        800                    20
      7499 ALLEN      SALESMAN        7698 20-FEB-81       1600        300         30
      7521 WARD       SALESMAN        7698 22-FEB-81       1250        500         30
      7566 JONES      MANAGER         7839 02-APR-81       2975                    20
      7654 MARTIN     SALESMAN        7698 28-SEP-81       1250       1400         30
      7698 BLAKE      MANAGER         7839 01-MAY-81       2850                    30
      7782 CLARK      MANAGER         7839 09-JUN-81       2450                    10
      7788 SCOTT      ANALYST         7566 19-APR-87       3000                    20
      7839 KING       PRESIDENT            17-NOV-81       5000                    10
      7844 TURNER     SALESMAN        7698 08-SEP-81       1500          0         30
      7876 ADAMS      CLERK           7788 23-MAY-87       1100                    20
      7900 JAMES      CLERK           7698 03-DEC-81        950                    30
      7902 FORD       ANALYST         7566 03-DEC-81       3000                    20
      7934 MILLER     CLERK           7782 23-JAN-82       1300                    10

14 rows selected.

SQL> select * from emp@dblink;
select * from emp@dblink
                  *
ERROR at line 1:
ORA-02019: connection description for remote database not found

_**TERMIANL 2 WITH PROD DATABASE:**_

    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.135                               │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Thu Oct 23 18:59:35 2025 from anirbanbasak.lan
[oracle@localhost ~]$ su root
Password:
[root@localhost oracle]# systemctl stop firewalld
[root@localhost oracle]# systemctl disable firewalld
[root@localhost oracle]# systemctl stop firewalld
[root@localhost oracle]# systemctl disable firewalld
[root@localhost oracle]#


_**TERMINAL 2 WITH ORACLE DATABASE WHERE DBLINK IS CREATED:**_

login as: oracle
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.36                                │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Thu Oct 23 18:58:51 2025
[oracle@localhost ~]$
Network error: Software caused connection abort

───────────────────────────────────────────────────────────────────────────────────────────

Session stopped
    - Press <Return> to exit tab
    - Press R to restart session
    - Press S to save terminal output to file
login as: oracle
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.36                                │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Thu Oct 23 19:11:47 2025 from anirbanbasak.lan
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? orcl
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Oct 23 19:16:41 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size                  8896880 bytes
Variable Size             905969664 bytes
Database Buffers          620756992 bytes
Redo Buffers                7876608 bytes
Database mounted.
Database opened.
SQL> !netmgr

SQL> !tnsping prod

TNS Ping Utility for Linux: Version 19.0.0.0.0 - Production on 23-OCT-2025 19:31:38

Copyright (c) 1997, 2019, Oracle.  All rights reserved.

Used parameter files:


Used TNSNAMES adapter to resolve the alias
Attempting to contact (DESCRIPTION = (ADDRESS_LIST = (ADDRESS = (PROTOCOL = TCP)(HOST = 192                  .168.31.135)(PORT = 1521))) (CONNECT_DATA = (SERVICE_NAME = prod)))
OK (10 msec)

SQL> create public database link dblink connect to scott identified by oracle using 'prod';

Database link created.

SQL> select sysdate from dual;

SYSDATE
---------
23-OCT-25

SQL> select sysdate from dual@dblink;

SYSDATE
---------
23-OCT-25

SQL> select * from emp@dblink;

     EMPNO ENAME      JOB              MGR HIREDATE         SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7369 SMITH      CLERK           7902 17-DEC-80        800
        20

      7499 ALLEN      SALESMAN        7698 20-FEB-81       1600        300
        30

      7521 WARD       SALESMAN        7698 22-FEB-81       1250        500
        30


     EMPNO ENAME      JOB              MGR HIREDATE         SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7566 JONES      MANAGER         7839 02-APR-81       2975
        20

      7654 MARTIN     SALESMAN        7698 28-SEP-81       1250       1400
        30

      7698 BLAKE      MANAGER         7839 01-MAY-81       2850
        30


     EMPNO ENAME      JOB              MGR HIREDATE         SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7782 CLARK      MANAGER         7839 09-JUN-81       2450
        10

      7788 SCOTT      ANALYST         7566 19-APR-87       3000
        20

      7839 KING       PRESIDENT            17-NOV-81       5000
        10


     EMPNO ENAME      JOB              MGR HIREDATE         SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7844 TURNER     SALESMAN        7698 08-SEP-81       1500          0
        30

      7876 ADAMS      CLERK           7788 23-MAY-87       1100
        20

      7900 JAMES      CLERK           7698 03-DEC-81        950
        30


     EMPNO ENAME      JOB              MGR HIREDATE         SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7902 FORD       ANALYST         7566 03-DEC-81       3000
        20

      7934 MILLER     CLERK           7782 23-JAN-82       1300
        10


14 rows selected.

SQL> set lin 200 pages 200
SQL> /

     EMPNO ENAME      JOB              MGR HIREDATE         SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH      CLERK           7902 17-DEC-80        800                    20
      7499 ALLEN      SALESMAN        7698 20-FEB-81       1600        300         30
      7521 WARD       SALESMAN        7698 22-FEB-81       1250        500         30
      7566 JONES      MANAGER         7839 02-APR-81       2975                    20
      7654 MARTIN     SALESMAN        7698 28-SEP-81       1250       1400         30
      7698 BLAKE      MANAGER         7839 01-MAY-81       2850                    30
      7782 CLARK      MANAGER         7839 09-JUN-81       2450                    10
      7788 SCOTT      ANALYST         7566 19-APR-87       3000                    20
      7839 KING       PRESIDENT            17-NOV-81       5000                    10
      7844 TURNER     SALESMAN        7698 08-SEP-81       1500          0         30
      7876 ADAMS      CLERK           7788 23-MAY-87       1100                    20
      7900 JAMES      CLERK           7698 03-DEC-81        950                    30
      7902 FORD       ANALYST         7566 03-DEC-81       3000                    20
      7934 MILLER     CLERK           7782 23-JAN-82       1300                    10

14 rows selected.

SQL> update emp@dblink set name='SMITH1' where empno=7369;
update emp@dblink set name='SMITH1' where empno=7369
                      *
ERROR at line 1:
ORA-00904: "NAME": invalid identifier


SQL>  update emp@dblink set ename='SMITH1' where empno=7369;

1 row updated.

SQL> commit;

Commit complete.

SQL> select * from emp@dblink;

     EMPNO ENAME      JOB              MGR HIREDATE         SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH1     CLERK           7902 17-DEC-80        800                    20
      7499 ALLEN      SALESMAN        7698 20-FEB-81       1600        300         30
      7521 WARD       SALESMAN        7698 22-FEB-81       1250        500         30
      7566 JONES      MANAGER         7839 02-APR-81       2975                    20
      7654 MARTIN     SALESMAN        7698 28-SEP-81       1250       1400         30
      7698 BLAKE      MANAGER         7839 01-MAY-81       2850                    30
      7782 CLARK      MANAGER         7839 09-JUN-81       2450                    10
      7788 SCOTT      ANALYST         7566 19-APR-87       3000                    20
      7839 KING       PRESIDENT            17-NOV-81       5000                    10
      7844 TURNER     SALESMAN        7698 08-SEP-81       1500          0         30
      7876 ADAMS      CLERK           7788 23-MAY-87       1100                    20
      7900 JAMES      CLERK           7698 03-DEC-81        950                    30
      7902 FORD       ANALYST         7566 03-DEC-81       3000                    20
      7934 MILLER     CLERK           7782 23-JAN-82       1300                    10

14 rows selected.

SQL> select empno,ename,sal,dname from scott.dept,emp@dblink;

     EMPNO ENAME             SAL DNAME
---------- ---------- ---------- --------------
      7369 SMITH1            800 ACCOUNTING
      7499 ALLEN            1600 ACCOUNTING
      7521 WARD             1250 ACCOUNTING
      7566 JONES            2975 ACCOUNTING
      7654 MARTIN           1250 ACCOUNTING
      7698 BLAKE            2850 ACCOUNTING
      7782 CLARK            2450 ACCOUNTING
      7788 SCOTT            3000 ACCOUNTING
      7839 KING             5000 ACCOUNTING
      7844 TURNER           1500 ACCOUNTING
      7876 ADAMS            1100 ACCOUNTING
      7900 JAMES             950 ACCOUNTING
      7902 FORD             3000 ACCOUNTING
      7934 MILLER           1300 ACCOUNTING
      7369 SMITH1            800 RESEARCH
      7499 ALLEN            1600 RESEARCH
      7521 WARD             1250 RESEARCH
      7566 JONES            2975 RESEARCH
      7654 MARTIN           1250 RESEARCH
      7698 BLAKE            2850 RESEARCH
      7782 CLARK            2450 RESEARCH
      7788 SCOTT            3000 RESEARCH
      7839 KING             5000 RESEARCH
      7844 TURNER           1500 RESEARCH
      7876 ADAMS            1100 RESEARCH
      7900 JAMES             950 RESEARCH
      7902 FORD             3000 RESEARCH
      7934 MILLER           1300 RESEARCH
      7369 SMITH1            800 SALES
      7499 ALLEN            1600 SALES
      7521 WARD             1250 SALES
      7566 JONES            2975 SALES
      7654 MARTIN           1250 SALES
      7698 BLAKE            2850 SALES
      7782 CLARK            2450 SALES
      7788 SCOTT            3000 SALES
      7839 KING             5000 SALES
      7844 TURNER           1500 SALES
      7876 ADAMS            1100 SALES
      7900 JAMES             950 SALES
      7902 FORD             3000 SALES
      7934 MILLER           1300 SALES
      7369 SMITH1            800 OPERATIONS
      7499 ALLEN            1600 OPERATIONS
      7521 WARD             1250 OPERATIONS
      7566 JONES            2975 OPERATIONS
      7654 MARTIN           1250 OPERATIONS
      7698 BLAKE            2850 OPERATIONS
      7782 CLARK            2450 OPERATIONS
      7788 SCOTT            3000 OPERATIONS
      7839 KING             5000 OPERATIONS
      7844 TURNER           1500 OPERATIONS
      7876 ADAMS            1100 OPERATIONS
      7900 JAMES             950 OPERATIONS
      7902 FORD             3000 OPERATIONS
      7934 MILLER           1300 OPERATIONS

56 rows selected.

SQL>  select empno,ename,sal,dname,loc from scott.dept,emp@dblink;

     EMPNO ENAME             SAL DNAME          LOC
---------- ---------- ---------- -------------- -------------
      7369 SMITH1            800 ACCOUNTING     NEW YORK
      7499 ALLEN            1600 ACCOUNTING     NEW YORK
      7521 WARD             1250 ACCOUNTING     NEW YORK
      7566 JONES            2975 ACCOUNTING     NEW YORK
      7654 MARTIN           1250 ACCOUNTING     NEW YORK
      7698 BLAKE            2850 ACCOUNTING     NEW YORK
      7782 CLARK            2450 ACCOUNTING     NEW YORK
      7788 SCOTT            3000 ACCOUNTING     NEW YORK
      7839 KING             5000 ACCOUNTING     NEW YORK
      7844 TURNER           1500 ACCOUNTING     NEW YORK
      7876 ADAMS            1100 ACCOUNTING     NEW YORK
      7900 JAMES             950 ACCOUNTING     NEW YORK
      7902 FORD             3000 ACCOUNTING     NEW YORK
      7934 MILLER           1300 ACCOUNTING     NEW YORK
      7369 SMITH1            800 RESEARCH       DALLAS
      7499 ALLEN            1600 RESEARCH       DALLAS
      7521 WARD             1250 RESEARCH       DALLAS
      7566 JONES            2975 RESEARCH       DALLAS
      7654 MARTIN           1250 RESEARCH       DALLAS
      7698 BLAKE            2850 RESEARCH       DALLAS
      7782 CLARK            2450 RESEARCH       DALLAS
      7788 SCOTT            3000 RESEARCH       DALLAS
      7839 KING             5000 RESEARCH       DALLAS
      7844 TURNER           1500 RESEARCH       DALLAS
      7876 ADAMS            1100 RESEARCH       DALLAS
      7900 JAMES             950 RESEARCH       DALLAS
      7902 FORD             3000 RESEARCH       DALLAS
      7934 MILLER           1300 RESEARCH       DALLAS
      7369 SMITH1            800 SALES          CHICAGO
      7499 ALLEN            1600 SALES          CHICAGO
      7521 WARD             1250 SALES          CHICAGO
      7566 JONES            2975 SALES          CHICAGO
      7654 MARTIN           1250 SALES          CHICAGO
      7698 BLAKE            2850 SALES          CHICAGO
      7782 CLARK            2450 SALES          CHICAGO
      7788 SCOTT            3000 SALES          CHICAGO
      7839 KING             5000 SALES          CHICAGO
      7844 TURNER           1500 SALES          CHICAGO
      7876 ADAMS            1100 SALES          CHICAGO
      7900 JAMES             950 SALES          CHICAGO
      7902 FORD             3000 SALES          CHICAGO
      7934 MILLER           1300 SALES          CHICAGO
      7369 SMITH1            800 OPERATIONS     BOSTON
      7499 ALLEN            1600 OPERATIONS     BOSTON
      7521 WARD             1250 OPERATIONS     BOSTON
      7566 JONES            2975 OPERATIONS     BOSTON
      7654 MARTIN           1250 OPERATIONS     BOSTON
      7698 BLAKE            2850 OPERATIONS     BOSTON
      7782 CLARK            2450 OPERATIONS     BOSTON
      7788 SCOTT            3000 OPERATIONS     BOSTON
      7839 KING             5000 OPERATIONS     BOSTON
      7844 TURNER           1500 OPERATIONS     BOSTON
      7876 ADAMS            1100 OPERATIONS     BOSTON
      7900 JAMES             950 OPERATIONS     BOSTON
      7902 FORD             3000 OPERATIONS     BOSTON
      7934 MILLER           1300 OPERATIONS     BOSTON

56 rows selected.

**TERMINAL 2 WITH ORACLE DATABASE:**

login as: oracle
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.36                                │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Thu Oct 23 19:01:08 2025 from anirbanbasak.lan
[oracle@localhost ~]$ su root
Password:
[root@localhost oracle]# systemctl stop firewalld
[root@localhost oracle]# systemctl disable firewalld
Removed symlink /etc/systemd/system/multi-user.target.wants/firewalld.service.
Removed symlink /etc/systemd/system/dbus-org.fedoraproject.FirewallD1.service.
[root@localhost oracle]# su oracle
[oracle@localhost ~]$ pwd
/home/oracle
[oracle@localhost ~]$ cat /etc/oratab
#



# This file is used by ORACLE utilities.  It is created by root.sh
# and updated by either Database Configuration Assistant while creating
# a database or ASM Configuration Assistant while creating ASM instance.

# A colon, ':', is used as the field terminator.  A new line terminates
# the entry.  Lines beginning with a pound sign, '#', are comments.
#
# Entries are of the form:
#   $ORACLE_SID:$ORACLE_HOME:<N|Y>:
#
# The first and second fields are the system identifier and home
# directory of the database respectively.  The third field indicates
# to the dbstart utility that the database should , "Y", or should not,
# "N", be brought up at system boot time.
#
# Multiple entries with the same $ORACLE_SID are not allowed.
#
#
prod:/u01/app/oracle/product/19.0.0/dbhome_1:N
orcl:/u01/app/oracle/product/19.0.0/dbhome_1:N
MYDB:/u01/app/oracle/product/19.0.0/dbhome_1:N
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? orcl
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Oct 23 19:49:15 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> conn scott/oracle
Connected.
SQL> show user
USER is "SCOTT"
SQL> select * from tab;

TNAME
--------------------------------------------------------------------------------
TABTYPE        CLUSTERID
------------- ----------
BONUS
TABLE

DEPT
TABLE

EMP
TABLE


TNAME
--------------------------------------------------------------------------------
TABTYPE        CLUSTERID
------------- ----------
SALGRADE
TABLE


SQL> col tname for a20
SQL> col tabtype for a20
SQL> /

TNAME                TABTYPE               CLUSTERID
-------------------- -------------------- ----------
BONUS                TABLE
DEPT                 TABLE
EMP                  TABLE
SALGRADE             TABLE

SQL> desc dept
 Name                                      Null?    Type
 ----------------------------------------- -------- ----------------------------
 DEPTNO                                    NOT NULL NUMBER(2)
 DNAME                                              VARCHAR2(14)
 LOC                                                VARCHAR2(13)



SQL> select EMPLOYEE_ID,FIRST_NAME,LAST_NAME,SALARY,DEPARTMENT_NAME,LOCATION_ID from hr.departments,employees@dblink1;

EMPLOYEE_ID FIRST_NAME           LAST_NAME                     SALARY DEPARTMENT_NAME                LOCATION_ID
----------- -------------------- ------------------------- ---------- ------------------------------ -----------
        100 Steven               King                           24000 Administration                        1700
        101 Neena                Kochhar                        17000 Administration                        1700
        102 Lex                  De Haan                        17000 Administration                        1700
        103 Alexander            Hunold                          9000 Administration                        1700
        104 Bruce                Ernst                           6000 Administration                        1700
        105 David                Austin                          4800 Administration                        1700
        106 Valli                Pataballa                       4800 Administration                        1700
        107 Diana                Lorentz                         4200 Administration                        1700
        108 Nancy                Greenberg                      12008 Administration                        1700
        109 Daniel               Faviet                          9000 Administration                        1700
        110 John                 Chen                            8200 Administration                        1700
        111 Ismael               Sciarra                         7700 Administration                        1700
        112 Jose Manuel          Urman                           7800 Administration                        1700
        113 Luis                 Popp                            6900 Administration                        1700
        114 Den                  Raphaely                       11000 Administration                        1700
        115 Alexander            Khoo                            3100 Administration                        1700
        116 Shelli               Baida                           2900 Administration                        1700
        117 Sigal                Tobias                          2800 Administration                        1700
        118 Guy                  Himuro                          2600 Administration                        1700
        119 Karen                Colmenares                      2500 Administration                        1700
        120 Matthew              Weiss                           8000 Administration                        1700
        121 Adam                 Fripp                           8200 Administration                        1700
        122 Payam                Kaufling                        7900 Administration                        1700
        123 Shanta               Vollman                         6500 Administration                        1700
        124 Kevin                Mourgos                         5800 Administration                        1700
        125 Julia                Nayer                           3200 Administration                        1700
        126 Irene                Mikkilineni                     2700 Administration                        1700
        127 James                Landry                          2400 Administration                        1700
        128 Steven               Markle                          2200 Administration                        1700
        129 Laura                Bissot                          3300 Administration                        1700
        130 Mozhe                Atkinson                        2800 Administration                        1700
        131 James                Marlow                          2500 Administration                        1700
        132 TJ                   Olson                           2100 Administration                        1700
        133 Jason                Mallin                          3300 Administration                        1700
        134 Michael              Rogers                          2900 Administration                        1700
        135 Ki                   Gee                             2400 Administration                        1700
        136 Hazel                Philtanker                      2200 Administration                        1700
        137 Renske               Ladwig                          3600 Administration                        1700
        138 Stephen              Stiles                          3200 Administration                        1700
        139 John                 Seo                             2700 Administration                        1700
        140 Joshua               Patel                           2500 Administration                        1700
        141 Trenna               Rajs                            3500 Administration                        1700
        142 Curtis               Davies                          3100 Administration                        1700
        143 Randall              Matos                           2600 Administration                        1700
        144 Peter                Vargas                          2500 Administration                        1700
        145 John                 Russell                        14000 Administration                        1700
        146 Karen                Partners                       13500 Administration                        1700
        147 Alberto              Errazuriz                      12000 Administration                        1700
        148 Gerald               Cambrault                      11000 Administration                        1700
        149 Eleni                Zlotkey                        10500 Administration                        1700
        150 Peter                Tucker                         10000 Administration                        1700
        151 David                Bernstein                       9500 Administration                        1700
        152 Peter                Hall                            9000 Administration                        1700
        153 Christopher          Olsen                           8000 Administration                        1700
        154 Nanette              Cambrault                       7500 Administration                        1700
        155 Oliver               Tuvault                         7000 Administration                        1700
        156 Janette              King                           10000 Administration                        1700
        157 Patrick              Sully                           9500 Administration                        1700
        158 Allan                McEwen                          9000 Administration                        1700
        159 Lindsey              Smith                           8000 Administration                        1700
        160 Louise               Doran                           7500 Administration                        1700
        161 Sarath               Sewall                          7000 Administration                        1700
        162 Clara                Vishney                        10500 Administration                        1700
        163 Danielle             Greene                          9500 Administration                        1700
        164 Mattea               Marvins                         7200 Administration                        1700
        165 David                Lee                             6800 Administration                        1700
        166 Sundar               Ande                            6400 Administration                        1700
        167 Amit                 Banda                           6200 Administration                        1700
        168 Lisa                 Ozer                           11500 Administration                        1700
        169 Harrison             Bloom                          10000 Administration                        1700
        170 Tayler               Fox                             9600 Administration                        1700
        171 William              Smith                           7400 Administration                        1700
        172 Elizabeth            Bates                           7300 Administration                        1700
        173 Sundita              Kumar                           6100 Administration                        1700
        174 Ellen                Abel                           11000 Administration                        1700
        175 Alyssa               Hutton                          8800 Administration                        1700
        176 Jonathon             Taylor                          8600 Administration                        1700
        177 Jack                 Livingston                      8400 Administration                        1700
        178 Kimberely            Grant                           7000 Administration                        1700
        179 Charles              Johnson                         6200 Administration                        1700
        180 Winston              Taylor                          3200 Administration                        1700
        181 Jean                 Fleaur                          3100 Administration                        1700
        182 Martha               Sullivan                        2500 Administration                        1700
        183 Girard               Geoni                           2800 Administration                        1700
        184 Nandita              Sarchand                        4200 Administration                        1700
        185 Alexis               Bull                            4100 Administration                        1700
        186 Julia                Dellinger                       3400 Administration                        1700
        187 Anthony              Cabrio                          3000 Administration                        1700
        188 Kelly                Chung                           3800 Administration                        1700
        189 Jennifer             Dilly                           3600 Administration                        1700
        190 Timothy              Gates                           2900 Administration                        1700
        191 Randall              Perkins                         2500 Administration                        1700
        192 Sarah                Bell                            4000 Administration                        1700
        193 Britney              Everett                         3900 Administration                        1700
        194 Samuel               McCain                          3200 Administration                        1700
        195 Vance                Jones                           2800 Administration                        1700
        196 Alana                Walsh                           3100 Administration                        1700
        197 Kevin                Feeney                          3000 Administration                        1700
        198 Donald               OConnell                        2600 Administration                        1700
        199 Douglas              Grant                           2600 Administration                        1700
        200 Jennifer             Whalen                          4400 Administration                        1700
        201 Michael              Hartstein                      13000 Administration                        1700
        202 Pat                  Fay                             6000 Administration                        1700
        203 Susan                Mavris                          6500 Administration                        1700
        204 Hermann              Baer                           10000 Administration                        1700
        205 Shelley              Higgins                        12008 Administration                        1700
        206 William              Gietz                           8300 Administration                        1700
        100 Steven               King                           24000 Marketing                             1800
        101 Neena                Kochhar                        17000 Marketing                             1800
        102 Lex                  De Haan                        17000 Marketing                             1800
        103 Alexander            Hunold                          9000 Marketing                             1800
        104 Bruce                Ernst                           6000 Marketing                             1800
        105 David                Austin                          4800 Marketing                             1800
        106 Valli                Pataballa                       4800 Marketing                             1800
        107 Diana                Lorentz                         4200 Marketing                             1800
        108 Nancy                Greenberg                      12008 Marketing                             1800
        109 Daniel               Faviet                          9000 Marketing                             1800
        110 John                 Chen                            8200 Marketing                             1800
        111 Ismael               Sciarra                         7700 Marketing                             1800
        112 Jose Manuel          Urman                           7800 Marketing                             1800
        113 Luis                 Popp                            6900 Marketing                             1800
        114 Den                  Raphaely                       11000 Marketing                             1800
        115 Alexander            Khoo                            3100 Marketing                             1800
        116 Shelli               Baida                           2900 Marketing                             1800
        117 Sigal                Tobias                          2800 Marketing                             1800
        118 Guy                  Himuro                          2600 Marketing                             1800
        119 Karen                Colmenares                      2500 Marketing                             1800
        120 Matthew              Weiss                           8000 Marketing                             1800
        121 Adam                 Fripp                           8200 Marketing                             1800
        122 Payam                Kaufling                        7900 Marketing                             1800
        123 Shanta               Vollman                         6500 Marketing                             1800
        124 Kevin                Mourgos                         5800 Marketing                             1800
        125 Julia                Nayer                           3200 Marketing                             1800
        126 Irene                Mikkilineni                     2700 Marketing                             1800
        127 James                Landry                          2400 Marketing                             1800
        128 Steven               Markle                          2200 Marketing                             1800
        129 Laura                Bissot                          3300 Marketing                             1800
        130 Mozhe                Atkinson                        2800 Marketing                             1800
        131 James                Marlow                          2500 Marketing                             1800
        132 TJ                   Olson                           2100 Marketing                             1800
        133 Jason                Mallin                          3300 Marketing                             1800
        134 Michael              Rogers                          2900 Marketing                             1800
        135 Ki                   Gee                             2400 Marketing                             1800
        136 Hazel                Philtanker                      2200 Marketing                             1800
        137 Renske               Ladwig                          3600 Marketing                             1800
        138 Stephen              Stiles                          3200 Marketing                             1800
        139 John                 Seo                             2700 Marketing                             1800
        140 Joshua               Patel                           2500 Marketing                             1800
        141 Trenna               Rajs                            3500 Marketing                             1800
        142 Curtis               Davies                          3100 Marketing                             1800
        143 Randall              Matos                           2600 Marketing                             1800
        144 Peter                Vargas                          2500 Marketing                             1800
        145 John                 Russell                        14000 Marketing                             1800
        146 Karen                Partners                       13500 Marketing                             1800
        147 Alberto              Errazuriz                      12000 Marketing                             1800
        148 Gerald               Cambrault                      11000 Marketing                             1800
        149 Eleni                Zlotkey                        10500 Marketing                             1800
        150 Peter                Tucker                         10000 Marketing                             1800
        151 David                Bernstein                       9500 Marketing                             1800
        152 Peter                Hall                            9000 Marketing                             1800
        153 Christopher          Olsen                           8000 Marketing                             1800
        154 Nanette              Cambrault                       7500 Marketing                             1800
        155 Oliver               Tuvault                         7000 Marketing                             1800
        156 Janette              King                           10000 Marketing                             1800
        157 Patrick              Sully                           9500 Marketing                             1800
        158 Allan                McEwen                          9000 Marketing                             1800
        159 Lindsey              Smith                           8000 Marketing                             1800
        160 Louise               Doran                           7500 Marketing                             1800
        161 Sarath               Sewall                          7000 Marketing                             1800
        162 Clara                Vishney                        10500 Marketing                             1800
        163 Danielle             Greene                          9500 Marketing                             1800
        164 Mattea               Marvins                         7200 Marketing                             1800
        165 David                Lee                             6800 Marketing                             1800
        166 Sundar               Ande                            6400 Marketing                             1800
        167 Amit                 Banda                           6200 Marketing                             1800
        168 Lisa                 Ozer                           11500 Marketing                             1800
        169 Harrison             Bloom                          10000 Marketing                             1800
        170 Tayler               Fox                             9600 Marketing                             1800
        171 William              Smith                           7400 Marketing                             1800
        172 Elizabeth            Bates                           7300 Marketing                             1800
        173 Sundita              Kumar                           6100 Marketing                             1800
        174 Ellen                Abel                           11000 Marketing                             1800
        175 Alyssa               Hutton                          8800 Marketing                             1800
        176 Jonathon             Taylor                          8600 Marketing                             1800
        177 Jack                 Livingston                      8400 Marketing                             1800
        178 Kimberely            Grant                           7000 Marketing                             1800
        179 Charles              Johnson                         6200 Marketing                             1800
        180 Winston              Taylor                          3200 Marketing                             1800
        181 Jean                 Fleaur                          3100 Marketing                             1800
        182 Martha               Sullivan                        2500 Marketing                             1800
        183 Girard               Geoni                           2800 Marketing                             1800
        184 Nandita              Sarchand                        4200 Marketing                             1800
        185 Alexis               Bull                            4100 Marketing                             1800
        186 Julia                Dellinger                       3400 Marketing                             1800
        187 Anthony              Cabrio                          3000 Marketing                             1800
        188 Kelly                Chung                           3800 Marketing                             1800
        189 Jennifer             Dilly                           3600 Marketing                             1800
        190 Timothy              Gates                           2900 Marketing                             1800
        191 Randall              Perkins                         2500 Marketing                             1800
        192 Sarah                Bell                            4000 Marketing                             1800
        193 Britney              Everett                         3900 Marketing                             1800
        194 Samuel               McCain                          3200 Marketing                             1800
        195 Vance                Jones                           2800 Marketing                             1800
        196 Alana                Walsh                           3100 Marketing                             1800
        197 Kevin                Feeney                          3000 Marketing                             1800
        198 Donald               OConnell                        2600 Marketing                             1800
        199 Douglas              Grant                           2600 Marketing                             1800
        200 Jennifer             Whalen                          4400 Marketing                             1800
        201 Michael              Hartstein                      13000 Marketing                             1800
        202 Pat                  Fay                             6000 Marketing                             1800
        203 Susan                Mavris                          6500 Marketing                             1800
        204 Hermann              Baer                           10000 Marketing                             1800
        205 Shelley              Higgins                        12008 Marketing                             1800
        206 William              Gietz                           8300 Marketing                             1800
        100 Steven               King                           24000 Purchasing                            1700
        101 Neena                Kochhar                        17000 Purchasing                            1700
        102 Lex                  De Haan                        17000 Purchasing                            1700
        103 Alexander            Hunold                          9000 Purchasing                            1700
        104 Bruce                Ernst                           6000 Purchasing                            1700
        105 David                Austin                          4800 Purchasing                            1700
        106 Valli                Pataballa                       4800 Purchasing                            1700
        107 Diana                Lorentz                         4200 Purchasing                            1700
        108 Nancy                Greenberg                      12008 Purchasing                            1700
        109 Daniel               Faviet                          9000 Purchasing                            1700
        110 John                 Chen                            8200 Purchasing                            1700
        111 Ismael               Sciarra                         7700 Purchasing                            1700
        112 Jose Manuel          Urman                           7800 Purchasing                            1700
        113 Luis                 Popp                            6900 Purchasing                            1700
        114 Den                  Raphaely                       11000 Purchasing                            1700
        115 Alexander            Khoo                            3100 Purchasing                            1700
        116 Shelli               Baida                           2900 Purchasing                            1700
        117 Sigal                Tobias                          2800 Purchasing                            1700
        118 Guy                  Himuro                          2600 Purchasing                            1700
        119 Karen                Colmenares                      2500 Purchasing                            1700
        120 Matthew              Weiss                           8000 Purchasing                            1700
        121 Adam                 Fripp                           8200 Purchasing                            1700
        122 Payam                Kaufling                        7900 Purchasing                            1700
        123 Shanta               Vollman                         6500 Purchasing                            1700
        124 Kevin                Mourgos                         5800 Purchasing                            1700
        125 Julia                Nayer                           3200 Purchasing                            1700
        126 Irene                Mikkilineni                     2700 Purchasing                            1700
        127 James                Landry                          2400 Purchasing                            1700
        128 Steven               Markle                          2200 Purchasing                            1700
        129 Laura                Bissot                          3300 Purchasing                            1700
        130 Mozhe                Atkinson                        2800 Purchasing                            1700
        131 James                Marlow                          2500 Purchasing                            1700
        132 TJ                   Olson                           2100 Purchasing                            1700
        133 Jason                Mallin                          3300 Purchasing                            1700
        134 Michael              Rogers                          2900 Purchasing                            1700
        135 Ki                   Gee                             2400 Purchasing                            1700
        136 Hazel                Philtanker                      2200 Purchasing                            1700
        137 Renske               Ladwig                          3600 Purchasing                            1700
        138 Stephen              Stiles                          3200 Purchasing                            1700
        139 John                 Seo                             2700 Purchasing                            1700
        140 Joshua               Patel                           2500 Purchasing                            1700
        141 Trenna               Rajs                            3500 Purchasing                            1700
        142 Curtis               Davies                          3100 Purchasing                            1700
        143 Randall              Matos                           2600 Purchasing                            1700
        144 Peter                Vargas                          2500 Purchasing                            1700
        145 John                 Russell                        14000 Purchasing                            1700
        146 Karen                Partners                       13500 Purchasing                            1700
        147 Alberto              Errazuriz                      12000 Purchasing                            1700
        148 Gerald               Cambrault                      11000 Purchasing                            1700
        149 Eleni                Zlotkey                        10500 Purchasing                            1700
        150 Peter                Tucker                         10000 Purchasing                            1700
        151 David                Bernstein                       9500 Purchasing                            1700
        152 Peter                Hall                            9000 Purchasing                            1700
        153 Christopher          Olsen                           8000 Purchasing                            1700
        154 Nanette              Cambrault                       7500 Purchasing                            1700
        155 Oliver               Tuvault                         7000 Purchasing                            1700
        156 Janette              King                           10000 Purchasing                            1700
        157 Patrick              Sully                           9500 Purchasing                            1700
        158 Allan                McEwen                          9000 Purchasing                            1700
        159 Lindsey              Smith                           8000 Purchasing                            1700
        160 Louise               Doran                           7500 Purchasing                            1700
        161 Sarath               Sewall                          7000 Purchasing                            1700
        162 Clara                Vishney                        10500 Purchasing                            1700
        163 Danielle             Greene                          9500 Purchasing                            1700
        164 Mattea               Marvins                         7200 Purchasing                            1700
        165 David                Lee                             6800 Purchasing                            1700
        166 Sundar               Ande                            6400 Purchasing                            1700
        167 Amit                 Banda                           6200 Purchasing                            1700
        168 Lisa                 Ozer                           11500 Purchasing                            1700
        169 Harrison             Bloom                          10000 Purchasing                            1700
        170 Tayler               Fox                             9600 Purchasing                            1700
        171 William              Smith                           7400 Purchasing                            1700
        172 Elizabeth            Bates                           7300 Purchasing                            1700
        173 Sundita              Kumar                           6100 Purchasing                            1700
        174 Ellen                Abel                           11000 Purchasing                            1700
        175 Alyssa               Hutton                          8800 Purchasing                            1700
        176 Jonathon             Taylor                          8600 Purchasing                            1700
        177 Jack                 Livingston                      8400 Purchasing                            1700
        178 Kimberely            Grant                           7000 Purchasing                            1700
        179 Charles              Johnson                         6200 Purchasing                            1700
        180 Winston              Taylor                          3200 Purchasing                            1700
        181 Jean                 Fleaur                          3100 Purchasing                            1700
        182 Martha               Sullivan                        2500 Purchasing                            1700

EMPLOYEE_ID FIRST_NAME           LAST_NAME                     SALARY DEPARTMENT_NAME                LOCATION_ID
----------- -------------------- ------------------------- ---------- ------------------------------ -----------
        183 Girard               Geoni                           2800 Purchasing                            1700
        184 Nandita              Sarchand                        4200 Purchasing                            1700
        185 Alexis               Bull                            4100 Purchasing                            1700
        186 Julia                Dellinger                       3400 Purchasing                            1700
        187 Anthony              Cabrio                          3000 Purchasing                            1700
        188 Kelly                Chung                           3800 Purchasing                            1700
        189 Jennifer             Dilly                           3600 Purchasing                            1700
        190 Timothy              Gates                           2900 Purchasing                            1700
        191 Randall              Perkins                         2500 Purchasing                            1700
        192 Sarah                Bell                            4000 Purchasing                            1700
        193 Britney              Everett                         3900 Purchasing                            1700
        194 Samuel               McCain                          3200 Purchasing                            1700
        195 Vance                Jones                           2800 Purchasing                            1700
        196 Alana                Walsh                           3100 Purchasing                            1700
        197 Kevin                Feeney                          3000 Purchasing                            1700
        198 Donald               OConnell                        2600 Purchasing                            1700
        199 Douglas              Grant                           2600 Purchasing                            1700
        200 Jennifer             Whalen                          4400 Purchasing                            1700
        201 Michael              Hartstein                      13000 Purchasing                            1700
        202 Pat                  Fay                             6000 Purchasing                            1700
        203 Susan                Mavris                          6500 Purchasing                            1700
        204 Hermann              Baer                           10000 Purchasing                            1700
        205 Shelley              Higgins                        12008 Purchasing                            1700
        206 William              Gietz                           8300 Purchasing                            1700
        100 Steven               King                           24000 Human Resources                       2400
        101 Neena                Kochhar                        17000 Human Resources                       2400
        102 Lex                  De Haan                        17000 Human Resources                       2400
        103 Alexander            Hunold                          9000 Human Resources                       2400
        104 Bruce                Ernst                           6000 Human Resources                       2400
        105 David                Austin                          4800 Human Resources                       2400
        106 Valli                Pataballa                       4800 Human Resources                       2400
        107 Diana                Lorentz                         4200 Human Resources                       2400
        108 Nancy                Greenberg                      12008 Human Resources                       2400
        109 Daniel               Faviet                          9000 Human Resources                       2400
        110 John                 Chen                            8200 Human Resources                       2400
        111 Ismael               Sciarra                         7700 Human Resources                       2400
        112 Jose Manuel          Urman                           7800 Human Resources                       2400
        113 Luis                 Popp                            6900 Human Resources                       2400
        114 Den                  Raphaely                       11000 Human Resources                       2400
        115 Alexander            Khoo                            3100 Human Resources                       2400
        116 Shelli               Baida                           2900 Human Resources                       2400
        117 Sigal                Tobias                          2800 Human Resources                       2400
        118 Guy                  Himuro                          2600 Human Resources                       2400
        119 Karen                Colmenares                      2500 Human Resources                       2400
        120 Matthew              Weiss                           8000 Human Resources                       2400
        121 Adam                 Fripp                           8200 Human Resources                       2400
        122 Payam                Kaufling                        7900 Human Resources                       2400
        123 Shanta               Vollman                         6500 Human Resources                       2400
        124 Kevin                Mourgos                         5800 Human Resources                       2400
        125 Julia                Nayer                           3200 Human Resources                       2400
        126 Irene                Mikkilineni                     2700 Human Resources                       2400
        127 James                Landry                          2400 Human Resources                       2400
        128 Steven               Markle                          2200 Human Resources                       2400
        129 Laura                Bissot                          3300 Human Resources                       2400
        130 Mozhe                Atkinson                        2800 Human Resources                       2400
        131 James                Marlow                          2500 Human Resources                       2400
        132 TJ                   Olson                           2100 Human Resources                       2400
        133 Jason                Mallin                          3300 Human Resources                       2400
        134 Michael              Rogers                          2900 Human Resources                       2400
        135 Ki                   Gee                             2400 Human Resources                       2400
        136 Hazel                Philtanker                      2200 Human Resources                       2400
        137 Renske               Ladwig                          3600 Human Resources                       2400
        138 Stephen              Stiles                          3200 Human Resources                       2400
        139 John                 Seo                             2700 Human Resources                       2400
        140 Joshua               Patel                           2500 Human Resources                       2400
        141 Trenna               Rajs                            3500 Human Resources                       2400
        142 Curtis               Davies                          3100 Human Resources                       2400
        143 Randall              Matos                           2600 Human Resources                       2400
        144 Peter                Vargas                          2500 Human Resources                       2400
        145 John                 Russell                        14000 Human Resources                       2400
        146 Karen                Partners                       13500 Human Resources                       2400
        147 Alberto              Errazuriz                      12000 Human Resources                       2400
        148 Gerald               Cambrault                      11000 Human Resources                       2400
        149 Eleni                Zlotkey                        10500 Human Resources                       2400
        150 Peter                Tucker                         10000 Human Resources                       2400
        151 David                Bernstein                       9500 Human Resources                       2400
        152 Peter                Hall                            9000 Human Resources                       2400
        153 Christopher          Olsen                           8000 Human Resources                       2400
        154 Nanette              Cambrault                       7500 Human Resources                       2400
        155 Oliver               Tuvault                         7000 Human Resources                       2400
        156 Janette              King                           10000 Human Resources                       2400
        157 Patrick              Sully                           9500 Human Resources                       2400
        158 Allan                McEwen                          9000 Human Resources                       2400
        159 Lindsey              Smith                           8000 Human Resources                       2400
        160 Louise               Doran                           7500 Human Resources                       2400
        161 Sarath               Sewall                          7000 Human Resources                       2400
        162 Clara                Vishney                        10500 Human Resources                       2400
        163 Danielle             Greene                          9500 Human Resources                       2400
        164 Mattea               Marvins                         7200 Human Resources                       2400
        165 David                Lee                             6800 Human Resources                       2400
        166 Sundar               Ande                            6400 Human Resources                       2400
        167 Amit                 Banda                           6200 Human Resources                       2400
        168 Lisa                 Ozer                           11500 Human Resources                       2400
        169 Harrison             Bloom                          10000 Human Resources                       2400
        170 Tayler               Fox                             9600 Human Resources                       2400
        171 William              Smith                           7400 Human Resources                       2400
        172 Elizabeth            Bates                           7300 Human Resources                       2400
        173 Sundita              Kumar                           6100 Human Resources                       2400
        174 Ellen                Abel                           11000 Human Resources                       2400
        175 Alyssa               Hutton                          8800 Human Resources                       2400
        176 Jonathon             Taylor                          8600 Human Resources                       2400
        177 Jack                 Livingston                      8400 Human Resources                       2400
        178 Kimberely            Grant                           7000 Human Resources                       2400
        179 Charles              Johnson                         6200 Human Resources                       2400
        180 Winston              Taylor                          3200 Human Resources                       2400
        181 Jean                 Fleaur                          3100 Human Resources                       2400
        182 Martha               Sullivan                        2500 Human Resources                       2400
        183 Girard               Geoni                           2800 Human Resources                       2400
        184 Nandita              Sarchand                        4200 Human Resources                       2400
        185 Alexis               Bull                            4100 Human Resources                       2400
        186 Julia                Dellinger                       3400 Human Resources                       2400
        187 Anthony              Cabrio                          3000 Human Resources                       2400
        188 Kelly                Chung                           3800 Human Resources                       2400
        189 Jennifer             Dilly                           3600 Human Resources                       2400
        190 Timothy              Gates                           2900 Human Resources                       2400
        191 Randall              Perkins                         2500 Human Resources                       2400
        192 Sarah                Bell                            4000 Human Resources                       2400
        193 Britney              Everett                         3900 Human Resources                       2400
        194 Samuel               McCain                          3200 Human Resources                       2400
        195 Vance                Jones                           2800 Human Resources                       2400
        196 Alana                Walsh                           3100 Human Resources                       2400
        197 Kevin                Feeney                          3000 Human Resources                       2400
        198 Donald               OConnell                        2600 Human Resources                       2400
        199 Douglas              Grant                           2600 Human Resources                       2400
        200 Jennifer             Whalen                          4400 Human Resources                       2400
        201 Michael              Hartstein                      13000 Human Resources                       2400
        202 Pat                  Fay                             6000 Human Resources                       2400
        203 Susan                Mavris                          6500 Human Resources                       2400
        204 Hermann              Baer                           10000 Human Resources                       2400
        205 Shelley              Higgins                        12008 Human Resources                       2400
        206 William              Gietz                           8300 Human Resources                       2400
        100 Steven               King                           24000 Shipping                              1500
        101 Neena                Kochhar                        17000 Shipping                              1500
        102 Lex                  De Haan                        17000 Shipping                              1500
        103 Alexander            Hunold                          9000 Shipping                              1500
        104 Bruce                Ernst                           6000 Shipping                              1500
        105 David                Austin                          4800 Shipping                              1500
        106 Valli                Pataballa                       4800 Shipping                              1500
        107 Diana                Lorentz                         4200 Shipping                              1500
        108 Nancy                Greenberg                      12008 Shipping                              1500
        109 Daniel               Faviet                          9000 Shipping                              1500
        110 John                 Chen                            8200 Shipping                              1500
        111 Ismael               Sciarra                         7700 Shipping                              1500
        112 Jose Manuel          Urman                           7800 Shipping                              1500
        113 Luis                 Popp                            6900 Shipping                              1500
        114 Den                  Raphaely                       11000 Shipping                              1500
        115 Alexander            Khoo                            3100 Shipping                              1500
        116 Shelli               Baida                           2900 Shipping                              1500
        117 Sigal                Tobias                          2800 Shipping                              1500
        118 Guy                  Himuro                          2600 Shipping                              1500
        119 Karen                Colmenares                      2500 Shipping                              1500
        120 Matthew              Weiss                           8000 Shipping                              1500
        121 Adam                 Fripp                           8200 Shipping                              1500
        122 Payam                Kaufling                        7900 Shipping                              1500
        123 Shanta               Vollman                         6500 Shipping                              1500
        124 Kevin                Mourgos                         5800 Shipping                              1500
        125 Julia                Nayer                           3200 Shipping                              1500
        126 Irene                Mikkilineni                     2700 Shipping                              1500
        127 James                Landry                          2400 Shipping                              1500
        128 Steven               Markle                          2200 Shipping                              1500
        129 Laura                Bissot                          3300 Shipping                              1500
        130 Mozhe                Atkinson                        2800 Shipping                              1500
        131 James                Marlow                          2500 Shipping                              1500
        132 TJ                   Olson                           2100 Shipping                              1500
        133 Jason                Mallin                          3300 Shipping                              1500
        134 Michael              Rogers                          2900 Shipping                              1500
        135 Ki                   Gee                             2400 Shipping                              1500
        136 Hazel                Philtanker                      2200 Shipping                              1500
        137 Renske               Ladwig                          3600 Shipping                              1500
        138 Stephen              Stiles                          3200 Shipping                              1500
        139 John                 Seo                             2700 Shipping                              1500
        140 Joshua               Patel                           2500 Shipping                              1500
        141 Trenna               Rajs                            3500 Shipping                              1500
        142 Curtis               Davies                          3100 Shipping                              1500
        143 Randall              Matos                           2600 Shipping                              1500
        144 Peter                Vargas                          2500 Shipping                              1500
        145 John                 Russell                        14000 Shipping                              1500
        146 Karen                Partners                       13500 Shipping                              1500
        147 Alberto              Errazuriz                      12000 Shipping                              1500
        148 Gerald               Cambrault                      11000 Shipping                              1500
        149 Eleni                Zlotkey                        10500 Shipping                              1500
        150 Peter                Tucker                         10000 Shipping                              1500
        151 David                Bernstein                       9500 Shipping                              1500
        152 Peter                Hall                            9000 Shipping                              1500
        153 Christopher          Olsen                           8000 Shipping                              1500
        154 Nanette              Cambrault                       7500 Shipping                              1500
        155 Oliver               Tuvault                         7000 Shipping                              1500
        156 Janette              King                           10000 Shipping                              1500
        157 Patrick              Sully                           9500 Shipping                              1500
        158 Allan                McEwen                          9000 Shipping                              1500
        159 Lindsey              Smith                           8000 Shipping                              1500
        160 Louise               Doran                           7500 Shipping                              1500
        161 Sarath               Sewall                          7000 Shipping                              1500
        162 Clara                Vishney                        10500 Shipping                              1500
        163 Danielle             Greene                          9500 Shipping                              1500
        164 Mattea               Marvins                         7200 Shipping                              1500
        165 David                Lee                             6800 Shipping                              1500
        166 Sundar               Ande                            6400 Shipping                              1500
        167 Amit                 Banda                           6200 Shipping                              1500
        168 Lisa                 Ozer                           11500 Shipping                              1500
        169 Harrison             Bloom                          10000 Shipping                              1500
        170 Tayler               Fox                             9600 Shipping                              1500
        171 William              Smith                           7400 Shipping                              1500
        172 Elizabeth            Bates                           7300 Shipping                              1500
        173 Sundita              Kumar                           6100 Shipping                              1500
        174 Ellen                Abel                           11000 Shipping                              1500
        175 Alyssa               Hutton                          8800 Shipping                              1500
        176 Jonathon             Taylor                          8600 Shipping                              1500
        177 Jack                 Livingston                      8400 Shipping                              1500
        178 Kimberely            Grant                           7000 Shipping                              1500
        179 Charles              Johnson                         6200 Shipping                              1500
        180 Winston              Taylor                          3200 Shipping                              1500
        181 Jean                 Fleaur                          3100 Shipping                              1500
        182 Martha               Sullivan                        2500 Shipping                              1500
        183 Girard               Geoni                           2800 Shipping                              1500
        184 Nandita              Sarchand                        4200 Shipping                              1500
        185 Alexis               Bull                            4100 Shipping                              1500
        186 Julia                Dellinger                       3400 Shipping                              1500
        187 Anthony              Cabrio                          3000 Shipping                              1500
        188 Kelly                Chung                           3800 Shipping                              1500
        189 Jennifer             Dilly                           3600 Shipping                              1500
        190 Timothy              Gates                           2900 Shipping                              1500
        191 Randall              Perkins                         2500 Shipping                              1500
        192 Sarah                Bell                            4000 Shipping                              1500
        193 Britney              Everett                         3900 Shipping                              1500
        194 Samuel               McCain                          3200 Shipping                              1500
        195 Vance                Jones                           2800 Shipping                              1500
        196 Alana                Walsh                           3100 Shipping                              1500
        197 Kevin                Feeney                          3000 Shipping                              1500
        198 Donald               OConnell                        2600 Shipping                              1500
        199 Douglas              Grant                           2600 Shipping                              1500
        200 Jennifer             Whalen                          4400 Shipping                              1500
        201 Michael              Hartstein                      13000 Shipping                              1500
        202 Pat                  Fay                             6000 Shipping                              1500
        203 Susan                Mavris                          6500 Shipping                              1500
        204 Hermann              Baer                           10000 Shipping                              1500
        205 Shelley              Higgins                        12008 Shipping                              1500
        206 William              Gietz                           8300 Shipping                              1500
        100 Steven               King                           24000 IT                                    1400
        101 Neena                Kochhar                        17000 IT                                    1400
        102 Lex                  De Haan                        17000 IT                                    1400
        103 Alexander            Hunold                          9000 IT                                    1400
        104 Bruce                Ernst                           6000 IT                                    1400
        105 David                Austin                          4800 IT                                    1400
        106 Valli                Pataballa                       4800 IT                                    1400
        107 Diana                Lorentz                         4200 IT                                    1400
        108 Nancy                Greenberg                      12008 IT                                    1400
        109 Daniel               Faviet                          9000 IT                                    1400
        110 John                 Chen                            8200 IT                                    1400
        111 Ismael               Sciarra                         7700 IT                                    1400
        112 Jose Manuel          Urman                           7800 IT                                    1400
        113 Luis                 Popp                            6900 IT                                    1400
        114 Den                  Raphaely                       11000 IT                                    1400
        115 Alexander            Khoo                            3100 IT                                    1400
        116 Shelli               Baida                           2900 IT                                    1400
        117 Sigal                Tobias                          2800 IT                                    1400
        118 Guy                  Himuro                          2600 IT                                    1400
        119 Karen                Colmenares                      2500 IT                                    1400
        120 Matthew              Weiss                           8000 IT                                    1400
        121 Adam                 Fripp                           8200 IT                                    1400
        122 Payam                Kaufling                        7900 IT                                    1400
        123 Shanta               Vollman                         6500 IT                                    1400
        124 Kevin                Mourgos                         5800 IT                                    1400
        125 Julia                Nayer                           3200 IT                                    1400
        126 Irene                Mikkilineni                     2700 IT                                    1400
        127 James                Landry                          2400 IT                                    1400
        128 Steven               Markle                          2200 IT                                    1400
        129 Laura                Bissot                          3300 IT                                    1400
        130 Mozhe                Atkinson                        2800 IT                                    1400
        131 James                Marlow                          2500 IT                                    1400
        132 TJ                   Olson                           2100 IT                                    1400
        133 Jason                Mallin                          3300 IT                                    1400
        134 Michael              Rogers                          2900 IT                                    1400
        135 Ki                   Gee                             2400 IT                                    1400
        136 Hazel                Philtanker                      2200 IT                                    1400
        137 Renske               Ladwig                          3600 IT                                    1400
        138 Stephen              Stiles                          3200 IT                                    1400
        139 John                 Seo                             2700 IT                                    1400
        140 Joshua               Patel                           2500 IT                                    1400
        141 Trenna               Rajs                            3500 IT                                    1400
        142 Curtis               Davies                          3100 IT                                    1400
        143 Randall              Matos                           2600 IT                                    1400
        144 Peter                Vargas                          2500 IT                                    1400
        145 John                 Russell                        14000 IT                                    1400
        146 Karen                Partners                       13500 IT                                    1400
        147 Alberto              Errazuriz                      12000 IT                                    1400
        148 Gerald               Cambrault                      11000 IT                                    1400
        149 Eleni                Zlotkey                        10500 IT                                    1400
        150 Peter                Tucker                         10000 IT                                    1400
        151 David                Bernstein                       9500 IT                                    1400
        152 Peter                Hall                            9000 IT                                    1400
        153 Christopher          Olsen                           8000 IT                                    1400
        154 Nanette              Cambrault                       7500 IT                                    1400
        155 Oliver               Tuvault                         7000 IT                                    1400
        156 Janette              King                           10000 IT                                    1400
        157 Patrick              Sully                           9500 IT                                    1400
        158 Allan                McEwen                          9000 IT                                    1400

EMPLOYEE_ID FIRST_NAME           LAST_NAME                     SALARY DEPARTMENT_NAME                LOCATION_ID
----------- -------------------- ------------------------- ---------- ------------------------------ -----------
        159 Lindsey              Smith                           8000 IT                                    1400
        160 Louise               Doran                           7500 IT                                    1400
        161 Sarath               Sewall                          7000 IT                                    1400
        162 Clara                Vishney                        10500 IT                                    1400
        163 Danielle             Greene                          9500 IT                                    1400
        164 Mattea               Marvins                         7200 IT                                    1400
        165 David                Lee                             6800 IT                                    1400
        166 Sundar               Ande                            6400 IT                                    1400
        167 Amit                 Banda                           6200 IT                                    1400
        168 Lisa                 Ozer                           11500 IT                                    1400
        169 Harrison             Bloom                          10000 IT                                    1400
        170 Tayler               Fox                             9600 IT                                    1400
        171 William              Smith                           7400 IT                                    1400
        172 Elizabeth            Bates                           7300 IT                                    1400
        173 Sundita              Kumar                           6100 IT                                    1400
        174 Ellen                Abel                           11000 IT                                    1400
        175 Alyssa               Hutton                          8800 IT                                    1400
        176 Jonathon             Taylor                          8600 IT                                    1400
        177 Jack                 Livingston                      8400 IT                                    1400
        178 Kimberely            Grant                           7000 IT                                    1400
        179 Charles              Johnson                         6200 IT                                    1400
        180 Winston              Taylor                          3200 IT                                    1400
        181 Jean                 Fleaur                          3100 IT                                    1400
        182 Martha               Sullivan                        2500 IT                                    1400
        183 Girard               Geoni                           2800 IT                                    1400
        184 Nandita              Sarchand                        4200 IT                                    1400
        185 Alexis               Bull                            4100 IT                                    1400
        186 Julia                Dellinger                       3400 IT                                    1400
        187 Anthony              Cabrio                          3000 IT                                    1400
        188 Kelly                Chung                           3800 IT                                    1400
        189 Jennifer             Dilly                           3600 IT                                    1400
        190 Timothy              Gates                           2900 IT                                    1400
        191 Randall              Perkins                         2500 IT                                    1400
        192 Sarah                Bell                            4000 IT                                    1400
        193 Britney              Everett                         3900 IT                                    1400
        194 Samuel               McCain                          3200 IT                                    1400
        195 Vance                Jones                           2800 IT                                    1400
        196 Alana                Walsh                           3100 IT                                    1400
        197 Kevin                Feeney                          3000 IT                                    1400
        198 Donald               OConnell                        2600 IT                                    1400
        199 Douglas              Grant                           2600 IT                                    1400
        200 Jennifer             Whalen                          4400 IT                                    1400
        201 Michael              Hartstein                      13000 IT                                    1400
        202 Pat                  Fay                             6000 IT                                    1400
        203 Susan                Mavris                          6500 IT                                    1400
        204 Hermann              Baer                           10000 IT                                    1400
        205 Shelley              Higgins                        12008 IT                                    1400
        206 William              Gietz                           8300 IT                                    1400
        100 Steven               King                           24000 Public Relations                      2700
        101 Neena                Kochhar                        17000 Public Relations                      2700
        102 Lex                  De Haan                        17000 Public Relations                      2700
        103 Alexander            Hunold                          9000 Public Relations                      2700
        104 Bruce                Ernst                           6000 Public Relations                      2700
        105 David                Austin                          4800 Public Relations                      2700
        106 Valli                Pataballa                       4800 Public Relations                      2700
        107 Diana                Lorentz                         4200 Public Relations                      2700
        108 Nancy                Greenberg                      12008 Public Relations                      2700
        109 Daniel               Faviet                          9000 Public Relations                      2700
        110 John                 Chen                            8200 Public Relations                      2700
        111 Ismael               Sciarra                         7700 Public Relations                      2700
        112 Jose Manuel          Urman                           7800 Public Relations                      2700
        113 Luis                 Popp                            6900 Public Relations                      2700
        114 Den                  Raphaely                       11000 Public Relations                      2700
        115 Alexander            Khoo                            3100 Public Relations                      2700
        116 Shelli               Baida                           2900 Public Relations                      2700
        117 Sigal                Tobias                          2800 Public Relations                      2700
        118 Guy                  Himuro                          2600 Public Relations                      2700
        119 Karen                Colmenares                      2500 Public Relations                      2700
        120 Matthew              Weiss                           8000 Public Relations                      2700
        121 Adam                 Fripp                           8200 Public Relations                      2700
        122 Payam                Kaufling                        7900 Public Relations                      2700
        123 Shanta               Vollman                         6500 Public Relations                      2700
        124 Kevin                Mourgos                         5800 Public Relations                      2700
        125 Julia                Nayer                           3200 Public Relations                      2700
        126 Irene                Mikkilineni                     2700 Public Relations                      2700
        127 James                Landry                          2400 Public Relations                      2700
        128 Steven               Markle                          2200 Public Relations                      2700
        129 Laura                Bissot                          3300 Public Relations                      2700
        130 Mozhe                Atkinson                        2800 Public Relations                      2700
        131 James                Marlow                          2500 Public Relations                      2700
        132 TJ                   Olson                           2100 Public Relations                      2700
        133 Jason                Mallin                          3300 Public Relations                      2700
        134 Michael              Rogers                          2900 Public Relations                      2700
        135 Ki                   Gee                             2400 Public Relations                      2700
        136 Hazel                Philtanker                      2200 Public Relations                      2700
        137 Renske               Ladwig                          3600 Public Relations                      2700
        138 Stephen              Stiles                          3200 Public Relations                      2700
        139 John                 Seo                             2700 Public Relations                      2700
        140 Joshua               Patel                           2500 Public Relations                      2700
        141 Trenna               Rajs                            3500 Public Relations                      2700
        142 Curtis               Davies                          3100 Public Relations                      2700
        143 Randall              Matos                           2600 Public Relations                      2700
        144 Peter                Vargas                          2500 Public Relations                      2700
        145 John                 Russell                        14000 Public Relations                      2700
        146 Karen                Partners                       13500 Public Relations                      2700
        147 Alberto              Errazuriz                      12000 Public Relations                      2700
        148 Gerald               Cambrault                      11000 Public Relations                      2700
        149 Eleni                Zlotkey                        10500 Public Relations                      2700
        150 Peter                Tucker                         10000 Public Relations                      2700
        151 David                Bernstein                       9500 Public Relations                      2700
        152 Peter                Hall                            9000 Public Relations                      2700
        153 Christopher          Olsen                           8000 Public Relations                      2700
        154 Nanette              Cambrault                       7500 Public Relations                      2700
        155 Oliver               Tuvault                         7000 Public Relations                      2700
        156 Janette              King                           10000 Public Relations                      2700
        157 Patrick              Sully                           9500 Public Relations                      2700
        158 Allan                McEwen                          9000 Public Relations                      2700
        159 Lindsey              Smith                           8000 Public Relations                      2700
        160 Louise               Doran                           7500 Public Relations                      2700
        161 Sarath               Sewall                          7000 Public Relations                      2700
        162 Clara                Vishney                        10500 Public Relations                      2700
        163 Danielle             Greene                          9500 Public Relations                      2700
        164 Mattea               Marvins                         7200 Public Relations                      2700
        165 David                Lee                             6800 Public Relations                      2700
        166 Sundar               Ande                            6400 Public Relations                      2700
        167 Amit                 Banda                           6200 Public Relations                      2700
        168 Lisa                 Ozer                           11500 Public Relations                      2700
        169 Harrison             Bloom                          10000 Public Relations                      2700
        170 Tayler               Fox                             9600 Public Relations                      2700
        171 William              Smith                           7400 Public Relations                      2700
        172 Elizabeth            Bates                           7300 Public Relations                      2700
        173 Sundita              Kumar                           6100 Public Relations                      2700
        174 Ellen                Abel                           11000 Public Relations                      2700
        175 Alyssa               Hutton                          8800 Public Relations                      2700
        176 Jonathon             Taylor                          8600 Public Relations                      2700
        177 Jack                 Livingston                      8400 Public Relations                      2700
        178 Kimberely            Grant                           7000 Public Relations                      2700
        179 Charles              Johnson                         6200 Public Relations                      2700
        180 Winston              Taylor                          3200 Public Relations                      2700
        181 Jean                 Fleaur                          3100 Public Relations                      2700
        182 Martha               Sullivan                        2500 Public Relations                      2700
        183 Girard               Geoni                           2800 Public Relations                      2700
        184 Nandita              Sarchand                        4200 Public Relations                      2700
        185 Alexis               Bull                            4100 Public Relations                      2700
        186 Julia                Dellinger                       3400 Public Relations                      2700
        187 Anthony              Cabrio                          3000 Public Relations                      2700
        188 Kelly                Chung                           3800 Public Relations                      2700
        189 Jennifer             Dilly                           3600 Public Relations                      2700
        190 Timothy              Gates                           2900 Public Relations                      2700
        191 Randall              Perkins                         2500 Public Relations                      2700
        192 Sarah                Bell                            4000 Public Relations                      2700
        193 Britney              Everett                         3900 Public Relations                      2700
        194 Samuel               McCain                          3200 Public Relations                      2700
        195 Vance                Jones                           2800 Public Relations                      2700
        196 Alana                Walsh                           3100 Public Relations                      2700
        197 Kevin                Feeney                          3000 Public Relations                      2700
        198 Donald               OConnell                        2600 Public Relations                      2700
        199 Douglas              Grant                           2600 Public Relations                      2700
        200 Jennifer             Whalen                          4400 Public Relations                      2700
        201 Michael              Hartstein                      13000 Public Relations                      2700
        202 Pat                  Fay                             6000 Public Relations                      2700
        203 Susan                Mavris                          6500 Public Relations                      2700
        204 Hermann              Baer                           10000 Public Relations                      2700
        205 Shelley              Higgins                        12008 Public Relations                      2700
        206 William              Gietz                           8300 Public Relations                      2700
        100 Steven               King                           24000 Sales                                 2500
        101 Neena                Kochhar                        17000 Sales                                 2500
        102 Lex                  De Haan                        17000 Sales                                 2500
        103 Alexander            Hunold                          9000 Sales                                 2500
        104 Bruce                Ernst                           6000 Sales                                 2500
        105 David                Austin                          4800 Sales                                 2500
        106 Valli                Pataballa                       4800 Sales                                 2500
        107 Diana                Lorentz                         4200 Sales                                 2500
        108 Nancy                Greenberg                      12008 Sales                                 2500
        109 Daniel               Faviet                          9000 Sales                                 2500
        110 John                 Chen                            8200 Sales                                 2500
        111 Ismael               Sciarra                         7700 Sales                                 2500
        112 Jose Manuel          Urman                           7800 Sales                                 2500
        113 Luis                 Popp                            6900 Sales                                 2500
        114 Den                  Raphaely                       11000 Sales                                 2500
        115 Alexander            Khoo                            3100 Sales                                 2500
        116 Shelli               Baida                           2900 Sales                                 2500
        117 Sigal                Tobias                          2800 Sales                                 2500
        118 Guy                  Himuro                          2600 Sales                                 2500
        119 Karen                Colmenares                      2500 Sales                                 2500
        120 Matthew              Weiss                           8000 Sales                                 2500
        121 Adam                 Fripp                           8200 Sales                                 2500
        122 Payam                Kaufling                        7900 Sales                                 2500
        123 Shanta               Vollman                         6500 Sales                                 2500
        124 Kevin                Mourgos                         5800 Sales                                 2500
        125 Julia                Nayer                           3200 Sales                                 2500
        126 Irene                Mikkilineni                     2700 Sales                                 2500
        127 James                Landry                          2400 Sales                                 2500
        128 Steven               Markle                          2200 Sales                                 2500
        129 Laura                Bissot                          3300 Sales                                 2500
        130 Mozhe                Atkinson                        2800 Sales                                 2500
        131 James                Marlow                          2500 Sales                                 2500
        132 TJ                   Olson                           2100 Sales                                 2500
        133 Jason                Mallin                          3300 Sales                                 2500
        134 Michael              Rogers                          2900 Sales                                 2500
        135 Ki                   Gee                             2400 Sales                                 2500
        136 Hazel                Philtanker                      2200 Sales                                 2500
        137 Renske               Ladwig                          3600 Sales                                 2500
        138 Stephen              Stiles                          3200 Sales                                 2500
        139 John                 Seo                             2700 Sales                                 2500
        140 Joshua               Patel                           2500 Sales                                 2500
        141 Trenna               Rajs                            3500 Sales                                 2500
        142 Curtis               Davies                          3100 Sales                                 2500
        143 Randall              Matos                           2600 Sales                                 2500
        144 Peter                Vargas                          2500 Sales                                 2500
        145 John                 Russell                        14000 Sales                                 2500
        146 Karen                Partners                       13500 Sales                                 2500
        147 Alberto              Errazuriz                      12000 Sales                                 2500
        148 Gerald               Cambrault                      11000 Sales                                 2500
        149 Eleni                Zlotkey                        10500 Sales                                 2500
        150 Peter                Tucker                         10000 Sales                                 2500
        151 David                Bernstein                       9500 Sales                                 2500
        152 Peter                Hall                            9000 Sales                                 2500
        153 Christopher          Olsen                           8000 Sales                                 2500
        154 Nanette              Cambrault                       7500 Sales                                 2500
        155 Oliver               Tuvault                         7000 Sales                                 2500
        156 Janette              King                           10000 Sales                                 2500
        157 Patrick              Sully                           9500 Sales                                 2500
        158 Allan                McEwen                          9000 Sales                                 2500
        159 Lindsey              Smith                           8000 Sales                                 2500
        160 Louise               Doran                           7500 Sales                                 2500
        161 Sarath               Sewall                          7000 Sales                                 2500
        162 Clara                Vishney                        10500 Sales                                 2500
        163 Danielle             Greene                          9500 Sales                                 2500
        164 Mattea               Marvins                         7200 Sales                                 2500
        165 David                Lee                             6800 Sales                                 2500
        166 Sundar               Ande                            6400 Sales                                 2500
        167 Amit                 Banda                           6200 Sales                                 2500
        168 Lisa                 Ozer                           11500 Sales                                 2500
        169 Harrison             Bloom                          10000 Sales                                 2500
        170 Tayler               Fox                             9600 Sales                                 2500
        171 William              Smith                           7400 Sales                                 2500
        172 Elizabeth            Bates                           7300 Sales                                 2500
        173 Sundita              Kumar                           6100 Sales                                 2500
        174 Ellen                Abel                           11000 Sales                                 2500
        175 Alyssa               Hutton                          8800 Sales                                 2500
        176 Jonathon             Taylor                          8600 Sales                                 2500
        177 Jack                 Livingston                      8400 Sales                                 2500
        178 Kimberely            Grant                           7000 Sales                                 2500
        179 Charles              Johnson                         6200 Sales                                 2500
        180 Winston              Taylor                          3200 Sales                                 2500
        181 Jean                 Fleaur                          3100 Sales                                 2500
        182 Martha               Sullivan                        2500 Sales                                 2500
        183 Girard               Geoni                           2800 Sales                                 2500
        184 Nandita              Sarchand                        4200 Sales                                 2500
        185 Alexis               Bull                            4100 Sales                                 2500
        186 Julia                Dellinger                       3400 Sales                                 2500
        187 Anthony              Cabrio                          3000 Sales                                 2500
        188 Kelly                Chung                           3800 Sales                                 2500
        189 Jennifer             Dilly                           3600 Sales                                 2500
        190 Timothy              Gates                           2900 Sales                                 2500
        191 Randall              Perkins                         2500 Sales                                 2500
        192 Sarah                Bell                            4000 Sales                                 2500
        193 Britney              Everett                         3900 Sales                                 2500
        194 Samuel               McCain                          3200 Sales                                 2500
        195 Vance                Jones                           2800 Sales                                 2500
        196 Alana                Walsh                           3100 Sales                                 2500
        197 Kevin                Feeney                          3000 Sales                                 2500
        198 Donald               OConnell                        2600 Sales                                 2500
        199 Douglas              Grant                           2600 Sales                                 2500
        200 Jennifer             Whalen                          4400 Sales                                 2500
        201 Michael              Hartstein                      13000 Sales                                 2500
        202 Pat                  Fay                             6000 Sales                                 2500
        203 Susan                Mavris                          6500 Sales                                 2500
        204 Hermann              Baer                           10000 Sales                                 2500
        205 Shelley              Higgins                        12008 Sales                                 2500
        206 William              Gietz                           8300 Sales                                 2500
        100 Steven               King                           24000 Executive                             1700
        101 Neena                Kochhar                        17000 Executive                             1700
        102 Lex                  De Haan                        17000 Executive                             1700
        103 Alexander            Hunold                          9000 Executive                             1700
        104 Bruce                Ernst                           6000 Executive                             1700
        105 David                Austin                          4800 Executive                             1700
        106 Valli                Pataballa                       4800 Executive                             1700
        107 Diana                Lorentz                         4200 Executive                             1700
        108 Nancy                Greenberg                      12008 Executive                             1700
        109 Daniel               Faviet                          9000 Executive                             1700
        110 John                 Chen                            8200 Executive                             1700
        111 Ismael               Sciarra                         7700 Executive                             1700
        112 Jose Manuel          Urman                           7800 Executive                             1700
        113 Luis                 Popp                            6900 Executive                             1700
        114 Den                  Raphaely                       11000 Executive                             1700
        115 Alexander            Khoo                            3100 Executive                             1700
        116 Shelli               Baida                           2900 Executive                             1700
        117 Sigal                Tobias                          2800 Executive                             1700
        118 Guy                  Himuro                          2600 Executive                             1700
        119 Karen                Colmenares                      2500 Executive                             1700
        120 Matthew              Weiss                           8000 Executive                             1700
        121 Adam                 Fripp                           8200 Executive                             1700
        122 Payam                Kaufling                        7900 Executive                             1700
        123 Shanta               Vollman                         6500 Executive                             1700
        124 Kevin                Mourgos                         5800 Executive                             1700
        125 Julia                Nayer                           3200 Executive                             1700
        126 Irene                Mikkilineni                     2700 Executive                             1700
        127 James                Landry                          2400 Executive                             1700
        128 Steven               Markle                          2200 Executive                             1700
        129 Laura                Bissot                          3300 Executive                             1700
        130 Mozhe                Atkinson                        2800 Executive                             1700
        131 James                Marlow                          2500 Executive                             1700
        132 TJ                   Olson                           2100 Executive                             1700
        133 Jason                Mallin                          3300 Executive                             1700
        134 Michael              Rogers                          2900 Executive                             1700

EMPLOYEE_ID FIRST_NAME           LAST_NAME                     SALARY DEPARTMENT_NAME                LOCATION_ID
----------- -------------------- ------------------------- ---------- ------------------------------ -----------
        135 Ki                   Gee                             2400 Executive                             1700
        136 Hazel                Philtanker                      2200 Executive                             1700
        137 Renske               Ladwig                          3600 Executive                             1700
        138 Stephen              Stiles                          3200 Executive                             1700
        139 John                 Seo                             2700 Executive                             1700
        140 Joshua               Patel                           2500 Executive                             1700
        141 Trenna               Rajs                            3500 Executive                             1700
        142 Curtis               Davies                          3100 Executive                             1700
        143 Randall              Matos                           2600 Executive                             1700
        144 Peter                Vargas                          2500 Executive                             1700
        145 John                 Russell                        14000 Executive                             1700
        146 Karen                Partners                       13500 Executive                             1700
        147 Alberto              Errazuriz                      12000 Executive                             1700
        148 Gerald               Cambrault                      11000 Executive                             1700
        149 Eleni                Zlotkey                        10500 Executive                             1700
        150 Peter                Tucker                         10000 Executive                             1700
        151 David                Bernstein                       9500 Executive                             1700
        152 Peter                Hall                            9000 Executive                             1700
        153 Christopher          Olsen                           8000 Executive                             1700
        154 Nanette              Cambrault                       7500 Executive                             1700
        155 Oliver               Tuvault                         7000 Executive                             1700
        156 Janette              King                           10000 Executive                             1700
        157 Patrick              Sully                           9500 Executive                             1700
        158 Allan                McEwen                          9000 Executive                             1700
        159 Lindsey              Smith                           8000 Executive                             1700
        160 Louise               Doran                           7500 Executive                             1700
        161 Sarath               Sewall                          7000 Executive                             1700
        162 Clara                Vishney                        10500 Executive                             1700
        163 Danielle             Greene                          9500 Executive                             1700
        164 Mattea               Marvins                         7200 Executive                             1700
        165 David                Lee                             6800 Executive                             1700
        166 Sundar               Ande                            6400 Executive                             1700
        167 Amit                 Banda                           6200 Executive                             1700
        168 Lisa                 Ozer                           11500 Executive                             1700
        169 Harrison             Bloom                          10000 Executive                             1700
        170 Tayler               Fox                             9600 Executive                             1700
        171 William              Smith                           7400 Executive                             1700
        172 Elizabeth            Bates                           7300 Executive                             1700
        173 Sundita              Kumar                           6100 Executive                             1700
        174 Ellen                Abel                           11000 Executive                             1700
        175 Alyssa               Hutton                          8800 Executive                             1700
        176 Jonathon             Taylor                          8600 Executive                             1700
        177 Jack                 Livingston                      8400 Executive                             1700
        178 Kimberely            Grant                           7000 Executive                             1700
        179 Charles              Johnson                         6200 Executive                             1700
        180 Winston              Taylor                          3200 Executive                             1700
        181 Jean                 Fleaur                          3100 Executive                             1700
        182 Martha               Sullivan                        2500 Executive                             1700
        183 Girard               Geoni                           2800 Executive                             1700
        184 Nandita              Sarchand                        4200 Executive                             1700
        185 Alexis               Bull                            4100 Executive                             1700
        186 Julia                Dellinger                       3400 Executive                             1700
        187 Anthony              Cabrio                          3000 Executive                             1700
        188 Kelly                Chung                           3800 Executive                             1700
        189 Jennifer             Dilly                           3600 Executive                             1700
        190 Timothy              Gates                           2900 Executive                             1700
        191 Randall              Perkins                         2500 Executive                             1700
        192 Sarah                Bell                            4000 Executive                             1700
        193 Britney              Everett                         3900 Executive                             1700
        194 Samuel               McCain                          3200 Executive                             1700
        195 Vance                Jones                           2800 Executive                             1700
        196 Alana                Walsh                           3100 Executive                             1700
        197 Kevin                Feeney                          3000 Executive                             1700
        198 Donald               OConnell                        2600 Executive                             1700
        199 Douglas              Grant                           2600 Executive                             1700
        200 Jennifer             Whalen                          4400 Executive                             1700
        201 Michael              Hartstein                      13000 Executive                             1700
        202 Pat                  Fay                             6000 Executive                             1700
        203 Susan                Mavris                          6500 Executive                             1700
        204 Hermann              Baer                           10000 Executive                             1700
        205 Shelley              Higgins                        12008 Executive                             1700
        206 William              Gietz                           8300 Executive                             1700
        100 Steven               King                           24000 Finance                               1700
        101 Neena                Kochhar                        17000 Finance                               1700
        102 Lex                  De Haan                        17000 Finance                               1700
        103 Alexander            Hunold                          9000 Finance                               1700
        104 Bruce                Ernst                           6000 Finance                               1700
        105 David                Austin                          4800 Finance                               1700
        106 Valli                Pataballa                       4800 Finance                               1700
        107 Diana                Lorentz                         4200 Finance                               1700
        108 Nancy                Greenberg                      12008 Finance                               1700
        109 Daniel               Faviet                          9000 Finance                               1700
        110 John                 Chen                            8200 Finance                               1700
        111 Ismael               Sciarra                         7700 Finance                               1700
        112 Jose Manuel          Urman                           7800 Finance                               1700
        113 Luis                 Popp                            6900 Finance                               1700
        114 Den                  Raphaely                       11000 Finance                               1700
        115 Alexander            Khoo                            3100 Finance                               1700
        116 Shelli               Baida                           2900 Finance                               1700
        117 Sigal                Tobias                          2800 Finance                               1700
        118 Guy                  Himuro                          2600 Finance                               1700
        119 Karen                Colmenares                      2500 Finance                               1700
        120 Matthew              Weiss                           8000 Finance                               1700
        121 Adam                 Fripp                           8200 Finance                               1700
        122 Payam                Kaufling                        7900 Finance                               1700
        123 Shanta               Vollman                         6500 Finance                               1700
        124 Kevin                Mourgos                         5800 Finance                               1700
        125 Julia                Nayer                           3200 Finance                               1700
        126 Irene                Mikkilineni                     2700 Finance                               1700
        127 James                Landry                          2400 Finance                               1700
        128 Steven               Markle                          2200 Finance                               1700
        129 Laura                Bissot                          3300 Finance                               1700
        130 Mozhe                Atkinson                        2800 Finance                               1700
        131 James                Marlow                          2500 Finance                               1700
        132 TJ                   Olson                           2100 Finance                               1700
        133 Jason                Mallin                          3300 Finance                               1700
        134 Michael              Rogers                          2900 Finance                               1700
        135 Ki                   Gee                             2400 Finance                               1700
        136 Hazel                Philtanker                      2200 Finance                               1700
        137 Renske               Ladwig                          3600 Finance                               1700
        138 Stephen              Stiles                          3200 Finance                               1700
        139 John                 Seo                             2700 Finance                               1700
        140 Joshua               Patel                           2500 Finance                               1700
        141 Trenna               Rajs                            3500 Finance                               1700
        142 Curtis               Davies                          3100 Finance                               1700
        143 Randall              Matos                           2600 Finance                               1700
        144 Peter                Vargas                          2500 Finance                               1700
        145 John                 Russell                        14000 Finance                               1700
        146 Karen                Partners                       13500 Finance                               1700
        147 Alberto              Errazuriz                      12000 Finance                               1700
        148 Gerald               Cambrault                      11000 Finance                               1700
        149 Eleni                Zlotkey                        10500 Finance                               1700
        150 Peter                Tucker                         10000 Finance                               1700
        151 David                Bernstein                       9500 Finance                               1700
        152 Peter                Hall                            9000 Finance                               1700
        153 Christopher          Olsen                           8000 Finance                               1700
        154 Nanette              Cambrault                       7500 Finance                               1700
        155 Oliver               Tuvault                         7000 Finance                               1700
        156 Janette              King                           10000 Finance                               1700
        157 Patrick              Sully                           9500 Finance                               1700
        158 Allan                McEwen                          9000 Finance                               1700
        159 Lindsey              Smith                           8000 Finance                               1700
        160 Louise               Doran                           7500 Finance                               1700
        161 Sarath               Sewall                          7000 Finance                               1700
        162 Clara                Vishney                        10500 Finance                               1700
        163 Danielle             Greene                          9500 Finance                               1700
        164 Mattea               Marvins                         7200 Finance                               1700
        165 David                Lee                             6800 Finance                               1700
        166 Sundar               Ande                            6400 Finance                               1700
        167 Amit                 Banda                           6200 Finance                               1700
        168 Lisa                 Ozer                           11500 Finance                               1700
        169 Harrison             Bloom                          10000 Finance                               1700
        170 Tayler               Fox                             9600 Finance                               1700
        171 William              Smith                           7400 Finance                               1700
        172 Elizabeth            Bates                           7300 Finance                               1700
        173 Sundita              Kumar                           6100 Finance                               1700
        174 Ellen                Abel                           11000 Finance                               1700
        175 Alyssa               Hutton                          8800 Finance                               1700
        176 Jonathon             Taylor                          8600 Finance                               1700
        177 Jack                 Livingston                      8400 Finance                               1700
        178 Kimberely            Grant                           7000 Finance                               1700
        179 Charles              Johnson                         6200 Finance                               1700
        180 Winston              Taylor                          3200 Finance                               1700
        181 Jean                 Fleaur                          3100 Finance                               1700
        182 Martha               Sullivan                        2500 Finance                               1700
        183 Girard               Geoni                           2800 Finance                               1700
        184 Nandita              Sarchand                        4200 Finance                               1700
        185 Alexis               Bull                            4100 Finance                               1700
        186 Julia                Dellinger                       3400 Finance                               1700
        187 Anthony              Cabrio                          3000 Finance                               1700
        188 Kelly                Chung                           3800 Finance                               1700
        189 Jennifer             Dilly                           3600 Finance                               1700
        190 Timothy              Gates                           2900 Finance                               1700
        191 Randall              Perkins                         2500 Finance                               1700
        192 Sarah                Bell                            4000 Finance                               1700
        193 Britney              Everett                         3900 Finance                               1700
        194 Samuel               McCain                          3200 Finance                               1700
        195 Vance                Jones                           2800 Finance                               1700
        196 Alana                Walsh                           3100 Finance                               1700
        197 Kevin                Feeney                          3000 Finance                               1700
        198 Donald               OConnell                        2600 Finance                               1700
        199 Douglas              Grant                           2600 Finance                               1700
        200 Jennifer             Whalen                          4400 Finance                               1700
        201 Michael              Hartstein                      13000 Finance                               1700
        202 Pat                  Fay                             6000 Finance                               1700
        203 Susan                Mavris                          6500 Finance                               1700
        204 Hermann              Baer                           10000 Finance                               1700
        205 Shelley              Higgins                        12008 Finance                               1700
        206 William              Gietz                           8300 Finance                               1700
        100 Steven               King                           24000 Accounting                            1700
        101 Neena                Kochhar                        17000 Accounting                            1700
        102 Lex                  De Haan                        17000 Accounting                            1700
        103 Alexander            Hunold                          9000 Accounting                            1700
        104 Bruce                Ernst                           6000 Accounting                            1700
        105 David                Austin                          4800 Accounting                            1700
        106 Valli                Pataballa                       4800 Accounting                            1700
        107 Diana                Lorentz                         4200 Accounting                            1700
        108 Nancy                Greenberg                      12008 Accounting                            1700
        109 Daniel               Faviet                          9000 Accounting                            1700
        110 John                 Chen                            8200 Accounting                            1700
        111 Ismael               Sciarra                         7700 Accounting                            1700
        112 Jose Manuel          Urman                           7800 Accounting                            1700
        113 Luis                 Popp                            6900 Accounting                            1700
        114 Den                  Raphaely                       11000 Accounting                            1700
        115 Alexander            Khoo                            3100 Accounting                            1700
        116 Shelli               Baida                           2900 Accounting                            1700
        117 Sigal                Tobias                          2800 Accounting                            1700
        118 Guy                  Himuro                          2600 Accounting                            1700
        119 Karen                Colmenares                      2500 Accounting                            1700
        120 Matthew              Weiss                           8000 Accounting                            1700
        121 Adam                 Fripp                           8200 Accounting                            1700
        122 Payam                Kaufling                        7900 Accounting                            1700
        123 Shanta               Vollman                         6500 Accounting                            1700
        124 Kevin                Mourgos                         5800 Accounting                            1700
        125 Julia                Nayer                           3200 Accounting                            1700
        126 Irene                Mikkilineni                     2700 Accounting                            1700
        127 James                Landry                          2400 Accounting                            1700
        128 Steven               Markle                          2200 Accounting                            1700
        129 Laura                Bissot                          3300 Accounting                            1700
        130 Mozhe                Atkinson                        2800 Accounting                            1700
        131 James                Marlow                          2500 Accounting                            1700
        132 TJ                   Olson                           2100 Accounting                            1700
        133 Jason                Mallin                          3300 Accounting                            1700
        134 Michael              Rogers                          2900 Accounting                            1700
        135 Ki                   Gee                             2400 Accounting                            1700
        136 Hazel                Philtanker                      2200 Accounting                            1700
        137 Renske               Ladwig                          3600 Accounting                            1700
        138 Stephen              Stiles                          3200 Accounting                            1700
        139 John                 Seo                             2700 Accounting                            1700
        140 Joshua               Patel                           2500 Accounting                            1700
        141 Trenna               Rajs                            3500 Accounting                            1700
        142 Curtis               Davies                          3100 Accounting                            1700
        143 Randall              Matos                           2600 Accounting                            1700
        144 Peter                Vargas                          2500 Accounting                            1700
        145 John                 Russell                        14000 Accounting                            1700
        146 Karen                Partners                       13500 Accounting                            1700
        147 Alberto              Errazuriz                      12000 Accounting                            1700
        148 Gerald               Cambrault                      11000 Accounting                            1700
        149 Eleni                Zlotkey                        10500 Accounting                            1700
        150 Peter                Tucker                         10000 Accounting                            1700
        151 David                Bernstein                       9500 Accounting                            1700
        152 Peter                Hall                            9000 Accounting                            1700
        153 Christopher          Olsen                           8000 Accounting                            1700
        154 Nanette              Cambrault                       7500 Accounting                            1700
        155 Oliver               Tuvault                         7000 Accounting                            1700
        156 Janette              King                           10000 Accounting                            1700
        157 Patrick              Sully                           9500 Accounting                            1700
        158 Allan                McEwen                          9000 Accounting                            1700
        159 Lindsey              Smith                           8000 Accounting                            1700
        160 Louise               Doran                           7500 Accounting                            1700
        161 Sarath               Sewall                          7000 Accounting                            1700
        162 Clara                Vishney                        10500 Accounting                            1700
        163 Danielle             Greene                          9500 Accounting                            1700
        164 Mattea               Marvins                         7200 Accounting                            1700
        165 David                Lee                             6800 Accounting                            1700
        166 Sundar               Ande                            6400 Accounting                            1700
        167 Amit                 Banda                           6200 Accounting                            1700
        168 Lisa                 Ozer                           11500 Accounting                            1700
        169 Harrison             Bloom                          10000 Accounting                            1700
        170 Tayler               Fox                             9600 Accounting                            1700
        171 William              Smith                           7400 Accounting                            1700
        172 Elizabeth            Bates                           7300 Accounting                            1700
        173 Sundita              Kumar                           6100 Accounting                            1700
        174 Ellen                Abel                           11000 Accounting                            1700
        175 Alyssa               Hutton                          8800 Accounting                            1700
        176 Jonathon             Taylor                          8600 Accounting                            1700
        177 Jack                 Livingston                      8400 Accounting                            1700
        178 Kimberely            Grant                           7000 Accounting                            1700
        179 Charles              Johnson                         6200 Accounting                            1700
        180 Winston              Taylor                          3200 Accounting                            1700
        181 Jean                 Fleaur                          3100 Accounting                            1700
        182 Martha               Sullivan                        2500 Accounting                            1700
        183 Girard               Geoni                           2800 Accounting                            1700
        184 Nandita              Sarchand                        4200 Accounting                            1700
        185 Alexis               Bull                            4100 Accounting                            1700
        186 Julia                Dellinger                       3400 Accounting                            1700
        187 Anthony              Cabrio                          3000 Accounting                            1700
        188 Kelly                Chung                           3800 Accounting                            1700
        189 Jennifer             Dilly                           3600 Accounting                            1700
        190 Timothy              Gates                           2900 Accounting                            1700
        191 Randall              Perkins                         2500 Accounting                            1700
        192 Sarah                Bell                            4000 Accounting                            1700
        193 Britney              Everett                         3900 Accounting                            1700
        194 Samuel               McCain                          3200 Accounting                            1700
        195 Vance                Jones                           2800 Accounting                            1700
        196 Alana                Walsh                           3100 Accounting                            1700
        197 Kevin                Feeney                          3000 Accounting                            1700
        198 Donald               OConnell                        2600 Accounting                            1700
        199 Douglas              Grant                           2600 Accounting                            1700
        200 Jennifer             Whalen                          4400 Accounting                            1700
        201 Michael              Hartstein                      13000 Accounting                            1700
        202 Pat                  Fay                             6000 Accounting                            1700
        203 Susan                Mavris                          6500 Accounting                            1700
        204 Hermann              Baer                           10000 Accounting                            1700
        205 Shelley              Higgins                        12008 Accounting                            1700
        206 William              Gietz                           8300 Accounting                            1700
        100 Steven               King                           24000 Treasury                              1700
        101 Neena                Kochhar                        17000 Treasury                              1700
        102 Lex                  De Haan                        17000 Treasury                              1700
        103 Alexander            Hunold                          9000 Treasury                              1700
        104 Bruce                Ernst                           6000 Treasury                              1700
        105 David                Austin                          4800 Treasury                              1700
        106 Valli                Pataballa                       4800 Treasury                              1700
        107 Diana                Lorentz                         4200 Treasury                              1700
        108 Nancy                Greenberg                      12008 Treasury                              1700
        109 Daniel               Faviet                          9000 Treasury                              1700
        110 John                 Chen                            8200 Treasury                              1700

EMPLOYEE_ID FIRST_NAME           LAST_NAME                     SALARY DEPARTMENT_NAME                LOCATION_ID
----------- -------------------- ------------------------- ---------- ------------------------------ -----------
        111 Ismael               Sciarra                         7700 Treasury                              1700
        112 Jose Manuel          Urman                           7800 Treasury                              1700
        113 Luis                 Popp                            6900 Treasury                              1700
        114 Den                  Raphaely                       11000 Treasury                              1700
        115 Alexander            Khoo                            3100 Treasury                              1700
        116 Shelli               Baida                           2900 Treasury                              1700
        117 Sigal                Tobias                          2800 Treasury                              1700
        118 Guy                  Himuro                          2600 Treasury                              1700
        119 Karen                Colmenares                      2500 Treasury                              1700
        120 Matthew              Weiss                           8000 Treasury                              1700
        121 Adam                 Fripp                           8200 Treasury                              1700
        122 Payam                Kaufling                        7900 Treasury                              1700
        123 Shanta               Vollman                         6500 Treasury                              1700
        124 Kevin                Mourgos                         5800 Treasury                              1700
        125 Julia                Nayer                           3200 Treasury                              1700
        126 Irene                Mikkilineni                     2700 Treasury                              1700
        127 James                Landry                          2400 Treasury                              1700
        128 Steven               Markle                          2200 Treasury                              1700
        129 Laura                Bissot                          3300 Treasury                              1700
        130 Mozhe                Atkinson                        2800 Treasury                              1700
        131 James                Marlow                          2500 Treasury                              1700
        132 TJ                   Olson                           2100 Treasury                              1700
        133 Jason                Mallin                          3300 Treasury                              1700
        134 Michael              Rogers                          2900 Treasury                              1700
        135 Ki                   Gee                             2400 Treasury                              1700
        136 Hazel                Philtanker                      2200 Treasury                              1700
        137 Renske               Ladwig                          3600 Treasury                              1700
        138 Stephen              Stiles                          3200 Treasury                              1700
        139 John                 Seo                             2700 Treasury                              1700
        140 Joshua               Patel                           2500 Treasury                              1700
        141 Trenna               Rajs                            3500 Treasury                              1700
        142 Curtis               Davies                          3100 Treasury                              1700
        143 Randall              Matos                           2600 Treasury                              1700
        144 Peter                Vargas                          2500 Treasury                              1700
        145 John                 Russell                        14000 Treasury                              1700
        146 Karen                Partners                       13500 Treasury                              1700
        147 Alberto              Errazuriz                      12000 Treasury                              1700
        148 Gerald               Cambrault                      11000 Treasury                              1700
        149 Eleni                Zlotkey                        10500 Treasury                              1700
        150 Peter                Tucker                         10000 Treasury                              1700
        151 David                Bernstein                       9500 Treasury                              1700
        152 Peter                Hall                            9000 Treasury                              1700
        153 Christopher          Olsen                           8000 Treasury                              1700
        154 Nanette              Cambrault                       7500 Treasury                              1700
        155 Oliver               Tuvault                         7000 Treasury                              1700
        156 Janette              King                           10000 Treasury                              1700
        157 Patrick              Sully                           9500 Treasury                              1700
        158 Allan                McEwen                          9000 Treasury                              1700
        159 Lindsey              Smith                           8000 Treasury                              1700
        160 Louise               Doran                           7500 Treasury                              1700
        161 Sarath               Sewall                          7000 Treasury                              1700
        162 Clara                Vishney                        10500 Treasury                              1700
        163 Danielle             Greene                          9500 Treasury                              1700
        164 Mattea               Marvins                         7200 Treasury                              1700
        165 David                Lee                             6800 Treasury                              1700
        166 Sundar               Ande                            6400 Treasury                              1700
        167 Amit                 Banda                           6200 Treasury                              1700
        168 Lisa                 Ozer                           11500 Treasury                              1700
        169 Harrison             Bloom                          10000 Treasury                              1700
        170 Tayler               Fox                             9600 Treasury                              1700
        171 William              Smith                           7400 Treasury                              1700
        172 Elizabeth            Bates                           7300 Treasury                              1700
        173 Sundita              Kumar                           6100 Treasury                              1700
        174 Ellen                Abel                           11000 Treasury                              1700
        175 Alyssa               Hutton                          8800 Treasury                              1700
        176 Jonathon             Taylor                          8600 Treasury                              1700
        177 Jack                 Livingston                      8400 Treasury                              1700
        178 Kimberely            Grant                           7000 Treasury                              1700
        179 Charles              Johnson                         6200 Treasury                              1700
        180 Winston              Taylor                          3200 Treasury                              1700
        181 Jean                 Fleaur                          3100 Treasury                              1700
        182 Martha               Sullivan                        2500 Treasury                              1700
        183 Girard               Geoni                           2800 Treasury                              1700
        184 Nandita              Sarchand                        4200 Treasury                              1700
        185 Alexis               Bull                            4100 Treasury                              1700
        186 Julia                Dellinger                       3400 Treasury                              1700
        187 Anthony              Cabrio                          3000 Treasury                              1700
        188 Kelly                Chung                           3800 Treasury                              1700
        189 Jennifer             Dilly                           3600 Treasury                              1700
        190 Timothy              Gates                           2900 Treasury                              1700
        191 Randall              Perkins                         2500 Treasury                              1700
        192 Sarah                Bell                            4000 Treasury                              1700
        193 Britney              Everett                         3900 Treasury                              1700
        194 Samuel               McCain                          3200 Treasury                              1700
        195 Vance                Jones                           2800 Treasury                              1700
        196 Alana                Walsh                           3100 Treasury                              1700
        197 Kevin                Feeney                          3000 Treasury                              1700
        198 Donald               OConnell                        2600 Treasury                              1700
        199 Douglas              Grant                           2600 Treasury                              1700
        200 Jennifer             Whalen                          4400 Treasury                              1700
        201 Michael              Hartstein                      13000 Treasury                              1700
        202 Pat                  Fay                             6000 Treasury                              1700
        203 Susan                Mavris                          6500 Treasury                              1700
        204 Hermann              Baer                           10000 Treasury                              1700
        205 Shelley              Higgins                        12008 Treasury                              1700
        206 William              Gietz                           8300 Treasury                              1700
        100 Steven               King                           24000 Corporate Tax                         1700
        101 Neena                Kochhar                        17000 Corporate Tax                         1700
        102 Lex                  De Haan                        17000 Corporate Tax                         1700
        103 Alexander            Hunold                          9000 Corporate Tax                         1700
        104 Bruce                Ernst                           6000 Corporate Tax                         1700
        105 David                Austin                          4800 Corporate Tax                         1700
        106 Valli                Pataballa                       4800 Corporate Tax                         1700
        107 Diana                Lorentz                         4200 Corporate Tax                         1700
        108 Nancy                Greenberg                      12008 Corporate Tax                         1700
        109 Daniel               Faviet                          9000 Corporate Tax                         1700
        110 John                 Chen                            8200 Corporate Tax                         1700
        111 Ismael               Sciarra                         7700 Corporate Tax                         1700
        112 Jose Manuel          Urman                           7800 Corporate Tax                         1700
        113 Luis                 Popp                            6900 Corporate Tax                         1700
        114 Den                  Raphaely                       11000 Corporate Tax                         1700
        115 Alexander            Khoo                            3100 Corporate Tax                         1700
        116 Shelli               Baida                           2900 Corporate Tax                         1700
        117 Sigal                Tobias                          2800 Corporate Tax                         1700
        118 Guy                  Himuro                          2600 Corporate Tax                         1700
        119 Karen                Colmenares                      2500 Corporate Tax                         1700
        120 Matthew              Weiss                           8000 Corporate Tax                         1700
        121 Adam                 Fripp                           8200 Corporate Tax                         1700
        122 Payam                Kaufling                        7900 Corporate Tax                         1700
        123 Shanta               Vollman                         6500 Corporate Tax                         1700
        124 Kevin                Mourgos                         5800 Corporate Tax                         1700
        125 Julia                Nayer                           3200 Corporate Tax                         1700
        126 Irene                Mikkilineni                     2700 Corporate Tax                         1700
        127 James                Landry                          2400 Corporate Tax                         1700
        128 Steven               Markle                          2200 Corporate Tax                         1700
        129 Laura                Bissot                          3300 Corporate Tax                         1700
        130 Mozhe                Atkinson                        2800 Corporate Tax                         1700
        131 James                Marlow                          2500 Corporate Tax                         1700
        132 TJ                   Olson                           2100 Corporate Tax                         1700
        133 Jason                Mallin                          3300 Corporate Tax                         1700
        134 Michael              Rogers                          2900 Corporate Tax                         1700
        135 Ki                   Gee                             2400 Corporate Tax                         1700
        136 Hazel                Philtanker                      2200 Corporate Tax                         1700
        137 Renske               Ladwig                          3600 Corporate Tax                         1700
        138 Stephen              Stiles                          3200 Corporate Tax                         1700
        139 John                 Seo                             2700 Corporate Tax                         1700
        140 Joshua               Patel                           2500 Corporate Tax                         1700
        141 Trenna               Rajs                            3500 Corporate Tax                         1700
        142 Curtis               Davies                          3100 Corporate Tax                         1700
        143 Randall              Matos                           2600 Corporate Tax                         1700
        144 Peter                Vargas                          2500 Corporate Tax                         1700
        145 John                 Russell                        14000 Corporate Tax                         1700
        146 Karen                Partners                       13500 Corporate Tax                         1700
        147 Alberto              Errazuriz                      12000 Corporate Tax                         1700
        148 Gerald               Cambrault                      11000 Corporate Tax                         1700
        149 Eleni                Zlotkey                        10500 Corporate Tax                         1700
        150 Peter                Tucker                         10000 Corporate Tax                         1700
        151 David                Bernstein                       9500 Corporate Tax                         1700
        152 Peter                Hall                            9000 Corporate Tax                         1700
        153 Christopher          Olsen                           8000 Corporate Tax                         1700
        154 Nanette              Cambrault                       7500 Corporate Tax                         1700
        155 Oliver               Tuvault                         7000 Corporate Tax                         1700
        156 Janette              King                           10000 Corporate Tax                         1700
        157 Patrick              Sully                           9500 Corporate Tax                         1700
        158 Allan                McEwen                          9000 Corporate Tax                         1700
        159 Lindsey              Smith                           8000 Corporate Tax                         1700
        160 Louise               Doran                           7500 Corporate Tax                         1700
        161 Sarath               Sewall                          7000 Corporate Tax                         1700
        162 Clara                Vishney                        10500 Corporate Tax                         1700
        163 Danielle             Greene                          9500 Corporate Tax                         1700
        164 Mattea               Marvins                         7200 Corporate Tax                         1700
        165 David                Lee                             6800 Corporate Tax                         1700
        166 Sundar               Ande                            6400 Corporate Tax                         1700
        167 Amit                 Banda                           6200 Corporate Tax                         1700
        168 Lisa                 Ozer                           11500 Corporate Tax                         1700
        169 Harrison             Bloom                          10000 Corporate Tax                         1700
        170 Tayler               Fox                             9600 Corporate Tax                         1700
        171 William              Smith                           7400 Corporate Tax                         1700
        172 Elizabeth            Bates                           7300 Corporate Tax                         1700
        173 Sundita              Kumar                           6100 Corporate Tax                         1700
        174 Ellen                Abel                           11000 Corporate Tax                         1700
        175 Alyssa               Hutton                          8800 Corporate Tax                         1700
        176 Jonathon             Taylor                          8600 Corporate Tax                         1700
        177 Jack                 Livingston                      8400 Corporate Tax                         1700
        178 Kimberely            Grant                           7000 Corporate Tax                         1700
        179 Charles              Johnson                         6200 Corporate Tax                         1700
        180 Winston              Taylor                          3200 Corporate Tax                         1700
        181 Jean                 Fleaur                          3100 Corporate Tax                         1700
        182 Martha               Sullivan                        2500 Corporate Tax                         1700
        183 Girard               Geoni                           2800 Corporate Tax                         1700
        184 Nandita              Sarchand                        4200 Corporate Tax                         1700
        185 Alexis               Bull                            4100 Corporate Tax                         1700
        186 Julia                Dellinger                       3400 Corporate Tax                         1700
        187 Anthony              Cabrio                          3000 Corporate Tax                         1700
        188 Kelly                Chung                           3800 Corporate Tax                         1700
        189 Jennifer             Dilly                           3600 Corporate Tax                         1700
        190 Timothy              Gates                           2900 Corporate Tax                         1700
        191 Randall              Perkins                         2500 Corporate Tax                         1700
        192 Sarah                Bell                            4000 Corporate Tax                         1700
        193 Britney              Everett                         3900 Corporate Tax                         1700
        194 Samuel               McCain                          3200 Corporate Tax                         1700
        195 Vance                Jones                           2800 Corporate Tax                         1700
        196 Alana                Walsh                           3100 Corporate Tax                         1700
        197 Kevin                Feeney                          3000 Corporate Tax                         1700
        198 Donald               OConnell                        2600 Corporate Tax                         1700
        199 Douglas              Grant                           2600 Corporate Tax                         1700
        200 Jennifer             Whalen                          4400 Corporate Tax                         1700
        201 Michael              Hartstein                      13000 Corporate Tax                         1700
        202 Pat                  Fay                             6000 Corporate Tax                         1700
        203 Susan                Mavris                          6500 Corporate Tax                         1700
        204 Hermann              Baer                           10000 Corporate Tax                         1700
        205 Shelley              Higgins                        12008 Corporate Tax                         1700
        206 William              Gietz                           8300 Corporate Tax                         1700
        100 Steven               King                           24000 Control And Credit                    1700
        101 Neena                Kochhar                        17000 Control And Credit                    1700
        102 Lex                  De Haan                        17000 Control And Credit                    1700
        103 Alexander            Hunold                          9000 Control And Credit                    1700
        104 Bruce                Ernst                           6000 Control And Credit                    1700
        105 David                Austin                          4800 Control And Credit                    1700
        106 Valli                Pataballa                       4800 Control And Credit                    1700
        107 Diana                Lorentz                         4200 Control And Credit                    1700
        108 Nancy                Greenberg                      12008 Control And Credit                    1700
        109 Daniel               Faviet                          9000 Control And Credit                    1700
        110 John                 Chen                            8200 Control And Credit                    1700
        111 Ismael               Sciarra                         7700 Control And Credit                    1700
        112 Jose Manuel          Urman                           7800 Control And Credit                    1700
        113 Luis                 Popp                            6900 Control And Credit                    1700
        114 Den                  Raphaely                       11000 Control And Credit                    1700
        115 Alexander            Khoo                            3100 Control And Credit                    1700
        116 Shelli               Baida                           2900 Control And Credit                    1700
        117 Sigal                Tobias                          2800 Control And Credit                    1700
        118 Guy                  Himuro                          2600 Control And Credit                    1700
        119 Karen                Colmenares                      2500 Control And Credit                    1700
        120 Matthew              Weiss                           8000 Control And Credit                    1700
        121 Adam                 Fripp                           8200 Control And Credit                    1700
        122 Payam                Kaufling                        7900 Control And Credit                    1700
        123 Shanta               Vollman                         6500 Control And Credit                    1700
        124 Kevin                Mourgos                         5800 Control And Credit                    1700
        125 Julia                Nayer                           3200 Control And Credit                    1700
        126 Irene                Mikkilineni                     2700 Control And Credit                    1700
        127 James                Landry                          2400 Control And Credit                    1700
        128 Steven               Markle                          2200 Control And Credit                    1700
        129 Laura                Bissot                          3300 Control And Credit                    1700
        130 Mozhe                Atkinson                        2800 Control And Credit                    1700
        131 James                Marlow                          2500 Control And Credit                    1700
        132 TJ                   Olson                           2100 Control And Credit                    1700
        133 Jason                Mallin                          3300 Control And Credit                    1700
        134 Michael              Rogers                          2900 Control And Credit                    1700
        135 Ki                   Gee                             2400 Control And Credit                    1700
        136 Hazel                Philtanker                      2200 Control And Credit                    1700
        137 Renske               Ladwig                          3600 Control And Credit                    1700
        138 Stephen              Stiles                          3200 Control And Credit                    1700
        139 John                 Seo                             2700 Control And Credit                    1700
        140 Joshua               Patel                           2500 Control And Credit                    1700
        141 Trenna               Rajs                            3500 Control And Credit                    1700
        142 Curtis               Davies                          3100 Control And Credit                    1700
        143 Randall              Matos                           2600 Control And Credit                    1700
        144 Peter                Vargas                          2500 Control And Credit                    1700
        145 John                 Russell                        14000 Control And Credit                    1700
        146 Karen                Partners                       13500 Control And Credit                    1700
        147 Alberto              Errazuriz                      12000 Control And Credit                    1700
        148 Gerald               Cambrault                      11000 Control And Credit                    1700
        149 Eleni                Zlotkey                        10500 Control And Credit                    1700
        150 Peter                Tucker                         10000 Control And Credit                    1700
        151 David                Bernstein                       9500 Control And Credit                    1700
        152 Peter                Hall                            9000 Control And Credit                    1700
        153 Christopher          Olsen                           8000 Control And Credit                    1700
        154 Nanette              Cambrault                       7500 Control And Credit                    1700
        155 Oliver               Tuvault                         7000 Control And Credit                    1700
        156 Janette              King                           10000 Control And Credit                    1700
        157 Patrick              Sully                           9500 Control And Credit                    1700
        158 Allan                McEwen                          9000 Control And Credit                    1700
        159 Lindsey              Smith                           8000 Control And Credit                    1700
        160 Louise               Doran                           7500 Control And Credit                    1700
        161 Sarath               Sewall                          7000 Control And Credit                    1700
        162 Clara                Vishney                        10500 Control And Credit                    1700
        163 Danielle             Greene                          9500 Control And Credit                    1700
        164 Mattea               Marvins                         7200 Control And Credit                    1700
        165 David                Lee                             6800 Control And Credit                    1700
        166 Sundar               Ande                            6400 Control And Credit                    1700
        167 Amit                 Banda                           6200 Control And Credit                    1700
        168 Lisa                 Ozer                           11500 Control And Credit                    1700
        169 Harrison             Bloom                          10000 Control And Credit                    1700
        170 Tayler               Fox                             9600 Control And Credit                    1700
        171 William              Smith                           7400 Control And Credit                    1700
        172 Elizabeth            Bates                           7300 Control And Credit                    1700
        173 Sundita              Kumar                           6100 Control And Credit                    1700
        174 Ellen                Abel                           11000 Control And Credit                    1700
        175 Alyssa               Hutton                          8800 Control And Credit                    1700
        176 Jonathon             Taylor                          8600 Control And Credit                    1700
        177 Jack                 Livingston                      8400 Control And Credit                    1700
        178 Kimberely            Grant                           7000 Control And Credit                    1700
        179 Charles              Johnson                         6200 Control And Credit                    1700
        180 Winston              Taylor                          3200 Control And Credit                    1700
        181 Jean                 Fleaur                          3100 Control And Credit                    1700
        182 Martha               Sullivan                        2500 Control And Credit                    1700
        183 Girard               Geoni                           2800 Control And Credit                    1700
        184 Nandita              Sarchand                        4200 Control And Credit                    1700
        185 Alexis               Bull                            4100 Control And Credit                    1700
        186 Julia                Dellinger                       3400 Control And Credit                    1700
        187 Anthony              Cabrio                          3000 Control And Credit                    1700
        188 Kelly                Chung                           3800 Control And Credit                    1700
        189 Jennifer             Dilly                           3600 Control And Credit                    1700
        190 Timothy              Gates                           2900 Control And Credit                    1700
        191 Randall              Perkins                         2500 Control And Credit                    1700
        192 Sarah                Bell                            4000 Control And Credit                    1700
        193 Britney              Everett                         3900 Control And Credit                    1700

EMPLOYEE_ID FIRST_NAME           LAST_NAME                     SALARY DEPARTMENT_NAME                LOCATION_ID
----------- -------------------- ------------------------- ---------- ------------------------------ -----------
        194 Samuel               McCain                          3200 Control And Credit                    1700
        195 Vance                Jones                           2800 Control And Credit                    1700
        196 Alana                Walsh                           3100 Control And Credit                    1700
        197 Kevin                Feeney                          3000 Control And Credit                    1700
        198 Donald               OConnell                        2600 Control And Credit                    1700
        199 Douglas              Grant                           2600 Control And Credit                    1700
        200 Jennifer             Whalen                          4400 Control And Credit                    1700
        201 Michael              Hartstein                      13000 Control And Credit                    1700
        202 Pat                  Fay                             6000 Control And Credit                    1700
        203 Susan                Mavris                          6500 Control And Credit                    1700
        204 Hermann              Baer                           10000 Control And Credit                    1700
        205 Shelley              Higgins                        12008 Control And Credit                    1700
        206 William              Gietz                           8300 Control And Credit                    1700
        100 Steven               King                           24000 Shareholder Services                  1700
        101 Neena                Kochhar                        17000 Shareholder Services                  1700
        102 Lex                  De Haan                        17000 Shareholder Services                  1700
        103 Alexander            Hunold                          9000 Shareholder Services                  1700
        104 Bruce                Ernst                           6000 Shareholder Services                  1700
        105 David                Austin                          4800 Shareholder Services                  1700
        106 Valli                Pataballa                       4800 Shareholder Services                  1700
        107 Diana                Lorentz                         4200 Shareholder Services                  1700
        108 Nancy                Greenberg                      12008 Shareholder Services                  1700
        109 Daniel               Faviet                          9000 Shareholder Services                  1700
        110 John                 Chen                            8200 Shareholder Services                  1700
        111 Ismael               Sciarra                         7700 Shareholder Services                  1700
        112 Jose Manuel          Urman                           7800 Shareholder Services                  1700
        113 Luis                 Popp                            6900 Shareholder Services                  1700
        114 Den                  Raphaely                       11000 Shareholder Services                  1700
        115 Alexander            Khoo                            3100 Shareholder Services                  1700
        116 Shelli               Baida                           2900 Shareholder Services                  1700
        117 Sigal                Tobias                          2800 Shareholder Services                  1700
        118 Guy                  Himuro                          2600 Shareholder Services                  1700
        119 Karen                Colmenares                      2500 Shareholder Services                  1700
        120 Matthew              Weiss                           8000 Shareholder Services                  1700
        121 Adam                 Fripp                           8200 Shareholder Services                  1700
        122 Payam                Kaufling                        7900 Shareholder Services                  1700
        123 Shanta               Vollman                         6500 Shareholder Services                  1700
        124 Kevin                Mourgos                         5800 Shareholder Services                  1700
        125 Julia                Nayer                           3200 Shareholder Services                  1700
        126 Irene                Mikkilineni                     2700 Shareholder Services                  1700
        127 James                Landry                          2400 Shareholder Services                  1700
        128 Steven               Markle                          2200 Shareholder Services                  1700
        129 Laura                Bissot                          3300 Shareholder Services                  1700
        130 Mozhe                Atkinson                        2800 Shareholder Services                  1700
        131 James                Marlow                          2500 Shareholder Services                  1700
        132 TJ                   Olson                           2100 Shareholder Services                  1700
        133 Jason                Mallin                          3300 Shareholder Services                  1700
        134 Michael              Rogers                          2900 Shareholder Services                  1700
        135 Ki                   Gee                             2400 Shareholder Services                  1700
        136 Hazel                Philtanker                      2200 Shareholder Services                  1700
        137 Renske               Ladwig                          3600 Shareholder Services                  1700
        138 Stephen              Stiles                          3200 Shareholder Services                  1700
        139 John                 Seo                             2700 Shareholder Services                  1700
        140 Joshua               Patel                           2500 Shareholder Services                  1700
        141 Trenna               Rajs                            3500 Shareholder Services                  1700
        142 Curtis               Davies                          3100 Shareholder Services                  1700
        143 Randall              Matos                           2600 Shareholder Services                  1700
        144 Peter                Vargas                          2500 Shareholder Services                  1700
        145 John                 Russell                        14000 Shareholder Services                  1700
        146 Karen                Partners                       13500 Shareholder Services                  1700
        147 Alberto              Errazuriz                      12000 Shareholder Services                  1700
        148 Gerald               Cambrault                      11000 Shareholder Services                  1700
        149 Eleni                Zlotkey                        10500 Shareholder Services                  1700
        150 Peter                Tucker                         10000 Shareholder Services                  1700
        151 David                Bernstein                       9500 Shareholder Services                  1700
        152 Peter                Hall                            9000 Shareholder Services                  1700
        153 Christopher          Olsen                           8000 Shareholder Services                  1700
        154 Nanette              Cambrault                       7500 Shareholder Services                  1700
        155 Oliver               Tuvault                         7000 Shareholder Services                  1700
        156 Janette              King                           10000 Shareholder Services                  1700
        157 Patrick              Sully                           9500 Shareholder Services                  1700
        158 Allan                McEwen                          9000 Shareholder Services                  1700
        159 Lindsey              Smith                           8000 Shareholder Services                  1700
        160 Louise               Doran                           7500 Shareholder Services                  1700
        161 Sarath               Sewall                          7000 Shareholder Services                  1700
        162 Clara                Vishney                        10500 Shareholder Services                  1700
        163 Danielle             Greene                          9500 Shareholder Services                  1700
        164 Mattea               Marvins                         7200 Shareholder Services                  1700
        165 David                Lee                             6800 Shareholder Services                  1700
        166 Sundar               Ande                            6400 Shareholder Services                  1700
        167 Amit                 Banda                           6200 Shareholder Services                  1700
        168 Lisa                 Ozer                           11500 Shareholder Services                  1700
        169 Harrison             Bloom                          10000 Shareholder Services                  1700
        170 Tayler               Fox                             9600 Shareholder Services                  1700
        171 William              Smith                           7400 Shareholder Services                  1700
        172 Elizabeth            Bates                           7300 Shareholder Services                  1700
        173 Sundita              Kumar                           6100 Shareholder Services                  1700
        174 Ellen                Abel                           11000 Shareholder Services                  1700
        175 Alyssa               Hutton                          8800 Shareholder Services                  1700
        176 Jonathon             Taylor                          8600 Shareholder Services                  1700
        177 Jack                 Livingston                      8400 Shareholder Services                  1700
        178 Kimberely            Grant                           7000 Shareholder Services                  1700
        179 Charles              Johnson                         6200 Shareholder Services                  1700
        180 Winston              Taylor                          3200 Shareholder Services                  1700
        181 Jean                 Fleaur                          3100 Shareholder Services                  1700
        182 Martha               Sullivan                        2500 Shareholder Services                  1700
        183 Girard               Geoni                           2800 Shareholder Services                  1700
        184 Nandita              Sarchand                        4200 Shareholder Services                  1700
        185 Alexis               Bull                            4100 Shareholder Services                  1700
        186 Julia                Dellinger                       3400 Shareholder Services                  1700
        187 Anthony              Cabrio                          3000 Shareholder Services                  1700
        188 Kelly                Chung                           3800 Shareholder Services                  1700
        189 Jennifer             Dilly                           3600 Shareholder Services                  1700
        190 Timothy              Gates                           2900 Shareholder Services                  1700
        191 Randall              Perkins                         2500 Shareholder Services                  1700
        192 Sarah                Bell                            4000 Shareholder Services                  1700
        193 Britney              Everett                         3900 Shareholder Services                  1700
        194 Samuel               McCain                          3200 Shareholder Services                  1700
        195 Vance                Jones                           2800 Shareholder Services                  1700
        196 Alana                Walsh                           3100 Shareholder Services                  1700
        197 Kevin                Feeney                          3000 Shareholder Services                  1700
        198 Donald               OConnell                        2600 Shareholder Services                  1700
        199 Douglas              Grant                           2600 Shareholder Services                  1700
        200 Jennifer             Whalen                          4400 Shareholder Services                  1700
        201 Michael              Hartstein                      13000 Shareholder Services                  1700
        202 Pat                  Fay                             6000 Shareholder Services                  1700
        203 Susan                Mavris                          6500 Shareholder Services                  1700
        204 Hermann              Baer                           10000 Shareholder Services                  1700
        205 Shelley              Higgins                        12008 Shareholder Services                  1700
        206 William              Gietz                           8300 Shareholder Services                  1700
        100 Steven               King                           24000 Benefits                              1700
        101 Neena                Kochhar                        17000 Benefits                              1700
        102 Lex                  De Haan                        17000 Benefits                              1700
        103 Alexander            Hunold                          9000 Benefits                              1700
        104 Bruce                Ernst                           6000 Benefits                              1700
        105 David                Austin                          4800 Benefits                              1700
        106 Valli                Pataballa                       4800 Benefits                              1700
        107 Diana                Lorentz                         4200 Benefits                              1700
        108 Nancy                Greenberg                      12008 Benefits                              1700
        109 Daniel               Faviet                          9000 Benefits                              1700
        110 John                 Chen                            8200 Benefits                              1700
        111 Ismael               Sciarra                         7700 Benefits                              1700
        112 Jose Manuel          Urman                           7800 Benefits                              1700
        113 Luis                 Popp                            6900 Benefits                              1700
        114 Den                  Raphaely                       11000 Benefits                              1700
        115 Alexander            Khoo                            3100 Benefits                              1700
        116 Shelli               Baida                           2900 Benefits                              1700
        117 Sigal                Tobias                          2800 Benefits                              1700
        118 Guy                  Himuro                          2600 Benefits                              1700
        119 Karen                Colmenares                      2500 Benefits                              1700
        120 Matthew              Weiss                           8000 Benefits                              1700
        121 Adam                 Fripp                           8200 Benefits                              1700
        122 Payam                Kaufling                        7900 Benefits                              1700
        123 Shanta               Vollman                         6500 Benefits                              1700
        124 Kevin                Mourgos                         5800 Benefits                              1700
        125 Julia                Nayer                           3200 Benefits                              1700
        126 Irene                Mikkilineni                     2700 Benefits                              1700
        127 James                Landry                          2400 Benefits                              1700
        128 Steven               Markle                          2200 Benefits                              1700
        129 Laura                Bissot                          3300 Benefits                              1700
        130 Mozhe                Atkinson                        2800 Benefits                              1700
        131 James                Marlow                          2500 Benefits                              1700
        132 TJ                   Olson                           2100 Benefits                              1700
        133 Jason                Mallin                          3300 Benefits                              1700
        134 Michael              Rogers                          2900 Benefits                              1700
        135 Ki                   Gee                             2400 Benefits                              1700
        136 Hazel                Philtanker                      2200 Benefits                              1700
        137 Renske               Ladwig                          3600 Benefits                              1700
        138 Stephen              Stiles                          3200 Benefits                              1700
        139 John                 Seo                             2700 Benefits                              1700
        140 Joshua               Patel                           2500 Benefits                              1700
        141 Trenna               Rajs                            3500 Benefits                              1700
        142 Curtis               Davies                          3100 Benefits                              1700
        143 Randall              Matos                           2600 Benefits                              1700
        144 Peter                Vargas                          2500 Benefits                              1700
        145 John                 Russell                        14000 Benefits                              1700
        146 Karen                Partners                       13500 Benefits                              1700
        147 Alberto              Errazuriz                      12000 Benefits                              1700
        148 Gerald               Cambrault                      11000 Benefits                              1700
        149 Eleni                Zlotkey                        10500 Benefits                              1700
        150 Peter                Tucker                         10000 Benefits                              1700
        151 David                Bernstein                       9500 Benefits                              1700
        152 Peter                Hall                            9000 Benefits                              1700
        153 Christopher          Olsen                           8000 Benefits                              1700
        154 Nanette              Cambrault                       7500 Benefits                              1700
        155 Oliver               Tuvault                         7000 Benefits                              1700
        156 Janette              King                           10000 Benefits                              1700
        157 Patrick              Sully                           9500 Benefits                              1700
        158 Allan                McEwen                          9000 Benefits                              1700
        159 Lindsey              Smith                           8000 Benefits                              1700
        160 Louise               Doran                           7500 Benefits                              1700
        161 Sarath               Sewall                          7000 Benefits                              1700
        162 Clara                Vishney                        10500 Benefits                              1700
        163 Danielle             Greene                          9500 Benefits                              1700
        164 Mattea               Marvins                         7200 Benefits                              1700
        165 David                Lee                             6800 Benefits                              1700
        166 Sundar               Ande                            6400 Benefits                              1700
        167 Amit                 Banda                           6200 Benefits                              1700
        168 Lisa                 Ozer                           11500 Benefits                              1700
        169 Harrison             Bloom                          10000 Benefits                              1700
        170 Tayler               Fox                             9600 Benefits                              1700
        171 William              Smith                           7400 Benefits                              1700
        172 Elizabeth            Bates                           7300 Benefits                              1700
        173 Sundita              Kumar                           6100 Benefits                              1700
        174 Ellen                Abel                           11000 Benefits                              1700
        175 Alyssa               Hutton                          8800 Benefits                              1700
        176 Jonathon             Taylor                          8600 Benefits                              1700
        177 Jack                 Livingston                      8400 Benefits                              1700
        178 Kimberely            Grant                           7000 Benefits                              1700
        179 Charles              Johnson                         6200 Benefits                              1700
        180 Winston              Taylor                          3200 Benefits                              1700
        181 Jean                 Fleaur                          3100 Benefits                              1700
        182 Martha               Sullivan                        2500 Benefits                              1700
        183 Girard               Geoni                           2800 Benefits                              1700
        184 Nandita              Sarchand                        4200 Benefits                              1700
        185 Alexis               Bull                            4100 Benefits                              1700
        186 Julia                Dellinger                       3400 Benefits                              1700
        187 Anthony              Cabrio                          3000 Benefits                              1700
        188 Kelly                Chung                           3800 Benefits                              1700
        189 Jennifer             Dilly                           3600 Benefits                              1700
        190 Timothy              Gates                           2900 Benefits                              1700
        191 Randall              Perkins                         2500 Benefits                              1700
        192 Sarah                Bell                            4000 Benefits                              1700
        193 Britney              Everett                         3900 Benefits                              1700
        194 Samuel               McCain                          3200 Benefits                              1700
        195 Vance                Jones                           2800 Benefits                              1700
        196 Alana                Walsh                           3100 Benefits                              1700
        197 Kevin                Feeney                          3000 Benefits                              1700
        198 Donald               OConnell                        2600 Benefits                              1700
        199 Douglas              Grant                           2600 Benefits                              1700
        200 Jennifer             Whalen                          4400 Benefits                              1700
        201 Michael              Hartstein                      13000 Benefits                              1700
        202 Pat                  Fay                             6000 Benefits                              1700
        203 Susan                Mavris                          6500 Benefits                              1700
        204 Hermann              Baer                           10000 Benefits                              1700
        205 Shelley              Higgins                        12008 Benefits                              1700
        206 William              Gietz                           8300 Benefits                              1700
        100 Steven               King                           24000 Manufacturing                         1700
        101 Neena                Kochhar                        17000 Manufacturing                         1700
        102 Lex                  De Haan                        17000 Manufacturing                         1700
        103 Alexander            Hunold                          9000 Manufacturing                         1700
        104 Bruce                Ernst                           6000 Manufacturing                         1700
        105 David                Austin                          4800 Manufacturing                         1700
        106 Valli                Pataballa                       4800 Manufacturing                         1700
        107 Diana                Lorentz                         4200 Manufacturing                         1700
        108 Nancy                Greenberg                      12008 Manufacturing                         1700
        109 Daniel               Faviet                          9000 Manufacturing                         1700
        110 John                 Chen                            8200 Manufacturing                         1700
        111 Ismael               Sciarra                         7700 Manufacturing                         1700
        112 Jose Manuel          Urman                           7800 Manufacturing                         1700
        113 Luis                 Popp                            6900 Manufacturing                         1700
        114 Den                  Raphaely                       11000 Manufacturing                         1700
        115 Alexander            Khoo                            3100 Manufacturing                         1700
        116 Shelli               Baida                           2900 Manufacturing                         1700
        117 Sigal                Tobias                          2800 Manufacturing                         1700
        118 Guy                  Himuro                          2600 Manufacturing                         1700
        119 Karen                Colmenares                      2500 Manufacturing                         1700
        120 Matthew              Weiss                           8000 Manufacturing                         1700
        121 Adam                 Fripp                           8200 Manufacturing                         1700
        122 Payam                Kaufling                        7900 Manufacturing                         1700
        123 Shanta               Vollman                         6500 Manufacturing                         1700
        124 Kevin                Mourgos                         5800 Manufacturing                         1700
        125 Julia                Nayer                           3200 Manufacturing                         1700
        126 Irene                Mikkilineni                     2700 Manufacturing                         1700
        127 James                Landry                          2400 Manufacturing                         1700
        128 Steven               Markle                          2200 Manufacturing                         1700
        129 Laura                Bissot                          3300 Manufacturing                         1700
        130 Mozhe                Atkinson                        2800 Manufacturing                         1700
        131 James                Marlow                          2500 Manufacturing                         1700
        132 TJ                   Olson                           2100 Manufacturing                         1700
        133 Jason                Mallin                          3300 Manufacturing                         1700
        134 Michael              Rogers                          2900 Manufacturing                         1700
        135 Ki                   Gee                             2400 Manufacturing                         1700
        136 Hazel                Philtanker                      2200 Manufacturing                         1700
        137 Renske               Ladwig                          3600 Manufacturing                         1700
        138 Stephen              Stiles                          3200 Manufacturing                         1700
        139 John                 Seo                             2700 Manufacturing                         1700
        140 Joshua               Patel                           2500 Manufacturing                         1700
        141 Trenna               Rajs                            3500 Manufacturing                         1700
        142 Curtis               Davies                          3100 Manufacturing                         1700
        143 Randall              Matos                           2600 Manufacturing                         1700
        144 Peter                Vargas                          2500 Manufacturing                         1700
        145 John                 Russell                        14000 Manufacturing                         1700
        146 Karen                Partners                       13500 Manufacturing                         1700
        147 Alberto              Errazuriz                      12000 Manufacturing                         1700
        148 Gerald               Cambrault                      11000 Manufacturing                         1700
        149 Eleni                Zlotkey                        10500 Manufacturing                         1700
        150 Peter                Tucker                         10000 Manufacturing                         1700
        151 David                Bernstein                       9500 Manufacturing                         1700
        152 Peter                Hall                            9000 Manufacturing                         1700
        153 Christopher          Olsen                           8000 Manufacturing                         1700
        154 Nanette              Cambrault                       7500 Manufacturing                         1700
        155 Oliver               Tuvault                         7000 Manufacturing                         1700
        156 Janette              King                           10000 Manufacturing                         1700
        157 Patrick              Sully                           9500 Manufacturing                         1700
        158 Allan                McEwen                          9000 Manufacturing                         1700
        159 Lindsey              Smith                           8000 Manufacturing                         1700
        160 Louise               Doran                           7500 Manufacturing                         1700
        161 Sarath               Sewall                          7000 Manufacturing                         1700
        162 Clara                Vishney                        10500 Manufacturing                         1700
        163 Danielle             Greene                          9500 Manufacturing                         1700
        164 Mattea               Marvins                         7200 Manufacturing                         1700
        165 David                Lee                             6800 Manufacturing                         1700
        166 Sundar               Ande                            6400 Manufacturing                         1700
        167 Amit                 Banda                           6200 Manufacturing                         1700
        168 Lisa                 Ozer                           11500 Manufacturing                         1700
        169 Harrison             Bloom                          10000 Manufacturing                         1700

EMPLOYEE_ID FIRST_NAME           LAST_NAME                     SALARY DEPARTMENT_NAME                LOCATION_ID
----------- -------------------- ------------------------- ---------- ------------------------------ -----------
        170 Tayler               Fox                             9600 Manufacturing                         1700
        171 William              Smith                           7400 Manufacturing                         1700
        172 Elizabeth            Bates                           7300 Manufacturing                         1700
        173 Sundita              Kumar                           6100 Manufacturing                         1700
        174 Ellen                Abel                           11000 Manufacturing                         1700
        175 Alyssa               Hutton                          8800 Manufacturing                         1700
        176 Jonathon             Taylor                          8600 Manufacturing                         1700
        177 Jack                 Livingston                      8400 Manufacturing                         1700
        178 Kimberely            Grant                           7000 Manufacturing                         1700
        179 Charles              Johnson                         6200 Manufacturing                         1700
        180 Winston              Taylor                          3200 Manufacturing                         1700
        181 Jean                 Fleaur                          3100 Manufacturing                         1700
        182 Martha               Sullivan                        2500 Manufacturing                         1700
        183 Girard               Geoni                           2800 Manufacturing                         1700
        184 Nandita              Sarchand                        4200 Manufacturing                         1700
        185 Alexis               Bull                            4100 Manufacturing                         1700
        186 Julia                Dellinger                       3400 Manufacturing                         1700
        187 Anthony              Cabrio                          3000 Manufacturing                         1700
        188 Kelly                Chung                           3800 Manufacturing                         1700
        189 Jennifer             Dilly                           3600 Manufacturing                         1700
        190 Timothy              Gates                           2900 Manufacturing                         1700
        191 Randall              Perkins                         2500 Manufacturing                         1700
        192 Sarah                Bell                            4000 Manufacturing                         1700
        193 Britney              Everett                         3900 Manufacturing                         1700
        194 Samuel               McCain                          3200 Manufacturing                         1700
        195 Vance                Jones                           2800 Manufacturing                         1700
        196 Alana                Walsh                           3100 Manufacturing                         1700
        197 Kevin                Feeney                          3000 Manufacturing                         1700
        198 Donald               OConnell                        2600 Manufacturing                         1700
        199 Douglas              Grant                           2600 Manufacturing                         1700
        200 Jennifer             Whalen                          4400 Manufacturing                         1700
        201 Michael              Hartstein                      13000 Manufacturing                         1700
        202 Pat                  Fay                             6000 Manufacturing                         1700
        203 Susan                Mavris                          6500 Manufacturing                         1700
        204 Hermann              Baer                           10000 Manufacturing                         1700
        205 Shelley              Higgins                        12008 Manufacturing                         1700
        206 William              Gietz                           8300 Manufacturing                         1700
        100 Steven               King                           24000 Construction                          1700
        101 Neena                Kochhar                        17000 Construction                          1700
        102 Lex                  De Haan                        17000 Construction                          1700
        103 Alexander            Hunold                          9000 Construction                          1700
        104 Bruce                Ernst                           6000 Construction                          1700
        105 David                Austin                          4800 Construction                          1700
        106 Valli                Pataballa                       4800 Construction                          1700
        107 Diana                Lorentz                         4200 Construction                          1700
        108 Nancy                Greenberg                      12008 Construction                          1700
        109 Daniel               Faviet                          9000 Construction                          1700
        110 John                 Chen                            8200 Construction                          1700
        111 Ismael               Sciarra                         7700 Construction                          1700
        112 Jose Manuel          Urman                           7800 Construction                          1700
        113 Luis                 Popp                            6900 Construction                          1700
        114 Den                  Raphaely                       11000 Construction                          1700
        115 Alexander            Khoo                            3100 Construction                          1700
        116 Shelli               Baida                           2900 Construction                          1700
        117 Sigal                Tobias                          2800 Construction                          1700
        118 Guy                  Himuro                          2600 Construction                          1700
        119 Karen                Colmenares                      2500 Construction                          1700
        120 Matthew              Weiss                           8000 Construction                          1700
        121 Adam                 Fripp                           8200 Construction                          1700
        122 Payam                Kaufling                        7900 Construction                          1700
        123 Shanta               Vollman                         6500 Construction                          1700
        124 Kevin                Mourgos                         5800 Construction                          1700
        125 Julia                Nayer                           3200 Construction                          1700
        126 Irene                Mikkilineni                     2700 Construction                          1700
        127 James                Landry                          2400 Construction                          1700
        128 Steven               Markle                          2200 Construction                          1700
        129 Laura                Bissot                          3300 Construction                          1700
        130 Mozhe                Atkinson                        2800 Construction                          1700
        131 James                Marlow                          2500 Construction                          1700
        132 TJ                   Olson                           2100 Construction                          1700
        133 Jason                Mallin                          3300 Construction                          1700
        134 Michael              Rogers                          2900 Construction                          1700
        135 Ki                   Gee                             2400 Construction                          1700
        136 Hazel                Philtanker                      2200 Construction                          1700
        137 Renske               Ladwig                          3600 Construction                          1700
        138 Stephen              Stiles                          3200 Construction                          1700
        139 John                 Seo                             2700 Construction                          1700
        140 Joshua               Patel                           2500 Construction                          1700
        141 Trenna               Rajs                            3500 Construction                          1700
        142 Curtis               Davies                          3100 Construction                          1700
        143 Randall              Matos                           2600 Construction                          1700
        144 Peter                Vargas                          2500 Construction                          1700
        145 John                 Russell                        14000 Construction                          1700
        146 Karen                Partners                       13500 Construction                          1700
        147 Alberto              Errazuriz                      12000 Construction                          1700
        148 Gerald               Cambrault                      11000 Construction                          1700
        149 Eleni                Zlotkey                        10500 Construction                          1700
        150 Peter                Tucker                         10000 Construction                          1700
        151 David                Bernstein                       9500 Construction                          1700
        152 Peter                Hall                            9000 Construction                          1700
        153 Christopher          Olsen                           8000 Construction                          1700
        154 Nanette              Cambrault                       7500 Construction                          1700
        155 Oliver               Tuvault                         7000 Construction                          1700
        156 Janette              King                           10000 Construction                          1700
        157 Patrick              Sully                           9500 Construction                          1700
        158 Allan                McEwen                          9000 Construction                          1700
        159 Lindsey              Smith                           8000 Construction                          1700
        160 Louise               Doran                           7500 Construction                          1700
        161 Sarath               Sewall                          7000 Construction                          1700
        162 Clara                Vishney                        10500 Construction                          1700
        163 Danielle             Greene                          9500 Construction                          1700
        164 Mattea               Marvins                         7200 Construction                          1700
        165 David                Lee                             6800 Construction                          1700
        166 Sundar               Ande                            6400 Construction                          1700
        167 Amit                 Banda                           6200 Construction                          1700
        168 Lisa                 Ozer                           11500 Construction                          1700
        169 Harrison             Bloom                          10000 Construction                          1700
        170 Tayler               Fox                             9600 Construction                          1700
        171 William              Smith                           7400 Construction                          1700
        172 Elizabeth            Bates                           7300 Construction                          1700
        173 Sundita              Kumar                           6100 Construction                          1700
        174 Ellen                Abel                           11000 Construction                          1700
        175 Alyssa               Hutton                          8800 Construction                          1700
        176 Jonathon             Taylor                          8600 Construction                          1700
        177 Jack                 Livingston                      8400 Construction                          1700
        178 Kimberely            Grant                           7000 Construction                          1700
        179 Charles              Johnson                         6200 Construction                          1700
        180 Winston              Taylor                          3200 Construction                          1700
        181 Jean                 Fleaur                          3100 Construction                          1700
        182 Martha               Sullivan                        2500 Construction                          1700
        183 Girard               Geoni                           2800 Construction                          1700
        184 Nandita              Sarchand                        4200 Construction                          1700
        185 Alexis               Bull                            4100 Construction                          1700
        186 Julia                Dellinger                       3400 Construction                          1700
        187 Anthony              Cabrio                          3000 Construction                          1700
        188 Kelly                Chung                           3800 Construction                          1700
        189 Jennifer             Dilly                           3600 Construction                          1700
        190 Timothy              Gates                           2900 Construction                          1700
        191 Randall              Perkins                         2500 Construction                          1700
        192 Sarah                Bell                            4000 Construction                          1700
        193 Britney              Everett                         3900 Construction                          1700
        194 Samuel               McCain                          3200 Construction                          1700
        195 Vance                Jones                           2800 Construction                          1700
        196 Alana                Walsh                           3100 Construction                          1700
        197 Kevin                Feeney                          3000 Construction                          1700
        198 Donald               OConnell                        2600 Construction                          1700
        199 Douglas              Grant                           2600 Construction                          1700
        200 Jennifer             Whalen                          4400 Construction                          1700
        201 Michael              Hartstein                      13000 Construction                          1700
        202 Pat                  Fay                             6000 Construction                          1700
        203 Susan                Mavris                          6500 Construction                          1700
        204 Hermann              Baer                           10000 Construction                          1700
        205 Shelley              Higgins                        12008 Construction                          1700
        206 William              Gietz                           8300 Construction                          1700
        100 Steven               King                           24000 Contracting                           1700
        101 Neena                Kochhar                        17000 Contracting                           1700
        102 Lex                  De Haan                        17000 Contracting                           1700
        103 Alexander            Hunold                          9000 Contracting                           1700
        104 Bruce                Ernst                           6000 Contracting                           1700
        105 David                Austin                          4800 Contracting                           1700
        106 Valli                Pataballa                       4800 Contracting                           1700
        107 Diana                Lorentz                         4200 Contracting                           1700
        108 Nancy                Greenberg                      12008 Contracting                           1700
        109 Daniel               Faviet                          9000 Contracting                           1700
        110 John                 Chen                            8200 Contracting                           1700
        111 Ismael               Sciarra                         7700 Contracting                           1700
        112 Jose Manuel          Urman                           7800 Contracting                           1700
        113 Luis                 Popp                            6900 Contracting                           1700
        114 Den                  Raphaely                       11000 Contracting                           1700
        115 Alexander            Khoo                            3100 Contracting                           1700
        116 Shelli               Baida                           2900 Contracting                           1700
        117 Sigal                Tobias                          2800 Contracting                           1700
        118 Guy                  Himuro                          2600 Contracting                           1700
        119 Karen                Colmenares                      2500 Contracting                           1700
        120 Matthew              Weiss                           8000 Contracting                           1700
        121 Adam                 Fripp                           8200 Contracting                           1700
        122 Payam                Kaufling                        7900 Contracting                           1700
        123 Shanta               Vollman                         6500 Contracting                           1700
        124 Kevin                Mourgos                         5800 Contracting                           1700
        125 Julia                Nayer                           3200 Contracting                           1700
        126 Irene                Mikkilineni                     2700 Contracting                           1700
        127 James                Landry                          2400 Contracting                           1700
        128 Steven               Markle                          2200 Contracting                           1700
        129 Laura                Bissot                          3300 Contracting                           1700
        130 Mozhe                Atkinson                        2800 Contracting                           1700
        131 James                Marlow                          2500 Contracting                           1700
        132 TJ                   Olson                           2100 Contracting                           1700
        133 Jason                Mallin                          3300 Contracting                           1700
        134 Michael              Rogers                          2900 Contracting                           1700
        135 Ki                   Gee                             2400 Contracting                           1700
        136 Hazel                Philtanker                      2200 Contracting                           1700
        137 Renske               Ladwig                          3600 Contracting                           1700
        138 Stephen              Stiles                          3200 Contracting                           1700
        139 John                 Seo                             2700 Contracting                           1700
        140 Joshua               Patel                           2500 Contracting                           1700
        141 Trenna               Rajs                            3500 Contracting                           1700
        142 Curtis               Davies                          3100 Contracting                           1700
        143 Randall              Matos                           2600 Contracting                           1700
        144 Peter                Vargas                          2500 Contracting                           1700
        145 John                 Russell                        14000 Contracting                           1700
        146 Karen                Partners                       13500 Contracting                           1700
        147 Alberto              Errazuriz                      12000 Contracting                           1700
        148 Gerald               Cambrault                      11000 Contracting                           1700
        149 Eleni                Zlotkey                        10500 Contracting                           1700
        150 Peter                Tucker                         10000 Contracting                           1700
        151 David                Bernstein                       9500 Contracting                           1700
        152 Peter                Hall                            9000 Contracting                           1700
        153 Christopher          Olsen                           8000 Contracting                           1700
        154 Nanette              Cambrault                       7500 Contracting                           1700
        155 Oliver               Tuvault                         7000 Contracting                           1700
        156 Janette              King                           10000 Contracting                           1700
        157 Patrick              Sully                           9500 Contracting                           1700
        158 Allan                McEwen                          9000 Contracting                           1700
        159 Lindsey              Smith                           8000 Contracting                           1700
        160 Louise               Doran                           7500 Contracting                           1700
        161 Sarath               Sewall                          7000 Contracting                           1700
        162 Clara                Vishney                        10500 Contracting                           1700
        163 Danielle             Greene                          9500 Contracting                           1700
        164 Mattea               Marvins                         7200 Contracting                           1700
        165 David                Lee                             6800 Contracting                           1700
        166 Sundar               Ande                            6400 Contracting                           1700
        167 Amit                 Banda                           6200 Contracting                           1700
        168 Lisa                 Ozer                           11500 Contracting                           1700
        169 Harrison             Bloom                          10000 Contracting                           1700
        170 Tayler               Fox                             9600 Contracting                           1700
        171 William              Smith                           7400 Contracting                           1700
        172 Elizabeth            Bates                           7300 Contracting                           1700
        173 Sundita              Kumar                           6100 Contracting                           1700
        174 Ellen                Abel                           11000 Contracting                           1700
        175 Alyssa               Hutton                          8800 Contracting                           1700
        176 Jonathon             Taylor                          8600 Contracting                           1700
        177 Jack                 Livingston                      8400 Contracting                           1700
        178 Kimberely            Grant                           7000 Contracting                           1700
        179 Charles              Johnson                         6200 Contracting                           1700
        180 Winston              Taylor                          3200 Contracting                           1700
        181 Jean                 Fleaur                          3100 Contracting                           1700
        182 Martha               Sullivan                        2500 Contracting                           1700
        183 Girard               Geoni                           2800 Contracting                           1700
        184 Nandita              Sarchand                        4200 Contracting                           1700
        185 Alexis               Bull                            4100 Contracting                           1700
        186 Julia                Dellinger                       3400 Contracting                           1700
        187 Anthony              Cabrio                          3000 Contracting                           1700
        188 Kelly                Chung                           3800 Contracting                           1700
        189 Jennifer             Dilly                           3600 Contracting                           1700
        190 Timothy              Gates                           2900 Contracting                           1700
        191 Randall              Perkins                         2500 Contracting                           1700
        192 Sarah                Bell                            4000 Contracting                           1700
        193 Britney              Everett                         3900 Contracting                           1700
        194 Samuel               McCain                          3200 Contracting                           1700
        195 Vance                Jones                           2800 Contracting                           1700
        196 Alana                Walsh                           3100 Contracting                           1700
        197 Kevin                Feeney                          3000 Contracting                           1700
        198 Donald               OConnell                        2600 Contracting                           1700
        199 Douglas              Grant                           2600 Contracting                           1700
        200 Jennifer             Whalen                          4400 Contracting                           1700
        201 Michael              Hartstein                      13000 Contracting                           1700
        202 Pat                  Fay                             6000 Contracting                           1700
        203 Susan                Mavris                          6500 Contracting                           1700
        204 Hermann              Baer                           10000 Contracting                           1700
        205 Shelley              Higgins                        12008 Contracting                           1700
        206 William              Gietz                           8300 Contracting                           1700
        100 Steven               King                           24000 Operations                            1700
        101 Neena                Kochhar                        17000 Operations                            1700
        102 Lex                  De Haan                        17000 Operations                            1700
        103 Alexander            Hunold                          9000 Operations                            1700
        104 Bruce                Ernst                           6000 Operations                            1700
        105 David                Austin                          4800 Operations                            1700
        106 Valli                Pataballa                       4800 Operations                            1700
        107 Diana                Lorentz                         4200 Operations                            1700
        108 Nancy                Greenberg                      12008 Operations                            1700
        109 Daniel               Faviet                          9000 Operations                            1700
        110 John                 Chen                            8200 Operations                            1700
        111 Ismael               Sciarra                         7700 Operations                            1700
        112 Jose Manuel          Urman                           7800 Operations                            1700
        113 Luis                 Popp                            6900 Operations                            1700
        114 Den                  Raphaely                       11000 Operations                            1700
        115 Alexander            Khoo                            3100 Operations                            1700
        116 Shelli               Baida                           2900 Operations                            1700
        117 Sigal                Tobias                          2800 Operations                            1700
        118 Guy                  Himuro                          2600 Operations                            1700
        119 Karen                Colmenares                      2500 Operations                            1700
        120 Matthew              Weiss                           8000 Operations                            1700
        121 Adam                 Fripp                           8200 Operations                            1700
        122 Payam                Kaufling                        7900 Operations                            1700
        123 Shanta               Vollman                         6500 Operations                            1700
        124 Kevin                Mourgos                         5800 Operations                            1700
        125 Julia                Nayer                           3200 Operations                            1700
        126 Irene                Mikkilineni                     2700 Operations                            1700
        127 James                Landry                          2400 Operations                            1700
        128 Steven               Markle                          2200 Operations                            1700
        129 Laura                Bissot                          3300 Operations                            1700
        130 Mozhe                Atkinson                        2800 Operations                            1700
        131 James                Marlow                          2500 Operations                            1700
        132 TJ                   Olson                           2100 Operations                            1700
        133 Jason                Mallin                          3300 Operations                            1700
        134 Michael              Rogers                          2900 Operations                            1700
        135 Ki                   Gee                             2400 Operations                            1700
        136 Hazel                Philtanker                      2200 Operations                            1700
        137 Renske               Ladwig                          3600 Operations                            1700
        138 Stephen              Stiles                          3200 Operations                            1700
        139 John                 Seo                             2700 Operations                            1700
        140 Joshua               Patel                           2500 Operations                            1700
        141 Trenna               Rajs                            3500 Operations                            1700
        142 Curtis               Davies                          3100 Operations                            1700
        143 Randall              Matos                           2600 Operations                            1700
        144 Peter                Vargas                          2500 Operations                            1700
        145 John                 Russell                        14000 Operations                            1700

EMPLOYEE_ID FIRST_NAME           LAST_NAME                     SALARY DEPARTMENT_NAME                LOCATION_ID
----------- -------------------- ------------------------- ---------- ------------------------------ -----------
        146 Karen                Partners                       13500 Operations                            1700
        147 Alberto              Errazuriz                      12000 Operations                            1700
        148 Gerald               Cambrault                      11000 Operations                            1700
        149 Eleni                Zlotkey                        10500 Operations                            1700
        150 Peter                Tucker                         10000 Operations                            1700
        151 David                Bernstein                       9500 Operations                            1700
        152 Peter                Hall                            9000 Operations                            1700
        153 Christopher          Olsen                           8000 Operations                            1700
        154 Nanette              Cambrault                       7500 Operations                            1700
        155 Oliver               Tuvault                         7000 Operations                            1700
        156 Janette              King                           10000 Operations                            1700
        157 Patrick              Sully                           9500 Operations                            1700
        158 Allan                McEwen                          9000 Operations                            1700
        159 Lindsey              Smith                           8000 Operations                            1700
        160 Louise               Doran                           7500 Operations                            1700
        161 Sarath               Sewall                          7000 Operations                            1700
        162 Clara                Vishney                        10500 Operations                            1700
        163 Danielle             Greene                          9500 Operations                            1700
        164 Mattea               Marvins                         7200 Operations                            1700
        165 David                Lee                             6800 Operations                            1700
        166 Sundar               Ande                            6400 Operations                            1700
        167 Amit                 Banda                           6200 Operations                            1700
        168 Lisa                 Ozer                           11500 Operations                            1700
        169 Harrison             Bloom                          10000 Operations                            1700
        170 Tayler               Fox                             9600 Operations                            1700
        171 William              Smith                           7400 Operations                            1700
        172 Elizabeth            Bates                           7300 Operations                            1700
        173 Sundita              Kumar                           6100 Operations                            1700
        174 Ellen                Abel                           11000 Operations                            1700
        175 Alyssa               Hutton                          8800 Operations                            1700
        176 Jonathon             Taylor                          8600 Operations                            1700
        177 Jack                 Livingston                      8400 Operations                            1700
        178 Kimberely            Grant                           7000 Operations                            1700
        179 Charles              Johnson                         6200 Operations                            1700
        180 Winston              Taylor                          3200 Operations                            1700
        181 Jean                 Fleaur                          3100 Operations                            1700
        182 Martha               Sullivan                        2500 Operations                            1700
        183 Girard               Geoni                           2800 Operations                            1700
        184 Nandita              Sarchand                        4200 Operations                            1700
        185 Alexis               Bull                            4100 Operations                            1700
        186 Julia                Dellinger                       3400 Operations                            1700
        187 Anthony              Cabrio                          3000 Operations                            1700
        188 Kelly                Chung                           3800 Operations                            1700
        189 Jennifer             Dilly                           3600 Operations                            1700
        190 Timothy              Gates                           2900 Operations                            1700
        191 Randall              Perkins                         2500 Operations                            1700
        192 Sarah                Bell                            4000 Operations                            1700
        193 Britney              Everett                         3900 Operations                            1700
        194 Samuel               McCain                          3200 Operations                            1700
        195 Vance                Jones                           2800 Operations                            1700
        196 Alana                Walsh                           3100 Operations                            1700
        197 Kevin                Feeney                          3000 Operations                            1700
        198 Donald               OConnell                        2600 Operations                            1700
        199 Douglas              Grant                           2600 Operations                            1700
        200 Jennifer             Whalen                          4400 Operations                            1700
        201 Michael              Hartstein                      13000 Operations                            1700
        202 Pat                  Fay                             6000 Operations                            1700
        203 Susan                Mavris                          6500 Operations                            1700
        204 Hermann              Baer                           10000 Operations                            1700
        205 Shelley              Higgins                        12008 Operations                            1700
        206 William              Gietz                           8300 Operations                            1700
        100 Steven               King                           24000 IT Support                            1700
        101 Neena                Kochhar                        17000 IT Support                            1700
        102 Lex                  De Haan                        17000 IT Support                            1700
        103 Alexander            Hunold                          9000 IT Support                            1700
        104 Bruce                Ernst                           6000 IT Support                            1700
        105 David                Austin                          4800 IT Support                            1700
        106 Valli                Pataballa                       4800 IT Support                            1700
        107 Diana                Lorentz                         4200 IT Support                            1700
        108 Nancy                Greenberg                      12008 IT Support                            1700
        109 Daniel               Faviet                          9000 IT Support                            1700
        110 John                 Chen                            8200 IT Support                            1700
        111 Ismael               Sciarra                         7700 IT Support                            1700
        112 Jose Manuel          Urman                           7800 IT Support                            1700
        113 Luis                 Popp                            6900 IT Support                            1700
        114 Den                  Raphaely                       11000 IT Support                            1700
        115 Alexander            Khoo                            3100 IT Support                            1700
        116 Shelli               Baida                           2900 IT Support                            1700
        117 Sigal                Tobias                          2800 IT Support                            1700
        118 Guy                  Himuro                          2600 IT Support                            1700
        119 Karen                Colmenares                      2500 IT Support                            1700
        120 Matthew              Weiss                           8000 IT Support                            1700
        121 Adam                 Fripp                           8200 IT Support                            1700
        122 Payam                Kaufling                        7900 IT Support                            1700
        123 Shanta               Vollman                         6500 IT Support                            1700
        124 Kevin                Mourgos                         5800 IT Support                            1700
        125 Julia                Nayer                           3200 IT Support                            1700
        126 Irene                Mikkilineni                     2700 IT Support                            1700
        127 James                Landry                          2400 IT Support                            1700
        128 Steven               Markle                          2200 IT Support                            1700
        129 Laura                Bissot                          3300 IT Support                            1700
        130 Mozhe                Atkinson                        2800 IT Support                            1700
        131 James                Marlow                          2500 IT Support                            1700
        132 TJ                   Olson                           2100 IT Support                            1700
        133 Jason                Mallin                          3300 IT Support                            1700
        134 Michael              Rogers                          2900 IT Support                            1700
        135 Ki                   Gee                             2400 IT Support                            1700
        136 Hazel                Philtanker                      2200 IT Support                            1700
        137 Renske               Ladwig                          3600 IT Support                            1700
        138 Stephen              Stiles                          3200 IT Support                            1700
        139 John                 Seo                             2700 IT Support                            1700
        140 Joshua               Patel                           2500 IT Support                            1700
        141 Trenna               Rajs                            3500 IT Support                            1700
        142 Curtis               Davies                          3100 IT Support                            1700
        143 Randall              Matos                           2600 IT Support                            1700
        144 Peter                Vargas                          2500 IT Support                            1700
        145 John                 Russell                        14000 IT Support                            1700
        146 Karen                Partners                       13500 IT Support                            1700
        147 Alberto              Errazuriz                      12000 IT Support                            1700
        148 Gerald               Cambrault                      11000 IT Support                            1700
        149 Eleni                Zlotkey                        10500 IT Support                            1700
        150 Peter                Tucker                         10000 IT Support                            1700
        151 David                Bernstein                       9500 IT Support                            1700
        152 Peter                Hall                            9000 IT Support                            1700
        153 Christopher          Olsen                           8000 IT Support                            1700
        154 Nanette              Cambrault                       7500 IT Support                            1700
        155 Oliver               Tuvault                         7000 IT Support                            1700
        156 Janette              King                           10000 IT Support                            1700
        157 Patrick              Sully                           9500 IT Support                            1700
        158 Allan                McEwen                          9000 IT Support                            1700
        159 Lindsey              Smith                           8000 IT Support                            1700
        160 Louise               Doran                           7500 IT Support                            1700
        161 Sarath               Sewall                          7000 IT Support                            1700
        162 Clara                Vishney                        10500 IT Support                            1700
        163 Danielle             Greene                          9500 IT Support                            1700
        164 Mattea               Marvins                         7200 IT Support                            1700
        165 David                Lee                             6800 IT Support                            1700
        166 Sundar               Ande                            6400 IT Support                            1700
        167 Amit                 Banda                           6200 IT Support                            1700
        168 Lisa                 Ozer                           11500 IT Support                            1700
        169 Harrison             Bloom                          10000 IT Support                            1700
        170 Tayler               Fox                             9600 IT Support                            1700
        171 William              Smith                           7400 IT Support                            1700
        172 Elizabeth            Bates                           7300 IT Support                            1700
        173 Sundita              Kumar                           6100 IT Support                            1700
        174 Ellen                Abel                           11000 IT Support                            1700
        175 Alyssa               Hutton                          8800 IT Support                            1700
        176 Jonathon             Taylor                          8600 IT Support                            1700
        177 Jack                 Livingston                      8400 IT Support                            1700
        178 Kimberely            Grant                           7000 IT Support                            1700
        179 Charles              Johnson                         6200 IT Support                            1700
        180 Winston              Taylor                          3200 IT Support                            1700
        181 Jean                 Fleaur                          3100 IT Support                            1700
        182 Martha               Sullivan                        2500 IT Support                            1700
        183 Girard               Geoni                           2800 IT Support                            1700
        184 Nandita              Sarchand                        4200 IT Support                            1700
        185 Alexis               Bull                            4100 IT Support                            1700
        186 Julia                Dellinger                       3400 IT Support                            1700
        187 Anthony              Cabrio                          3000 IT Support                            1700
        188 Kelly                Chung                           3800 IT Support                            1700
        189 Jennifer             Dilly                           3600 IT Support                            1700
        190 Timothy              Gates                           2900 IT Support                            1700
        191 Randall              Perkins                         2500 IT Support                            1700
        192 Sarah                Bell                            4000 IT Support                            1700
        193 Britney              Everett                         3900 IT Support                            1700
        194 Samuel               McCain                          3200 IT Support                            1700
        195 Vance                Jones                           2800 IT Support                            1700
        196 Alana                Walsh                           3100 IT Support                            1700
        197 Kevin                Feeney                          3000 IT Support                            1700
        198 Donald               OConnell                        2600 IT Support                            1700
        199 Douglas              Grant                           2600 IT Support                            1700
        200 Jennifer             Whalen                          4400 IT Support                            1700
        201 Michael              Hartstein                      13000 IT Support                            1700
        202 Pat                  Fay                             6000 IT Support                            1700
        203 Susan                Mavris                          6500 IT Support                            1700
        204 Hermann              Baer                           10000 IT Support                            1700
        205 Shelley              Higgins                        12008 IT Support                            1700
        206 William              Gietz                           8300 IT Support                            1700
        100 Steven               King                           24000 NOC                                   1700
        101 Neena                Kochhar                        17000 NOC                                   1700
        102 Lex                  De Haan                        17000 NOC                                   1700
        103 Alexander            Hunold                          9000 NOC                                   1700
        104 Bruce                Ernst                           6000 NOC                                   1700
        105 David                Austin                          4800 NOC                                   1700
        106 Valli                Pataballa                       4800 NOC                                   1700
        107 Diana                Lorentz                         4200 NOC                                   1700
        108 Nancy                Greenberg                      12008 NOC                                   1700
        109 Daniel               Faviet                          9000 NOC                                   1700
        110 John                 Chen                            8200 NOC                                   1700
        111 Ismael               Sciarra                         7700 NOC                                   1700
        112 Jose Manuel          Urman                           7800 NOC                                   1700
        113 Luis                 Popp                            6900 NOC                                   1700
        114 Den                  Raphaely                       11000 NOC                                   1700
        115 Alexander            Khoo                            3100 NOC                                   1700
        116 Shelli               Baida                           2900 NOC                                   1700
        117 Sigal                Tobias                          2800 NOC                                   1700
        118 Guy                  Himuro                          2600 NOC                                   1700
        119 Karen                Colmenares                      2500 NOC                                   1700
        120 Matthew              Weiss                           8000 NOC                                   1700
        121 Adam                 Fripp                           8200 NOC                                   1700
        122 Payam                Kaufling                        7900 NOC                                   1700
        123 Shanta               Vollman                         6500 NOC                                   1700
        124 Kevin                Mourgos                         5800 NOC                                   1700
        125 Julia                Nayer                           3200 NOC                                   1700
        126 Irene                Mikkilineni                     2700 NOC                                   1700
        127 James                Landry                          2400 NOC                                   1700
        128 Steven               Markle                          2200 NOC                                   1700
        129 Laura                Bissot                          3300 NOC                                   1700
        130 Mozhe                Atkinson                        2800 NOC                                   1700
        131 James                Marlow                          2500 NOC                                   1700
        132 TJ                   Olson                           2100 NOC                                   1700
        133 Jason                Mallin                          3300 NOC                                   1700
        134 Michael              Rogers                          2900 NOC                                   1700
        135 Ki                   Gee                             2400 NOC                                   1700
        136 Hazel                Philtanker                      2200 NOC                                   1700
        137 Renske               Ladwig                          3600 NOC                                   1700
        138 Stephen              Stiles                          3200 NOC                                   1700
        139 John                 Seo                             2700 NOC                                   1700
        140 Joshua               Patel                           2500 NOC                                   1700
        141 Trenna               Rajs                            3500 NOC                                   1700
        142 Curtis               Davies                          3100 NOC                                   1700
        143 Randall              Matos                           2600 NOC                                   1700
        144 Peter                Vargas                          2500 NOC                                   1700
        145 John                 Russell                        14000 NOC                                   1700
        146 Karen                Partners                       13500 NOC                                   1700
        147 Alberto              Errazuriz                      12000 NOC                                   1700
        148 Gerald               Cambrault                      11000 NOC                                   1700
        149 Eleni                Zlotkey                        10500 NOC                                   1700
        150 Peter                Tucker                         10000 NOC                                   1700
        151 David                Bernstein                       9500 NOC                                   1700
        152 Peter                Hall                            9000 NOC                                   1700
        153 Christopher          Olsen                           8000 NOC                                   1700
        154 Nanette              Cambrault                       7500 NOC                                   1700
        155 Oliver               Tuvault                         7000 NOC                                   1700
        156 Janette              King                           10000 NOC                                   1700
        157 Patrick              Sully                           9500 NOC                                   1700
        158 Allan                McEwen                          9000 NOC                                   1700
        159 Lindsey              Smith                           8000 NOC                                   1700
        160 Louise               Doran                           7500 NOC                                   1700
        161 Sarath               Sewall                          7000 NOC                                   1700
        162 Clara                Vishney                        10500 NOC                                   1700
        163 Danielle             Greene                          9500 NOC                                   1700
        164 Mattea               Marvins                         7200 NOC                                   1700
        165 David                Lee                             6800 NOC                                   1700
        166 Sundar               Ande                            6400 NOC                                   1700
        167 Amit                 Banda                           6200 NOC                                   1700
        168 Lisa                 Ozer                           11500 NOC                                   1700
        169 Harrison             Bloom                          10000 NOC                                   1700
        170 Tayler               Fox                             9600 NOC                                   1700
        171 William              Smith                           7400 NOC                                   1700
        172 Elizabeth            Bates                           7300 NOC                                   1700
        173 Sundita              Kumar                           6100 NOC                                   1700
        174 Ellen                Abel                           11000 NOC                                   1700
        175 Alyssa               Hutton                          8800 NOC                                   1700
        176 Jonathon             Taylor                          8600 NOC                                   1700
        177 Jack                 Livingston                      8400 NOC                                   1700
        178 Kimberely            Grant                           7000 NOC                                   1700
        179 Charles              Johnson                         6200 NOC                                   1700
        180 Winston              Taylor                          3200 NOC                                   1700
        181 Jean                 Fleaur                          3100 NOC                                   1700
        182 Martha               Sullivan                        2500 NOC                                   1700
        183 Girard               Geoni                           2800 NOC                                   1700
        184 Nandita              Sarchand                        4200 NOC                                   1700
        185 Alexis               Bull                            4100 NOC                                   1700
        186 Julia                Dellinger                       3400 NOC                                   1700
        187 Anthony              Cabrio                          3000 NOC                                   1700
        188 Kelly                Chung                           3800 NOC                                   1700
        189 Jennifer             Dilly                           3600 NOC                                   1700
        190 Timothy              Gates                           2900 NOC                                   1700
        191 Randall              Perkins                         2500 NOC                                   1700
        192 Sarah                Bell                            4000 NOC                                   1700
        193 Britney              Everett                         3900 NOC                                   1700
        194 Samuel               McCain                          3200 NOC                                   1700
        195 Vance                Jones                           2800 NOC                                   1700
        196 Alana                Walsh                           3100 NOC                                   1700
        197 Kevin                Feeney                          3000 NOC                                   1700
        198 Donald               OConnell                        2600 NOC                                   1700
        199 Douglas              Grant                           2600 NOC                                   1700
        200 Jennifer             Whalen                          4400 NOC                                   1700
        201 Michael              Hartstein                      13000 NOC                                   1700
        202 Pat                  Fay                             6000 NOC                                   1700
        203 Susan                Mavris                          6500 NOC                                   1700
        204 Hermann              Baer                           10000 NOC                                   1700
        205 Shelley              Higgins                        12008 NOC                                   1700
        206 William              Gietz                           8300 NOC                                   1700
        100 Steven               King                           24000 IT Helpdesk                           1700
        101 Neena                Kochhar                        17000 IT Helpdesk                           1700
        102 Lex                  De Haan                        17000 IT Helpdesk                           1700
        103 Alexander            Hunold                          9000 IT Helpdesk                           1700
        104 Bruce                Ernst                           6000 IT Helpdesk                           1700
        105 David                Austin                          4800 IT Helpdesk                           1700
        106 Valli                Pataballa                       4800 IT Helpdesk                           1700
        107 Diana                Lorentz                         4200 IT Helpdesk                           1700
        108 Nancy                Greenberg                      12008 IT Helpdesk                           1700
        109 Daniel               Faviet                          9000 IT Helpdesk                           1700
        110 John                 Chen                            8200 IT Helpdesk                           1700
        111 Ismael               Sciarra                         7700 IT Helpdesk                           1700
        112 Jose Manuel          Urman                           7800 IT Helpdesk                           1700
        113 Luis                 Popp                            6900 IT Helpdesk                           1700
        114 Den                  Raphaely                       11000 IT Helpdesk                           1700
        115 Alexander            Khoo                            3100 IT Helpdesk                           1700
        116 Shelli               Baida                           2900 IT Helpdesk                           1700
        117 Sigal                Tobias                          2800 IT Helpdesk                           1700
        118 Guy                  Himuro                          2600 IT Helpdesk                           1700
        119 Karen                Colmenares                      2500 IT Helpdesk                           1700
        120 Matthew              Weiss                           8000 IT Helpdesk                           1700
        121 Adam                 Fripp                           8200 IT Helpdesk                           1700

EMPLOYEE_ID FIRST_NAME           LAST_NAME                     SALARY DEPARTMENT_NAME                LOCATION_ID
----------- -------------------- ------------------------- ---------- ------------------------------ -----------
        122 Payam                Kaufling                        7900 IT Helpdesk                           1700
        123 Shanta               Vollman                         6500 IT Helpdesk                           1700
        124 Kevin                Mourgos                         5800 IT Helpdesk                           1700
        125 Julia                Nayer                           3200 IT Helpdesk                           1700
        126 Irene                Mikkilineni                     2700 IT Helpdesk                           1700
        127 James                Landry                          2400 IT Helpdesk                           1700
        128 Steven               Markle                          2200 IT Helpdesk                           1700
        129 Laura                Bissot                          3300 IT Helpdesk                           1700
        130 Mozhe                Atkinson                        2800 IT Helpdesk                           1700
        131 James                Marlow                          2500 IT Helpdesk                           1700
        132 TJ                   Olson                           2100 IT Helpdesk                           1700
        133 Jason                Mallin                          3300 IT Helpdesk                           1700
        134 Michael              Rogers                          2900 IT Helpdesk                           1700
        135 Ki                   Gee                             2400 IT Helpdesk                           1700
        136 Hazel                Philtanker                      2200 IT Helpdesk                           1700
        137 Renske               Ladwig                          3600 IT Helpdesk                           1700
        138 Stephen              Stiles                          3200 IT Helpdesk                           1700
        139 John                 Seo                             2700 IT Helpdesk                           1700
        140 Joshua               Patel                           2500 IT Helpdesk                           1700
        141 Trenna               Rajs                            3500 IT Helpdesk                           1700
        142 Curtis               Davies                          3100 IT Helpdesk                           1700
        143 Randall              Matos                           2600 IT Helpdesk                           1700
        144 Peter                Vargas                          2500 IT Helpdesk                           1700
        145 John                 Russell                        14000 IT Helpdesk                           1700
        146 Karen                Partners                       13500 IT Helpdesk                           1700
        147 Alberto              Errazuriz                      12000 IT Helpdesk                           1700
        148 Gerald               Cambrault                      11000 IT Helpdesk                           1700
        149 Eleni                Zlotkey                        10500 IT Helpdesk                           1700
        150 Peter                Tucker                         10000 IT Helpdesk                           1700
        151 David                Bernstein                       9500 IT Helpdesk                           1700
        152 Peter                Hall                            9000 IT Helpdesk                           1700
        153 Christopher          Olsen                           8000 IT Helpdesk                           1700
        154 Nanette              Cambrault                       7500 IT Helpdesk                           1700
        155 Oliver               Tuvault                         7000 IT Helpdesk                           1700
        156 Janette              King                           10000 IT Helpdesk                           1700
        157 Patrick              Sully                           9500 IT Helpdesk                           1700
        158 Allan                McEwen                          9000 IT Helpdesk                           1700
        159 Lindsey              Smith                           8000 IT Helpdesk                           1700
        160 Louise               Doran                           7500 IT Helpdesk                           1700
        161 Sarath               Sewall                          7000 IT Helpdesk                           1700
        162 Clara                Vishney                        10500 IT Helpdesk                           1700
        163 Danielle             Greene                          9500 IT Helpdesk                           1700
        164 Mattea               Marvins                         7200 IT Helpdesk                           1700
        165 David                Lee                             6800 IT Helpdesk                           1700
        166 Sundar               Ande                            6400 IT Helpdesk                           1700
        167 Amit                 Banda                           6200 IT Helpdesk                           1700
        168 Lisa                 Ozer                           11500 IT Helpdesk                           1700
        169 Harrison             Bloom                          10000 IT Helpdesk                           1700
        170 Tayler               Fox                             9600 IT Helpdesk                           1700
        171 William              Smith                           7400 IT Helpdesk                           1700
        172 Elizabeth            Bates                           7300 IT Helpdesk                           1700
        173 Sundita              Kumar                           6100 IT Helpdesk                           1700
        174 Ellen                Abel                           11000 IT Helpdesk                           1700
        175 Alyssa               Hutton                          8800 IT Helpdesk                           1700
        176 Jonathon             Taylor                          8600 IT Helpdesk                           1700
        177 Jack                 Livingston                      8400 IT Helpdesk                           1700
        178 Kimberely            Grant                           7000 IT Helpdesk                           1700
        179 Charles              Johnson                         6200 IT Helpdesk                           1700
        180 Winston              Taylor                          3200 IT Helpdesk                           1700
        181 Jean                 Fleaur                          3100 IT Helpdesk                           1700
        182 Martha               Sullivan                        2500 IT Helpdesk                           1700
        183 Girard               Geoni                           2800 IT Helpdesk                           1700
        184 Nandita              Sarchand                        4200 IT Helpdesk                           1700
        185 Alexis               Bull                            4100 IT Helpdesk                           1700
        186 Julia                Dellinger                       3400 IT Helpdesk                           1700
        187 Anthony              Cabrio                          3000 IT Helpdesk                           1700
        188 Kelly                Chung                           3800 IT Helpdesk                           1700
        189 Jennifer             Dilly                           3600 IT Helpdesk                           1700
        190 Timothy              Gates                           2900 IT Helpdesk                           1700
        191 Randall              Perkins                         2500 IT Helpdesk                           1700
        192 Sarah                Bell                            4000 IT Helpdesk                           1700
        193 Britney              Everett                         3900 IT Helpdesk                           1700
        194 Samuel               McCain                          3200 IT Helpdesk                           1700
        195 Vance                Jones                           2800 IT Helpdesk                           1700
        196 Alana                Walsh                           3100 IT Helpdesk                           1700
        197 Kevin                Feeney                          3000 IT Helpdesk                           1700
        198 Donald               OConnell                        2600 IT Helpdesk                           1700
        199 Douglas              Grant                           2600 IT Helpdesk                           1700
        200 Jennifer             Whalen                          4400 IT Helpdesk                           1700
        201 Michael              Hartstein                      13000 IT Helpdesk                           1700
        202 Pat                  Fay                             6000 IT Helpdesk                           1700
        203 Susan                Mavris                          6500 IT Helpdesk                           1700
        204 Hermann              Baer                           10000 IT Helpdesk                           1700
        205 Shelley              Higgins                        12008 IT Helpdesk                           1700
        206 William              Gietz                           8300 IT Helpdesk                           1700
        100 Steven               King                           24000 Government Sales                      1700
        101 Neena                Kochhar                        17000 Government Sales                      1700
        102 Lex                  De Haan                        17000 Government Sales                      1700
        103 Alexander            Hunold                          9000 Government Sales                      1700
        104 Bruce                Ernst                           6000 Government Sales                      1700
        105 David                Austin                          4800 Government Sales                      1700
        106 Valli                Pataballa                       4800 Government Sales                      1700
        107 Diana                Lorentz                         4200 Government Sales                      1700
        108 Nancy                Greenberg                      12008 Government Sales                      1700
        109 Daniel               Faviet                          9000 Government Sales                      1700
        110 John                 Chen                            8200 Government Sales                      1700
        111 Ismael               Sciarra                         7700 Government Sales                      1700
        112 Jose Manuel          Urman                           7800 Government Sales                      1700
        113 Luis                 Popp                            6900 Government Sales                      1700
        114 Den                  Raphaely                       11000 Government Sales                      1700
        115 Alexander            Khoo                            3100 Government Sales                      1700
        116 Shelli               Baida                           2900 Government Sales                      1700
        117 Sigal                Tobias                          2800 Government Sales                      1700
        118 Guy                  Himuro                          2600 Government Sales                      1700
        119 Karen                Colmenares                      2500 Government Sales                      1700
        120 Matthew              Weiss                           8000 Government Sales                      1700
        121 Adam                 Fripp                           8200 Government Sales                      1700
        122 Payam                Kaufling                        7900 Government Sales                      1700
        123 Shanta               Vollman                         6500 Government Sales                      1700
        124 Kevin                Mourgos                         5800 Government Sales                      1700
        125 Julia                Nayer                           3200 Government Sales                      1700
        126 Irene                Mikkilineni                     2700 Government Sales                      1700
        127 James                Landry                          2400 Government Sales                      1700
        128 Steven               Markle                          2200 Government Sales                      1700
        129 Laura                Bissot                          3300 Government Sales                      1700
        130 Mozhe                Atkinson                        2800 Government Sales                      1700
        131 James                Marlow                          2500 Government Sales                      1700
        132 TJ                   Olson                           2100 Government Sales                      1700
        133 Jason                Mallin                          3300 Government Sales                      1700
        134 Michael              Rogers                          2900 Government Sales                      1700
        135 Ki                   Gee                             2400 Government Sales                      1700
        136 Hazel                Philtanker                      2200 Government Sales                      1700
        137 Renske               Ladwig                          3600 Government Sales                      1700
        138 Stephen              Stiles                          3200 Government Sales                      1700
        139 John                 Seo                             2700 Government Sales                      1700
        140 Joshua               Patel                           2500 Government Sales                      1700
        141 Trenna               Rajs                            3500 Government Sales                      1700
        142 Curtis               Davies                          3100 Government Sales                      1700
        143 Randall              Matos                           2600 Government Sales                      1700
        144 Peter                Vargas                          2500 Government Sales                      1700
        145 John                 Russell                        14000 Government Sales                      1700
        146 Karen                Partners                       13500 Government Sales                      1700
        147 Alberto              Errazuriz                      12000 Government Sales                      1700
        148 Gerald               Cambrault                      11000 Government Sales                      1700
        149 Eleni                Zlotkey                        10500 Government Sales                      1700
        150 Peter                Tucker                         10000 Government Sales                      1700
        151 David                Bernstein                       9500 Government Sales                      1700
        152 Peter                Hall                            9000 Government Sales                      1700
        153 Christopher          Olsen                           8000 Government Sales                      1700
        154 Nanette              Cambrault                       7500 Government Sales                      1700
        155 Oliver               Tuvault                         7000 Government Sales                      1700
        156 Janette              King                           10000 Government Sales                      1700
        157 Patrick              Sully                           9500 Government Sales                      1700
        158 Allan                McEwen                          9000 Government Sales                      1700
        159 Lindsey              Smith                           8000 Government Sales                      1700
        160 Louise               Doran                           7500 Government Sales                      1700
        161 Sarath               Sewall                          7000 Government Sales                      1700
        162 Clara                Vishney                        10500 Government Sales                      1700
        163 Danielle             Greene                          9500 Government Sales                      1700
        164 Mattea               Marvins                         7200 Government Sales                      1700
        165 David                Lee                             6800 Government Sales                      1700
        166 Sundar               Ande                            6400 Government Sales                      1700
        167 Amit                 Banda                           6200 Government Sales                      1700
        168 Lisa                 Ozer                           11500 Government Sales                      1700
        169 Harrison             Bloom                          10000 Government Sales                      1700
        170 Tayler               Fox                             9600 Government Sales                      1700
        171 William              Smith                           7400 Government Sales                      1700
        172 Elizabeth            Bates                           7300 Government Sales                      1700
        173 Sundita              Kumar                           6100 Government Sales                      1700
        174 Ellen                Abel                           11000 Government Sales                      1700
        175 Alyssa               Hutton                          8800 Government Sales                      1700
        176 Jonathon             Taylor                          8600 Government Sales                      1700
        177 Jack                 Livingston                      8400 Government Sales                      1700
        178 Kimberely            Grant                           7000 Government Sales                      1700
        179 Charles              Johnson                         6200 Government Sales                      1700
        180 Winston              Taylor                          3200 Government Sales                      1700
        181 Jean                 Fleaur                          3100 Government Sales                      1700
        182 Martha               Sullivan                        2500 Government Sales                      1700
        183 Girard               Geoni                           2800 Government Sales                      1700
        184 Nandita              Sarchand                        4200 Government Sales                      1700
        185 Alexis               Bull                            4100 Government Sales                      1700
        186 Julia                Dellinger                       3400 Government Sales                      1700
        187 Anthony              Cabrio                          3000 Government Sales                      1700
        188 Kelly                Chung                           3800 Government Sales                      1700
        189 Jennifer             Dilly                           3600 Government Sales                      1700
        190 Timothy              Gates                           2900 Government Sales                      1700
        191 Randall              Perkins                         2500 Government Sales                      1700
        192 Sarah                Bell                            4000 Government Sales                      1700
        193 Britney              Everett                         3900 Government Sales                      1700
        194 Samuel               McCain                          3200 Government Sales                      1700
        195 Vance                Jones                           2800 Government Sales                      1700
        196 Alana                Walsh                           3100 Government Sales                      1700
        197 Kevin                Feeney                          3000 Government Sales                      1700
        198 Donald               OConnell                        2600 Government Sales                      1700
        199 Douglas              Grant                           2600 Government Sales                      1700
        200 Jennifer             Whalen                          4400 Government Sales                      1700
        201 Michael              Hartstein                      13000 Government Sales                      1700
        202 Pat                  Fay                             6000 Government Sales                      1700
        203 Susan                Mavris                          6500 Government Sales                      1700
        204 Hermann              Baer                           10000 Government Sales                      1700
        205 Shelley              Higgins                        12008 Government Sales                      1700
        206 William              Gietz                           8300 Government Sales                      1700
        100 Steven               King                           24000 Retail Sales                          1700
        101 Neena                Kochhar                        17000 Retail Sales                          1700
        102 Lex                  De Haan                        17000 Retail Sales                          1700
        103 Alexander            Hunold                          9000 Retail Sales                          1700
        104 Bruce                Ernst                           6000 Retail Sales                          1700
        105 David                Austin                          4800 Retail Sales                          1700
        106 Valli                Pataballa                       4800 Retail Sales                          1700
        107 Diana                Lorentz                         4200 Retail Sales                          1700
        108 Nancy                Greenberg                      12008 Retail Sales                          1700
        109 Daniel               Faviet                          9000 Retail Sales                          1700
        110 John                 Chen                            8200 Retail Sales                          1700
        111 Ismael               Sciarra                         7700 Retail Sales                          1700
        112 Jose Manuel          Urman                           7800 Retail Sales                          1700
        113 Luis                 Popp                            6900 Retail Sales                          1700
        114 Den                  Raphaely                       11000 Retail Sales                          1700
        115 Alexander            Khoo                            3100 Retail Sales                          1700
        116 Shelli               Baida                           2900 Retail Sales                          1700
        117 Sigal                Tobias                          2800 Retail Sales                          1700
        118 Guy                  Himuro                          2600 Retail Sales                          1700
        119 Karen                Colmenares                      2500 Retail Sales                          1700
        120 Matthew              Weiss                           8000 Retail Sales                          1700
        121 Adam                 Fripp                           8200 Retail Sales                          1700
        122 Payam                Kaufling                        7900 Retail Sales                          1700
        123 Shanta               Vollman                         6500 Retail Sales                          1700
        124 Kevin                Mourgos                         5800 Retail Sales                          1700
        125 Julia                Nayer                           3200 Retail Sales                          1700
        126 Irene                Mikkilineni                     2700 Retail Sales                          1700
        127 James                Landry                          2400 Retail Sales                          1700
        128 Steven               Markle                          2200 Retail Sales                          1700
        129 Laura                Bissot                          3300 Retail Sales                          1700
        130 Mozhe                Atkinson                        2800 Retail Sales                          1700
        131 James                Marlow                          2500 Retail Sales                          1700
        132 TJ                   Olson                           2100 Retail Sales                          1700
        133 Jason                Mallin                          3300 Retail Sales                          1700
        134 Michael              Rogers                          2900 Retail Sales                          1700
        135 Ki                   Gee                             2400 Retail Sales                          1700
        136 Hazel                Philtanker                      2200 Retail Sales                          1700
        137 Renske               Ladwig                          3600 Retail Sales                          1700
        138 Stephen              Stiles                          3200 Retail Sales                          1700
        139 John                 Seo                             2700 Retail Sales                          1700
        140 Joshua               Patel                           2500 Retail Sales                          1700
        141 Trenna               Rajs                            3500 Retail Sales                          1700
        142 Curtis               Davies                          3100 Retail Sales                          1700
        143 Randall              Matos                           2600 Retail Sales                          1700
        144 Peter                Vargas                          2500 Retail Sales                          1700
        145 John                 Russell                        14000 Retail Sales                          1700
        146 Karen                Partners                       13500 Retail Sales                          1700
        147 Alberto              Errazuriz                      12000 Retail Sales                          1700
        148 Gerald               Cambrault                      11000 Retail Sales                          1700
        149 Eleni                Zlotkey                        10500 Retail Sales                          1700
        150 Peter                Tucker                         10000 Retail Sales                          1700
        151 David                Bernstein                       9500 Retail Sales                          1700
        152 Peter                Hall                            9000 Retail Sales                          1700
        153 Christopher          Olsen                           8000 Retail Sales                          1700
        154 Nanette              Cambrault                       7500 Retail Sales                          1700
        155 Oliver               Tuvault                         7000 Retail Sales                          1700
        156 Janette              King                           10000 Retail Sales                          1700
        157 Patrick              Sully                           9500 Retail Sales                          1700
        158 Allan                McEwen                          9000 Retail Sales                          1700
        159 Lindsey              Smith                           8000 Retail Sales                          1700
        160 Louise               Doran                           7500 Retail Sales                          1700
        161 Sarath               Sewall                          7000 Retail Sales                          1700
        162 Clara                Vishney                        10500 Retail Sales                          1700
        163 Danielle             Greene                          9500 Retail Sales                          1700
        164 Mattea               Marvins                         7200 Retail Sales                          1700
        165 David                Lee                             6800 Retail Sales                          1700
        166 Sundar               Ande                            6400 Retail Sales                          1700
        167 Amit                 Banda                           6200 Retail Sales                          1700
        168 Lisa                 Ozer                           11500 Retail Sales                          1700
        169 Harrison             Bloom                          10000 Retail Sales                          1700
        170 Tayler               Fox                             9600 Retail Sales                          1700
        171 William              Smith                           7400 Retail Sales                          1700
        172 Elizabeth            Bates                           7300 Retail Sales                          1700
        173 Sundita              Kumar                           6100 Retail Sales                          1700
        174 Ellen                Abel                           11000 Retail Sales                          1700
        175 Alyssa               Hutton                          8800 Retail Sales                          1700
        176 Jonathon             Taylor                          8600 Retail Sales                          1700
        177 Jack                 Livingston                      8400 Retail Sales                          1700
        178 Kimberely            Grant                           7000 Retail Sales                          1700
        179 Charles              Johnson                         6200 Retail Sales                          1700
        180 Winston              Taylor                          3200 Retail Sales                          1700
        181 Jean                 Fleaur                          3100 Retail Sales                          1700
        182 Martha               Sullivan                        2500 Retail Sales                          1700
        183 Girard               Geoni                           2800 Retail Sales                          1700
        184 Nandita              Sarchand                        4200 Retail Sales                          1700
        185 Alexis               Bull                            4100 Retail Sales                          1700
        186 Julia                Dellinger                       3400 Retail Sales                          1700
        187 Anthony              Cabrio                          3000 Retail Sales                          1700
        188 Kelly                Chung                           3800 Retail Sales                          1700
        189 Jennifer             Dilly                           3600 Retail Sales                          1700
        190 Timothy              Gates                           2900 Retail Sales                          1700
        191 Randall              Perkins                         2500 Retail Sales                          1700
        192 Sarah                Bell                            4000 Retail Sales                          1700
        193 Britney              Everett                         3900 Retail Sales                          1700
        194 Samuel               McCain                          3200 Retail Sales                          1700
        195 Vance                Jones                           2800 Retail Sales                          1700
        196 Alana                Walsh                           3100 Retail Sales                          1700
        197 Kevin                Feeney                          3000 Retail Sales                          1700
        198 Donald               OConnell                        2600 Retail Sales                          1700
        199 Douglas              Grant                           2600 Retail Sales                          1700
        200 Jennifer             Whalen                          4400 Retail Sales                          1700
        201 Michael              Hartstein                      13000 Retail Sales                          1700
        202 Pat                  Fay                             6000 Retail Sales                          1700
        203 Susan                Mavris                          6500 Retail Sales                          1700
        204 Hermann              Baer                           10000 Retail Sales                          1700

EMPLOYEE_ID FIRST_NAME           LAST_NAME                     SALARY DEPARTMENT_NAME                LOCATION_ID
----------- -------------------- ------------------------- ---------- ------------------------------ -----------
        205 Shelley              Higgins                        12008 Retail Sales                          1700
        206 William              Gietz                           8300 Retail Sales                          1700
        100 Steven               King                           24000 Recruiting                            1700
        101 Neena                Kochhar                        17000 Recruiting                            1700
        102 Lex                  De Haan                        17000 Recruiting                            1700
        103 Alexander            Hunold                          9000 Recruiting                            1700
        104 Bruce                Ernst                           6000 Recruiting                            1700
        105 David                Austin                          4800 Recruiting                            1700
        106 Valli                Pataballa                       4800 Recruiting                            1700
        107 Diana                Lorentz                         4200 Recruiting                            1700
        108 Nancy                Greenberg                      12008 Recruiting                            1700
        109 Daniel               Faviet                          9000 Recruiting                            1700
        110 John                 Chen                            8200 Recruiting                            1700
        111 Ismael               Sciarra                         7700 Recruiting                            1700
        112 Jose Manuel          Urman                           7800 Recruiting                            1700
        113 Luis                 Popp                            6900 Recruiting                            1700
        114 Den                  Raphaely                       11000 Recruiting                            1700
        115 Alexander            Khoo                            3100 Recruiting                            1700
        116 Shelli               Baida                           2900 Recruiting                            1700
        117 Sigal                Tobias                          2800 Recruiting                            1700
        118 Guy                  Himuro                          2600 Recruiting                            1700
        119 Karen                Colmenares                      2500 Recruiting                            1700
        120 Matthew              Weiss                           8000 Recruiting                            1700
        121 Adam                 Fripp                           8200 Recruiting                            1700
        122 Payam                Kaufling                        7900 Recruiting                            1700
        123 Shanta               Vollman                         6500 Recruiting                            1700
        124 Kevin                Mourgos                         5800 Recruiting                            1700
        125 Julia                Nayer                           3200 Recruiting                            1700
        126 Irene                Mikkilineni                     2700 Recruiting                            1700
        127 James                Landry                          2400 Recruiting                            1700
        128 Steven               Markle                          2200 Recruiting                            1700
        129 Laura                Bissot                          3300 Recruiting                            1700
        130 Mozhe                Atkinson                        2800 Recruiting                            1700
        131 James                Marlow                          2500 Recruiting                            1700
        132 TJ                   Olson                           2100 Recruiting                            1700
        133 Jason                Mallin                          3300 Recruiting                            1700
        134 Michael              Rogers                          2900 Recruiting                            1700
        135 Ki                   Gee                             2400 Recruiting                            1700
        136 Hazel                Philtanker                      2200 Recruiting                            1700
        137 Renske               Ladwig                          3600 Recruiting                            1700
        138 Stephen              Stiles                          3200 Recruiting                            1700
        139 John                 Seo                             2700 Recruiting                            1700
        140 Joshua               Patel                           2500 Recruiting                            1700
        141 Trenna               Rajs                            3500 Recruiting                            1700
        142 Curtis               Davies                          3100 Recruiting                            1700
        143 Randall              Matos                           2600 Recruiting                            1700
        144 Peter                Vargas                          2500 Recruiting                            1700
        145 John                 Russell                        14000 Recruiting                            1700
        146 Karen                Partners                       13500 Recruiting                            1700
        147 Alberto              Errazuriz                      12000 Recruiting                            1700
        148 Gerald               Cambrault                      11000 Recruiting                            1700
        149 Eleni                Zlotkey                        10500 Recruiting                            1700
        150 Peter                Tucker                         10000 Recruiting                            1700
        151 David                Bernstein                       9500 Recruiting                            1700
        152 Peter                Hall                            9000 Recruiting                            1700
        153 Christopher          Olsen                           8000 Recruiting                            1700
        154 Nanette              Cambrault                       7500 Recruiting                            1700
        155 Oliver               Tuvault                         7000 Recruiting                            1700
        156 Janette              King                           10000 Recruiting                            1700
        157 Patrick              Sully                           9500 Recruiting                            1700
        158 Allan                McEwen                          9000 Recruiting                            1700
        159 Lindsey              Smith                           8000 Recruiting                            1700
        160 Louise               Doran                           7500 Recruiting                            1700
        161 Sarath               Sewall                          7000 Recruiting                            1700
        162 Clara                Vishney                        10500 Recruiting                            1700
        163 Danielle             Greene                          9500 Recruiting                            1700
        164 Mattea               Marvins                         7200 Recruiting                            1700
        165 David                Lee                             6800 Recruiting                            1700
        166 Sundar               Ande                            6400 Recruiting                            1700
        167 Amit                 Banda                           6200 Recruiting                            1700
        168 Lisa                 Ozer                           11500 Recruiting                            1700
        169 Harrison             Bloom                          10000 Recruiting                            1700
        170 Tayler               Fox                             9600 Recruiting                            1700
        171 William              Smith                           7400 Recruiting                            1700
        172 Elizabeth            Bates                           7300 Recruiting                            1700
        173 Sundita              Kumar                           6100 Recruiting                            1700
        174 Ellen                Abel                           11000 Recruiting                            1700
        175 Alyssa               Hutton                          8800 Recruiting                            1700
        176 Jonathon             Taylor                          8600 Recruiting                            1700
        177 Jack                 Livingston                      8400 Recruiting                            1700
        178 Kimberely            Grant                           7000 Recruiting                            1700
        179 Charles              Johnson                         6200 Recruiting                            1700
        180 Winston              Taylor                          3200 Recruiting                            1700
        181 Jean                 Fleaur                          3100 Recruiting                            1700
        182 Martha               Sullivan                        2500 Recruiting                            1700
        183 Girard               Geoni                           2800 Recruiting                            1700
        184 Nandita              Sarchand                        4200 Recruiting                            1700
        185 Alexis               Bull                            4100 Recruiting                            1700
        186 Julia                Dellinger                       3400 Recruiting                            1700
        187 Anthony              Cabrio                          3000 Recruiting                            1700
        188 Kelly                Chung                           3800 Recruiting                            1700
        189 Jennifer             Dilly                           3600 Recruiting                            1700
        190 Timothy              Gates                           2900 Recruiting                            1700
        191 Randall              Perkins                         2500 Recruiting                            1700
        192 Sarah                Bell                            4000 Recruiting                            1700
        193 Britney              Everett                         3900 Recruiting                            1700
        194 Samuel               McCain                          3200 Recruiting                            1700
        195 Vance                Jones                           2800 Recruiting                            1700
        196 Alana                Walsh                           3100 Recruiting                            1700
        197 Kevin                Feeney                          3000 Recruiting                            1700
        198 Donald               OConnell                        2600 Recruiting                            1700
        199 Douglas              Grant                           2600 Recruiting                            1700
        200 Jennifer             Whalen                          4400 Recruiting                            1700
        201 Michael              Hartstein                      13000 Recruiting                            1700
        202 Pat                  Fay                             6000 Recruiting                            1700
        203 Susan                Mavris                          6500 Recruiting                            1700
        204 Hermann              Baer                           10000 Recruiting                            1700
        205 Shelley              Higgins                        12008 Recruiting                            1700
        206 William              Gietz                           8300 Recruiting                            1700
        100 Steven               King                           24000 Payroll                               1700
        101 Neena                Kochhar                        17000 Payroll                               1700
        102 Lex                  De Haan                        17000 Payroll                               1700
        103 Alexander            Hunold                          9000 Payroll                               1700
        104 Bruce                Ernst                           6000 Payroll                               1700
        105 David                Austin                          4800 Payroll                               1700
        106 Valli                Pataballa                       4800 Payroll                               1700
        107 Diana                Lorentz                         4200 Payroll                               1700
        108 Nancy                Greenberg                      12008 Payroll                               1700
        109 Daniel               Faviet                          9000 Payroll                               1700
        110 John                 Chen                            8200 Payroll                               1700
        111 Ismael               Sciarra                         7700 Payroll                               1700
        112 Jose Manuel          Urman                           7800 Payroll                               1700
        113 Luis                 Popp                            6900 Payroll                               1700
        114 Den                  Raphaely                       11000 Payroll                               1700
        115 Alexander            Khoo                            3100 Payroll                               1700
        116 Shelli               Baida                           2900 Payroll                               1700
        117 Sigal                Tobias                          2800 Payroll                               1700
        118 Guy                  Himuro                          2600 Payroll                               1700
        119 Karen                Colmenares                      2500 Payroll                               1700
        120 Matthew              Weiss                           8000 Payroll                               1700
        121 Adam                 Fripp                           8200 Payroll                               1700
        122 Payam                Kaufling                        7900 Payroll                               1700
        123 Shanta               Vollman                         6500 Payroll                               1700
        124 Kevin                Mourgos                         5800 Payroll                               1700
        125 Julia                Nayer                           3200 Payroll                               1700
        126 Irene                Mikkilineni                     2700 Payroll                               1700
        127 James                Landry                          2400 Payroll                               1700
        128 Steven               Markle                          2200 Payroll                               1700
        129 Laura                Bissot                          3300 Payroll                               1700
        130 Mozhe                Atkinson                        2800 Payroll                               1700
        131 James                Marlow                          2500 Payroll                               1700
        132 TJ                   Olson                           2100 Payroll                               1700
        133 Jason                Mallin                          3300 Payroll                               1700
        134 Michael              Rogers                          2900 Payroll                               1700
        135 Ki                   Gee                             2400 Payroll                               1700
        136 Hazel                Philtanker                      2200 Payroll                               1700
        137 Renske               Ladwig                          3600 Payroll                               1700
        138 Stephen              Stiles                          3200 Payroll                               1700
        139 John                 Seo                             2700 Payroll                               1700
        140 Joshua               Patel                           2500 Payroll                               1700
        141 Trenna               Rajs                            3500 Payroll                               1700
        142 Curtis               Davies                          3100 Payroll                               1700
        143 Randall              Matos                           2600 Payroll                               1700
        144 Peter                Vargas                          2500 Payroll                               1700
        145 John                 Russell                        14000 Payroll                               1700
        146 Karen                Partners                       13500 Payroll                               1700
        147 Alberto              Errazuriz                      12000 Payroll                               1700
        148 Gerald               Cambrault                      11000 Payroll                               1700
        149 Eleni                Zlotkey                        10500 Payroll                               1700
        150 Peter                Tucker                         10000 Payroll                               1700
        151 David                Bernstein                       9500 Payroll                               1700
        152 Peter                Hall                            9000 Payroll                               1700
        153 Christopher          Olsen                           8000 Payroll                               1700
        154 Nanette              Cambrault                       7500 Payroll                               1700
        155 Oliver               Tuvault                         7000 Payroll                               1700
        156 Janette              King                           10000 Payroll                               1700
        157 Patrick              Sully                           9500 Payroll                               1700
        158 Allan                McEwen                          9000 Payroll                               1700
        159 Lindsey              Smith                           8000 Payroll                               1700
        160 Louise               Doran                           7500 Payroll                               1700
        161 Sarath               Sewall                          7000 Payroll                               1700
        162 Clara                Vishney                        10500 Payroll                               1700
        163 Danielle             Greene                          9500 Payroll                               1700
        164 Mattea               Marvins                         7200 Payroll                               1700
        165 David                Lee                             6800 Payroll                               1700
        166 Sundar               Ande                            6400 Payroll                               1700
        167 Amit                 Banda                           6200 Payroll                               1700
        168 Lisa                 Ozer                           11500 Payroll                               1700
        169 Harrison             Bloom                          10000 Payroll                               1700
        170 Tayler               Fox                             9600 Payroll                               1700
        171 William              Smith                           7400 Payroll                               1700
        172 Elizabeth            Bates                           7300 Payroll                               1700
        173 Sundita              Kumar                           6100 Payroll                               1700
        174 Ellen                Abel                           11000 Payroll                               1700
        175 Alyssa               Hutton                          8800 Payroll                               1700
        176 Jonathon             Taylor                          8600 Payroll                               1700
        177 Jack                 Livingston                      8400 Payroll                               1700
        178 Kimberely            Grant                           7000 Payroll                               1700
        179 Charles              Johnson                         6200 Payroll                               1700
        180 Winston              Taylor                          3200 Payroll                               1700
        181 Jean                 Fleaur                          3100 Payroll                               1700
        182 Martha               Sullivan                        2500 Payroll                               1700
        183 Girard               Geoni                           2800 Payroll                               1700
        184 Nandita              Sarchand                        4200 Payroll                               1700
        185 Alexis               Bull                            4100 Payroll                               1700
        186 Julia                Dellinger                       3400 Payroll                               1700
        187 Anthony              Cabrio                          3000 Payroll                               1700
        188 Kelly                Chung                           3800 Payroll                               1700
        189 Jennifer             Dilly                           3600 Payroll                               1700
        190 Timothy              Gates                           2900 Payroll                               1700
        191 Randall              Perkins                         2500 Payroll                               1700
        192 Sarah                Bell                            4000 Payroll                               1700
        193 Britney              Everett                         3900 Payroll                               1700
        194 Samuel               McCain                          3200 Payroll                               1700
        195 Vance                Jones                           2800 Payroll                               1700
        196 Alana                Walsh                           3100 Payroll                               1700
        197 Kevin                Feeney                          3000 Payroll                               1700
        198 Donald               OConnell                        2600 Payroll                               1700
        199 Douglas              Grant                           2600 Payroll                               1700
        200 Jennifer             Whalen                          4400 Payroll                               1700
        201 Michael              Hartstein                      13000 Payroll                               1700
        202 Pat                  Fay                             6000 Payroll                               1700
        203 Susan                Mavris                          6500 Payroll                               1700
        204 Hermann              Baer                           10000 Payroll                               1700
        205 Shelley              Higgins                        12008 Payroll                               1700
        206 William              Gietz                           8300 Payroll                               1700

2889 rows selected.

SQL> select a.employee_id,a.first_name,a.last_name,a.salary,a.manager_id,b.department_name,b.location_id from
  2  employees@dblink1 a,hr.departments b where a.manager_id=b.manager_id;

EMPLOYEE_ID FIRST_NAME           LAST_NAME                     SALARY MANAGER_ID DEPARTMENT_NAME                LOCATION_                ID
----------- -------------------- ------------------------- ---------- ---------- ------------------------------ ---------                --
        101 Neena                Kochhar                        17000        100 Executive                             17                00
        102 Lex                  De Haan                        17000        100 Executive                             17                00
        104 Bruce                Ernst                           6000        103 IT                                    14                00
        105 David                Austin                          4800        103 IT                                    14                00
        106 Valli                Pataballa                       4800        103 IT                                    14                00
        107 Diana                Lorentz                         4200        103 IT                                    14                00
        109 Daniel               Faviet                          9000        108 Finance                               17                00
        110 John                 Chen                            8200        108 Finance                               17                00
        111 Ismael               Sciarra                         7700        108 Finance                               17                00
        112 Jose Manuel          Urman                           7800        108 Finance                               17                00
        113 Luis                 Popp                            6900        108 Finance                               17                00
        114 Den                  Raphaely                       11000        100 Executive                             17                00
        115 Alexander            Khoo                            3100        114 Purchasing                            17                00
        116 Shelli               Baida                           2900        114 Purchasing                            17                00
        117 Sigal                Tobias                          2800        114 Purchasing                            17                00
        118 Guy                  Himuro                          2600        114 Purchasing                            17                00
        119 Karen                Colmenares                      2500        114 Purchasing                            17                00
        120 Matthew              Weiss                           8000        100 Executive                             17                00
        121 Adam                 Fripp                           8200        100 Executive                             17                00
        122 Payam                Kaufling                        7900        100 Executive                             17                00
        123 Shanta               Vollman                         6500        100 Executive                             17                00
        124 Kevin                Mourgos                         5800        100 Executive                             17                00
        129 Laura                Bissot                          3300        121 Shipping                              15                00
        130 Mozhe                Atkinson                        2800        121 Shipping                              15                00
        131 James                Marlow                          2500        121 Shipping                              15                00
        132 TJ                   Olson                           2100        121 Shipping                              15                00
        145 John                 Russell                        14000        100 Executive                             17                00
        146 Karen                Partners                       13500        100 Executive                             17                00
        147 Alberto              Errazuriz                      12000        100 Executive                             17                00
        148 Gerald               Cambrault                      11000        100 Executive                             17                00
        149 Eleni                Zlotkey                        10500        100 Executive                             17                00
        150 Peter                Tucker                         10000        145 Sales                                 25                00
        151 David                Bernstein                       9500        145 Sales                                 25                00
        152 Peter                Hall                            9000        145 Sales                                 25                00
        153 Christopher          Olsen                           8000        145 Sales                                 25                00
        154 Nanette              Cambrault                       7500        145 Sales                                 25                00
        155 Oliver               Tuvault                         7000        145 Sales                                 25                00
        184 Nandita              Sarchand                        4200        121 Shipping                              15                00
        185 Alexis               Bull                            4100        121 Shipping                              15                00
        186 Julia                Dellinger                       3400        121 Shipping                              15                00
        187 Anthony              Cabrio                          3000        121 Shipping                              15                00
        201 Michael              Hartstein                      13000        100 Executive                             17                00
        202 Pat                  Fay                             6000        201 Marketing                             18                00
        206 William              Gietz                           8300        205 Accounting                            17                00

44 rows selected.

SQL> set lin 400
SQL> /

EMPLOYEE_ID FIRST_NAME           LAST_NAME                     SALARY MANAGER_ID DEPARTMENT_NAME                LOCATION_                ID
----------- -------------------- ------------------------- ---------- ---------- ------------------------------ ---------                --
        101 Neena                Kochhar                        17000        100 Executive                             17                00
        102 Lex                  De Haan                        17000        100 Executive                             17                00
        104 Bruce                Ernst                           6000        103 IT                                    14                00
        105 David                Austin                          4800        103 IT                                    14                00
        106 Valli                Pataballa                       4800        103 IT                                    14                00
        107 Diana                Lorentz                         4200        103 IT                                    14                00
        109 Daniel               Faviet                          9000        108 Finance                               17                00
        110 John                 Chen                            8200        108 Finance                               17                00
        111 Ismael               Sciarra                         7700        108 Finance                               17                00
        112 Jose Manuel          Urman                           7800        108 Finance                               17                00
        113 Luis                 Popp                            6900        108 Finance                               17                00
        114 Den                  Raphaely                       11000        100 Executive                             17                00
        115 Alexander            Khoo                            3100        114 Purchasing                            17                00
        116 Shelli               Baida                           2900        114 Purchasing                            17                00
        117 Sigal                Tobias                          2800        114 Purchasing                            17                00
        118 Guy                  Himuro                          2600        114 Purchasing                            17                00
        119 Karen                Colmenares                      2500        114 Purchasing                            17                00
        120 Matthew              Weiss                           8000        100 Executive                             17                00
        121 Adam                 Fripp                           8200        100 Executive                             17                00
        122 Payam                Kaufling                        7900        100 Executive                             17                00
        123 Shanta               Vollman                         6500        100 Executive                             17                00
        124 Kevin                Mourgos                         5800        100 Executive                             17                00
        129 Laura                Bissot                          3300        121 Shipping                              15                00
        130 Mozhe                Atkinson                        2800        121 Shipping                              15                00
        131 James                Marlow                          2500        121 Shipping                              15                00
        132 TJ                   Olson                           2100        121 Shipping                              15                00
        145 John                 Russell                        14000        100 Executive                             17                00
        146 Karen                Partners                       13500        100 Executive                             17                00
        147 Alberto              Errazuriz                      12000        100 Executive                             17                00
        148 Gerald               Cambrault                      11000        100 Executive                             17                00
        149 Eleni                Zlotkey                        10500        100 Executive                             17                00
        150 Peter                Tucker                         10000        145 Sales                                 25                00
        151 David                Bernstein                       9500        145 Sales                                 25                00
        152 Peter                Hall                            9000        145 Sales                                 25                00
        153 Christopher          Olsen                           8000        145 Sales                                 25                00
        154 Nanette              Cambrault                       7500        145 Sales                                 25                00
        155 Oliver               Tuvault                         7000        145 Sales                                 25                00
        184 Nandita              Sarchand                        4200        121 Shipping                              15                00
        185 Alexis               Bull                            4100        121 Shipping                              15                00
        186 Julia                Dellinger                       3400        121 Shipping                              15                00
        187 Anthony              Cabrio                          3000        121 Shipping                              15                00
        201 Michael              Hartstein                      13000        100 Executive                             17                00
        202 Pat                  Fay                             6000        201 Marketing                             18                00
        206 William              Gietz                           8300        205 Accounting                            17                00

44 rows selected.

SQL> set line 350 pages 400
SQL> /

EMPLOYEE_ID FIRST_NAME           LAST_NAME                     SALARY MANAGER_ID DEPARTMENT_NAME                LOCATION_ID
----------- -------------------- ------------------------- ---------- ---------- ------------------------------ -----------
        101 Neena                Kochhar                        17000        100 Executive                             1700
        102 Lex                  De Haan                        17000        100 Executive                             1700
        104 Bruce                Ernst                           6000        103 IT                                    1400
        105 David                Austin                          4800        103 IT                                    1400
        106 Valli                Pataballa                       4800        103 IT                                    1400
        107 Diana                Lorentz                         4200        103 IT                                    1400
        109 Daniel               Faviet                          9000        108 Finance                               1700
        110 John                 Chen                            8200        108 Finance                               1700
        111 Ismael               Sciarra                         7700        108 Finance                               1700
        112 Jose Manuel          Urman                           7800        108 Finance                               1700
        113 Luis                 Popp                            6900        108 Finance                               1700
        114 Den                  Raphaely                       11000        100 Executive                             1700
        115 Alexander            Khoo                            3100        114 Purchasing                            1700
        116 Shelli               Baida                           2900        114 Purchasing                            1700
        117 Sigal                Tobias                          2800        114 Purchasing                            1700
        118 Guy                  Himuro                          2600        114 Purchasing                            1700
        119 Karen                Colmenares                      2500        114 Purchasing                            1700
        120 Matthew              Weiss                           8000        100 Executive                             1700
        121 Adam                 Fripp                           8200        100 Executive                             1700
        122 Payam                Kaufling                        7900        100 Executive                             1700
        123 Shanta               Vollman                         6500        100 Executive                             1700
        124 Kevin                Mourgos                         5800        100 Executive                             1700
        129 Laura                Bissot                          3300        121 Shipping                              1500
        130 Mozhe                Atkinson                        2800        121 Shipping                              1500
        131 James                Marlow                          2500        121 Shipping                              1500
        132 TJ                   Olson                           2100        121 Shipping                              1500
        145 John                 Russell                        14000        100 Executive                             1700
        146 Karen                Partners                       13500        100 Executive                             1700
        147 Alberto              Errazuriz                      12000        100 Executive                             1700
        148 Gerald               Cambrault                      11000        100 Executive                             1700
        149 Eleni                Zlotkey                        10500        100 Executive                             1700
        150 Peter                Tucker                         10000        145 Sales                                 2500
        151 David                Bernstein                       9500        145 Sales                                 2500
        152 Peter                Hall                            9000        145 Sales                                 2500
        153 Christopher          Olsen                           8000        145 Sales                                 2500
        154 Nanette              Cambrault                       7500        145 Sales                                 2500
        155 Oliver               Tuvault                         7000        145 Sales                                 2500
        184 Nandita              Sarchand                        4200        121 Shipping                              1500
        185 Alexis               Bull                            4100        121 Shipping                              1500
        186 Julia                Dellinger                       3400        121 Shipping                              1500
        187 Anthony              Cabrio                          3000        121 Shipping                              1500
        201 Michael              Hartstein                      13000        100 Executive                             1700
        202 Pat                  Fay                             6000        201 Marketing                             1800
        206 William              Gietz                           8300        205 Accounting                            1700

44 rows selected.

SQL> l
  1  select a.employee_id,a.first_name,a.last_name,a.salary,a.manager_id,b.department_name,b.location_id from
  2* employees@dblink1 a,hr.departments b where a.manager_id=b.manager_id
SQL> select a.employee_id,a.first_name,a.last_name,a.salary,a.manager_id,a.department_id,b.department_name,b.location_id from
  2   employees@dblink1 a,hr.departments b where a.department_id=b.department_id;

EMPLOYEE_ID FIRST_NAME           LAST_NAME                     SALARY MANAGER_ID DEPARTMENT_ID DEPARTMENT_NAME                                LOCATION_ID
----------- -------------------- ------------------------- ---------- ---------- ------------- --------------------------                ---- -----------
        200 Jennifer             Whalen                          4400        101            10 Administration                                1700
        201 Michael              Hartstein                      13000        100            20 Marketing                                     1800
        202 Pat                  Fay                             6000        201            20 Marketing                                     1800
        114 Den                  Raphaely                       11000        100            30 Purchasing                                    1700
        115 Alexander            Khoo                            3100        114            30 Purchasing                                    1700
        116 Shelli               Baida                           2900        114            30 Purchasing                                    1700
        117 Sigal                Tobias                          2800        114            30 Purchasing                                    1700
        118 Guy                  Himuro                          2600        114            30 Purchasing                                    1700
        119 Karen                Colmenares                      2500        114            30 Purchasing                                    1700
        203 Susan                Mavris                          6500        101            40 Human Resources                               2400
        120 Matthew              Weiss                           8000        100            50 Shipping                                      1500
        121 Adam                 Fripp                           8200        100            50 Shipping                                      1500
        122 Payam                Kaufling                        7900        100            50 Shipping                                      1500
        123 Shanta               Vollman                         6500        100            50 Shipping                                      1500
        124 Kevin                Mourgos                         5800        100            50 Shipping                                      1500
        125 Julia                Nayer                           3200        120            50 Shipping                                      1500
        126 Irene                Mikkilineni                     2700        120            50 Shipping                                      1500
        127 James                Landry                          2400        120            50 Shipping                                      1500
        128 Steven               Markle                          2200        120            50 Shipping                                      1500
        129 Laura                Bissot                          3300        121            50 Shipping                                      1500
        130 Mozhe                Atkinson                        2800        121            50 Shipping                                      1500
        131 James                Marlow                          2500        121            50 Shipping                                      1500
        132 TJ                   Olson                           2100        121            50 Shipping                                      1500
        133 Jason                Mallin                          3300        122            50 Shipping                                      1500
        134 Michael              Rogers                          2900        122            50 Shipping                                      1500
        135 Ki                   Gee                             2400        122            50 Shipping                                      1500
        136 Hazel                Philtanker                      2200        122            50 Shipping                                      1500
        137 Renske               Ladwig                          3600        123            50 Shipping                                      1500
        138 Stephen              Stiles                          3200        123            50 Shipping                                      1500
        139 John                 Seo                             2700        123            50 Shipping                                      1500
        140 Joshua               Patel                           2500        123            50 Shipping                                      1500
        141 Trenna               Rajs                            3500        124            50 Shipping                                      1500
        142 Curtis               Davies                          3100        124            50 Shipping                                      1500
        143 Randall              Matos                           2600        124            50 Shipping                                      1500
        144 Peter                Vargas                          2500        124            50 Shipping                                      1500
        180 Winston              Taylor                          3200        120            50 Shipping                                      1500
        181 Jean                 Fleaur                          3100        120            50 Shipping                                      1500
        182 Martha               Sullivan                        2500        120            50 Shipping                                      1500
        183 Girard               Geoni                           2800        120            50 Shipping                                      1500
        184 Nandita              Sarchand                        4200        121            50 Shipping                                      1500
        185 Alexis               Bull                            4100        121            50 Shipping                                      1500
        186 Julia                Dellinger                       3400        121            50 Shipping                                      1500
        187 Anthony              Cabrio                          3000        121            50 Shipping                                      1500
        188 Kelly                Chung                           3800        122            50 Shipping                                      1500
        189 Jennifer             Dilly                           3600        122            50 Shipping                                      1500
        190 Timothy              Gates                           2900        122            50 Shipping                                      1500
        191 Randall              Perkins                         2500        122            50 Shipping                                      1500
        192 Sarah                Bell                            4000        123            50 Shipping                                      1500
        193 Britney              Everett                         3900        123            50 Shipping                                      1500
        194 Samuel               McCain                          3200        123            50 Shipping                                      1500
        195 Vance                Jones                           2800        123            50 Shipping                                      1500
        196 Alana                Walsh                           3100        124            50 Shipping                                      1500
        197 Kevin                Feeney                          3000        124            50 Shipping                                      1500
        198 Donald               OConnell                        2600        124            50 Shipping                                      1500
        199 Douglas              Grant                           2600        124            50 Shipping                                      1500
        103 Alexander            Hunold                          9000        102            60 IT                                            1400
        104 Bruce                Ernst                           6000        103            60 IT                                            1400
        105 David                Austin                          4800        103            60 IT                                            1400
        106 Valli                Pataballa                       4800        103            60 IT                                            1400
        107 Diana                Lorentz                         4200        103            60 IT                                            1400
        204 Hermann              Baer                           10000        101            70 Public Relations                              2700
        145 John                 Russell                        14000        100            80 Sales                                         2500
        146 Karen                Partners                       13500        100            80 Sales                                         2500
        147 Alberto              Errazuriz                      12000        100            80 Sales                                         2500
        148 Gerald               Cambrault                      11000        100            80 Sales                                         2500
        149 Eleni                Zlotkey                        10500        100            80 Sales                                         2500
        150 Peter                Tucker                         10000        145            80 Sales                                         2500
        151 David                Bernstein                       9500        145            80 Sales                                         2500
        152 Peter                Hall                            9000        145            80 Sales                                         2500
        153 Christopher          Olsen                           8000        145            80 Sales                                         2500
        154 Nanette              Cambrault                       7500        145            80 Sales                                         2500
        155 Oliver               Tuvault                         7000        145            80 Sales                                         2500
        156 Janette              King                           10000        146            80 Sales                                         2500
        157 Patrick              Sully                           9500        146            80 Sales                                         2500
        158 Allan                McEwen                          9000        146            80 Sales                                         2500
        159 Lindsey              Smith                           8000        146            80 Sales                                         2500
        160 Louise               Doran                           7500        146            80 Sales                                         2500
        161 Sarath               Sewall                          7000        146            80 Sales                                         2500
        162 Clara                Vishney                        10500        147            80 Sales                                         2500
        163 Danielle             Greene                          9500        147            80 Sales                                         2500
        164 Mattea               Marvins                         7200        147            80 Sales                                         2500
        165 David                Lee                             6800        147            80 Sales                                         2500
        166 Sundar               Ande                            6400        147            80 Sales                                         2500
        167 Amit                 Banda                           6200        147            80 Sales                                         2500
        168 Lisa                 Ozer                           11500        148            80 Sales                                         2500
        169 Harrison             Bloom                          10000        148            80 Sales                                         2500
        170 Tayler               Fox                             9600        148            80 Sales                                         2500
        171 William              Smith                           7400        148            80 Sales                                         2500
        172 Elizabeth            Bates                           7300        148            80 Sales                                         2500
        173 Sundita              Kumar                           6100        148            80 Sales                                         2500
        174 Ellen                Abel                           11000        149            80 Sales                                         2500
        175 Alyssa               Hutton                          8800        149            80 Sales                                         2500
        176 Jonathon             Taylor                          8600        149            80 Sales                                         2500
        177 Jack                 Livingston                      8400        149            80 Sales                                         2500
        179 Charles              Johnson                         6200        149            80 Sales                                         2500
        100 Steven               King                           24000                       90 Executive                                     1700
        101 Neena                Kochhar                        17000        100            90 Executive                                     1700
        102 Lex                  De Haan                        17000        100            90 Executive                                     1700
        108 Nancy                Greenberg                      12008        101           100 Finance                                       1700
        109 Daniel               Faviet                          9000        108           100 Finance                                       1700
        110 John                 Chen                            8200        108           100 Finance                                       1700
        111 Ismael               Sciarra                         7700        108           100 Finance                                       1700
        112 Jose Manuel          Urman                           7800        108           100 Finance                                       1700
        113 Luis                 Popp                            6900        108           100 Finance                                       1700
        205 Shelley              Higgins                        12008        101           110 Accounting                                    1700
        206 William              Gietz                           8300        205           110 Accounting                                    1700

106 rows selected.

SQL> set line 400 pages 400
SQL> /

EMPLOYEE_ID FIRST_NAME           LAST_NAME                     SALARY MANAGER_ID DEPARTMENT_ID DEPARTMENT_NAME                LOCATION_ID
----------- -------------------- ------------------------- ---------- ---------- ------------- ------------------------------ -----------
        200 Jennifer             Whalen                          4400        101            10 Administration                        1700
        201 Michael              Hartstein                      13000        100            20 Marketing                             1800
        202 Pat                  Fay                             6000        201            20 Marketing                             1800
        114 Den                  Raphaely                       11000        100            30 Purchasing                            1700
        115 Alexander            Khoo                            3100        114            30 Purchasing                            1700
        116 Shelli               Baida                           2900        114            30 Purchasing                            1700
        117 Sigal                Tobias                          2800        114            30 Purchasing                            1700
        118 Guy                  Himuro                          2600        114            30 Purchasing                            1700
        119 Karen                Colmenares                      2500        114            30 Purchasing                            1700
        203 Susan                Mavris                          6500        101            40 Human Resources                       2400
        120 Matthew              Weiss                           8000        100            50 Shipping                              1500
        121 Adam                 Fripp                           8200        100            50 Shipping                              1500
        122 Payam                Kaufling                        7900        100            50 Shipping                              1500
        123 Shanta               Vollman                         6500        100            50 Shipping                              1500
        124 Kevin                Mourgos                         5800        100            50 Shipping                              1500
        125 Julia                Nayer                           3200        120            50 Shipping                              1500
        126 Irene                Mikkilineni                     2700        120            50 Shipping                              1500
        127 James                Landry                          2400        120            50 Shipping                              1500
        128 Steven               Markle                          2200        120            50 Shipping                              1500
        129 Laura                Bissot                          3300        121            50 Shipping                              1500
        130 Mozhe                Atkinson                        2800        121            50 Shipping                              1500
        131 James                Marlow                          2500        121            50 Shipping                              1500
        132 TJ                   Olson                           2100        121            50 Shipping                              1500
        133 Jason                Mallin                          3300        122            50 Shipping                              1500
        134 Michael              Rogers                          2900        122            50 Shipping                              1500
        135 Ki                   Gee                             2400        122            50 Shipping                              1500
        136 Hazel                Philtanker                      2200        122            50 Shipping                              1500
        137 Renske               Ladwig                          3600        123            50 Shipping                              1500
        138 Stephen              Stiles                          3200        123            50 Shipping                              1500
        139 John                 Seo                             2700        123            50 Shipping                              1500
        140 Joshua               Patel                           2500        123            50 Shipping                              1500
        141 Trenna               Rajs                            3500        124            50 Shipping                              1500
        142 Curtis               Davies                          3100        124            50 Shipping                              1500
        143 Randall              Matos                           2600        124            50 Shipping                              1500
        144 Peter                Vargas                          2500        124            50 Shipping                              1500
        180 Winston              Taylor                          3200        120            50 Shipping                              1500
        181 Jean                 Fleaur                          3100        120            50 Shipping                              1500
        182 Martha               Sullivan                        2500        120            50 Shipping                              1500
        183 Girard               Geoni                           2800        120            50 Shipping                              1500
        184 Nandita              Sarchand                        4200        121            50 Shipping                              1500
        185 Alexis               Bull                            4100        121            50 Shipping                              1500
        186 Julia                Dellinger                       3400        121            50 Shipping                              1500
        187 Anthony              Cabrio                          3000        121            50 Shipping                              1500
        188 Kelly                Chung                           3800        122            50 Shipping                              1500
        189 Jennifer             Dilly                           3600        122            50 Shipping                              1500
        190 Timothy              Gates                           2900        122            50 Shipping                              1500
        191 Randall              Perkins                         2500        122            50 Shipping                              1500
        192 Sarah                Bell                            4000        123            50 Shipping                              1500
        193 Britney              Everett                         3900        123            50 Shipping                              1500
        194 Samuel               McCain                          3200        123            50 Shipping                              1500
        195 Vance                Jones                           2800        123            50 Shipping                              1500
        196 Alana                Walsh                           3100        124            50 Shipping                              1500
        197 Kevin                Feeney                          3000        124            50 Shipping                              1500
        198 Donald               OConnell                        2600        124            50 Shipping                              1500
        199 Douglas              Grant                           2600        124            50 Shipping                              1500
        103 Alexander            Hunold                          9000        102            60 IT                                    1400
        104 Bruce                Ernst                           6000        103            60 IT                                    1400
        105 David                Austin                          4800        103            60 IT                                    1400
        106 Valli                Pataballa                       4800        103            60 IT                                    1400
        107 Diana                Lorentz                         4200        103            60 IT                                    1400
        204 Hermann              Baer                           10000        101            70 Public Relations                      2700
        145 John                 Russell                        14000        100            80 Sales                                 2500
        146 Karen                Partners                       13500        100            80 Sales                                 2500
        147 Alberto              Errazuriz                      12000        100            80 Sales                                 2500
        148 Gerald               Cambrault                      11000        100            80 Sales                                 2500
        149 Eleni                Zlotkey                        10500        100            80 Sales                                 2500
        150 Peter                Tucker                         10000        145            80 Sales                                 2500
        151 David                Bernstein                       9500        145            80 Sales                                 2500
        152 Peter                Hall                            9000        145            80 Sales                                 2500
        153 Christopher          Olsen                           8000        145            80 Sales                                 2500
        154 Nanette              Cambrault                       7500        145            80 Sales                                 2500
        155 Oliver               Tuvault                         7000        145            80 Sales                                 2500
        156 Janette              King                           10000        146            80 Sales                                 2500
        157 Patrick              Sully                           9500        146            80 Sales                                 2500
        158 Allan                McEwen                          9000        146            80 Sales                                 2500
        159 Lindsey              Smith                           8000        146            80 Sales                                 2500
        160 Louise               Doran                           7500        146            80 Sales                                 2500
        161 Sarath               Sewall                          7000        146            80 Sales                                 2500
        162 Clara                Vishney                        10500        147            80 Sales                                 2500
        163 Danielle             Greene                          9500        147            80 Sales                                 2500
        164 Mattea               Marvins                         7200        147            80 Sales                                 2500
        165 David                Lee                             6800        147            80 Sales                                 2500
        166 Sundar               Ande                            6400        147            80 Sales                                 2500
        167 Amit                 Banda                           6200        147            80 Sales                                 2500
        168 Lisa                 Ozer                           11500        148            80 Sales                                 2500
        169 Harrison             Bloom                          10000        148            80 Sales                                 2500
        170 Tayler               Fox                             9600        148            80 Sales                                 2500
        171 William              Smith                           7400        148            80 Sales                                 2500
        172 Elizabeth            Bates                           7300        148            80 Sales                                 2500
        173 Sundita              Kumar                           6100        148            80 Sales                                 2500
        174 Ellen                Abel                           11000        149            80 Sales                                 2500
        175 Alyssa               Hutton                          8800        149            80 Sales                                 2500
        176 Jonathon             Taylor                          8600        149            80 Sales                                 2500
        177 Jack                 Livingston                      8400        149            80 Sales                                 2500
        179 Charles              Johnson                         6200        149            80 Sales                                 2500
        100 Steven               King                           24000                       90 Executive                             1700
        101 Neena                Kochhar                        17000        100            90 Executive                             1700
        102 Lex                  De Haan                        17000        100            90 Executive                             1700
        108 Nancy                Greenberg                      12008        101           100 Finance                               1700
        109 Daniel               Faviet                          9000        108           100 Finance                               1700
        110 John                 Chen                            8200        108           100 Finance                               1700
        111 Ismael               Sciarra                         7700        108           100 Finance                               1700
        112 Jose Manuel          Urman                           7800        108           100 Finance                               1700
        113 Luis                 Popp                            6900        108           100 Finance                               1700
        205 Shelley              Higgins                        12008        101           110 Accounting                            1700
        206 William              Gietz                           8300        205           110 Accounting                            1700

106 rows selected.

SQL> commit;

Commit complete








