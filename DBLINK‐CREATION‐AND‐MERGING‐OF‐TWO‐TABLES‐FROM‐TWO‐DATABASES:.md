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










