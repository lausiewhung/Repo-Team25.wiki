# PRAK01
## CREATE TABLE

```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package createtable1;

import java.sql.Connection; 
import java.sql.DriverManager; 
import java.sql.SQLException; 
import java.sql.Statement;

public class CreateTable1 {


    public static void main(String[] args) {
        Connection c = null; 
        Statement stmt= null;
        try 
        {
            Class.forName("org.postgresql.Driver");
            c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/prak","postgres", "1Abcdefgh");
            System.out.println("Opened database successfully");
     
            stmt= c.createStatement();
     
        String Student= "CREATE TABLE STUDENTS" +
                        "(MATRIC_NO      CHAR(1000)  PRIMARY KEY    NOT NULL," + 
                        "STUDENT_NAME    CHAR(1000)                 NOT NULL," +
                        "SEMESTER        CHAR(1000)                 NOT NULL," +
                        "SESSION         CHAR(1000)                 NOT NULL," +
                        "ORGANISATION    CHAR(1000)                 NOT NULL)";
   
         String Staff = "CREATE TABLE STAFF" +
                        "(STAFF_ID   CHAR(1000)      PRIMARY KEY    NOT NULL," +
                        "MATRIC_NO   CHAR(1000)                     NOT NULL," +
                        "STAFF_NAME  CHAR(1000)                     NOT NULL)";
   
        String total_A ="CREATE TABLE A" +
                        "(A_ID      CHAR(1000)       PRIMARY KEY    NOT NULL," +
                        "MATRIC_NO  CHAR(1000)                      NOT NULL," +
                        "a_MARK     INT                             NOT NULL)";
   
        String total_B ="CREATE TABLE B" +
                        "(B_ID      CHAR(1000)       PRIMARY KEY    NOT NULL," +
                        "MATRIC_NO  CHAR(1000)                      NOT NULL," +
                        "B_MARK     INT                             NOT NULL)";
   
        String total_C ="CREATE TABLE C" +
                        "(C_ID      CHAR(1000)       PRIMARY KEY    NOT NULL," +
                        "MATRIC_NO  CHAR(1000)                      NOT NULL," +
                        "C_MARK     INT                             NOT NULL)";
   
        String total_D="CREATE TABLE D" +
                       "(D_ID       CHAR(1000)       PRIMARY KEY    NOT NULL," +
                       "MATRIC_NO   CHAR(1000)                      NOT NULL," +
                       "D_MARK      INT                             NOT NULL)";
   
        String total_E = "CREATE TABLE E" +
                         "(E_ID         CHAR(1000)   PRIMARY KEY    NOT NULL," +
                         "MATRIC_NO     CHAR(1000)                  NOT NULL," +
                         "E_MARK        INT                         NOT NULL)";
   
        String total_F = "CREATE TABLE F" +
                         "(F_ID         CHAR(1000)   PRIMARY KEY    NOT NULL," +
                         "MATRIC_NO     CHAR(1000)                  NOT NULL," +
                         "F_MARK        INT                         NOT NULL)";
       
       

    stmt.executeUpdate(Student);
    stmt.executeUpdate(Staff);
    stmt.executeUpdate(total_A );
    stmt.executeUpdate(total_B);
    stmt.executeUpdate(total_C);
    stmt.executeUpdate(total_D);
    stmt.executeUpdate(total_E);
    stmt.executeUpdate(total_F);
       
       stmt.close();
       c.close();
     
  } 
  
  catch (ClassNotFoundException | SQLException e) 
  {
       System.err.println(e.getClass().getName()+": "+e.getMessage());
       System.exit(0);
  }
  
  System.out.println("Table created successfully");
    }
    
}

```

## INSERT A

```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package insert.a;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.sql.Statement;

/**
 *
 * @author HP
 */
public class InsertA {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        Connection c = null; 
   Statement stmt= null;
        try 
        {
            Class.forName("org.postgresql.Driver");
            c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/prak","postgres", "1Abcdefgh");
            System.out.println("Opened database successfully");
            c.setAutoCommit(false);
            stmt= c.createStatement();
        String total_A = "INSERT INTO A (A_ID,MATRIC_NO,a_MARK) "
                      + " VALUES('a1','239333','18');";
        stmt.executeUpdate(total_A);
        
        total_A = "INSERT INTO A (A_ID,MATRIC_NO,a_MARK) "
                      + " VALUES('a2','254357','17');";
        stmt.executeUpdate(total_A);
        
        total_A = "INSERT INTO A (A_ID,MATRIC_NO,a_MARK) "
                      + " VALUES('a3','253070','20');";
        stmt.executeUpdate(total_A);
        
        total_A = "INSERT INTO  A (A_ID,MATRIC_NO,a_MARK) "
                      + " VALUES('a4','254989','18');";
        stmt.executeUpdate(total_A);
        
        total_A = "INSERT INTO A (A_ID,MATRIC_NO,a_MARK) "
                      + " VALUES('a5','244892','19');";
        stmt.executeUpdate(total_A);
        
        stmt.close();
        c.commit();
        c.close();
    }
    catch (ClassNotFoundException | SQLException e) 
  {
       System.err.println(e.getClass().getName()+": "+e.getMessage());
       System.exit(0);
  }
        System.out.println("Records created successfully");
}
}
```
## INSERT B

```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package insertb;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.sql.Statement;

/**
 *
 * @author HP
 */
public class InsertB {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        Connection c = null; 
        Statement stmt= null;
        try 
        {
            Class.forName("org.postgresql.Driver");
            c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/prak","postgres", "1Abcdefgh");
            System.out.println("Opened database successfully");
            c.setAutoCommit(false);
            stmt= c.createStatement();
            
        String total_B = "INSERT INTO B (B_ID,MATRIC_NO,B_MARK) "
                      + " VALUES('b1','239333','9');";
        stmt.executeUpdate(total_B);
        
        total_B = "INSERT INTO B (B_ID,MATRIC_NO,B_MARK) "
                      + " VALUES('b2','254357','7');";
        stmt.executeUpdate(total_B);
        
        total_B = "INSERT INTO B (B_ID,MATRIC_NO,B_MARK) "
                      + " VALUES('b3','253070','8');";
        stmt.executeUpdate(total_B);
        
        total_B = "INSERT INTO B (B_ID,MATRIC_NO,B_MARK) "
                      + " VALUES('b4','254989','9');";
        stmt.executeUpdate(total_B);
        
        total_B = "INSERT INTO B (B_ID,MATRIC_NO,B_MARK) "
                      + " VALUES('b5','244892','7');";
        stmt.executeUpdate(total_B);
        
        stmt.close();
        c.commit();
        c.close();
    }
       catch (ClassNotFoundException | SQLException e) 
  {
       System.err.println(e.getClass().getName()+": "+e.getMessage());
       System.exit(0);
  }
        System.out.println("Records created successfully");
}     
    }
    
```

## INSERT C

```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package insertc;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.sql.Statement;

/**
 *
 * @author HP
 */
public class InsertC {

    public static void main(String[] args) {
     Connection c = null; 
        Statement stmt= null;
        try 
        {
            Class.forName("org.postgresql.Driver");
            c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/prak","postgres", "1Abcdefgh");
            System.out.println("Opened database successfully");
            c.setAutoCommit(false);
            stmt= c.createStatement();
            
            String total_C = "INSERT INTO C (C_ID,MATRIC_NO,C_MARK) "
                      + " VALUES('c1','239333','14');";
            stmt.executeUpdate(total_C);
        
            total_C = "INSERT INTO C (C_ID,MATRIC_NO,C_MARK) "
                      + " VALUES('c2','254357','15');";
            stmt.executeUpdate(total_C);
        
            total_C = "INSERT INTO C (C_ID,MATRIC_NO,C_MARK) "
                      + " VALUES('c3','253070','14');";
            stmt.executeUpdate(total_C);
        
            total_C = "INSERT INTO C (C_ID,MATRIC_NO,C_MARK) "
                          + " VALUES('c4','254989','13');";
            stmt.executeUpdate(total_C);
        
            total_C = "INSERT INTO C (C_ID,MATRIC_NO,C_MARK) "
                      + " VALUES('c5','244892','14');";
            stmt.executeUpdate(total_C);
        
        stmt.close();
        c.commit();
        c.close();
    }
    catch (ClassNotFoundException | SQLException e) 
  {
       System.err.println(e.getClass().getName()+": "+e.getMessage());
       System.exit(0);
  }
        System.out.println("Records created successfully");
}     
}

```

## INSERT D

```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package insertd;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.sql.Statement;

/**
 *
 * @author HP
 */
public class InsertD {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
       Connection c = null; 
        Statement stmt= null;
        try 
        {
            Class.forName("org.postgresql.Driver");
            c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/prak","postgres", "1Abcdefgh");
            System.out.println("Opened database successfully");
            c.setAutoCommit(false);
            stmt= c.createStatement();
            
            String total_D = "INSERT INTO D (D_ID,MATRIC_NO,D_MARK) "
                      + " VALUES('d1','239333','15');";
            stmt.executeUpdate(total_D);
        
            total_D = "INSERT INTO D (D_ID,MATRIC_NO,D_MARK) "
                      + " VALUES('d2','254357','14');";
            stmt.executeUpdate(total_D);
        
            total_D = "INSERT INTO D (D_ID,MATRIC_NO,D_MARK) "
                      + " VALUES('d3','253070','14');";
            stmt.executeUpdate(total_D);
        
            total_D = "INSERT INTO D (D_ID,MATRIC_NO,D_MARK) "
                          + " VALUES('d4','254989','15');";
            stmt.executeUpdate(total_D);
        
            total_D = "INSERT INTO D (D_ID,MATRIC_NO,D_MARK) "
                      + " VALUES('d5','244892','13');";
            stmt.executeUpdate(total_D);
        
        stmt.close();
        c.commit();
        c.close();
    }
    catch (ClassNotFoundException | SQLException e) 
  {
       System.err.println(e.getClass().getName()+": "+e.getMessage());
       System.exit(0);
  }
        System.out.println("Records created successfully");
}     
    }
    
```

## INSERT E

```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package inserte;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.sql.Statement;

/**
 *
 * @author HP
 */
public class InsertE {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        Connection c = null; 
        Statement stmt= null;
        try 
        {
            Class.forName("org.postgresql.Driver");
            c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/prak","postgres", "1Abcdefgh");
            System.out.println("Opened database successfully");
            c.setAutoCommit(false);
            stmt= c.createStatement();
            
            String total_E = "INSERT INTO E (E_ID,MATRIC_NO,E_MARK) "
                      + " VALUES('e1','239333','14');";
            stmt.executeUpdate(total_E);
        
            total_E = "INSERT INTO E (E_ID,MATRIC_NO,E_MARK) "
                      + " VALUES('e2','254357','15');";
            stmt.executeUpdate(total_E);
        
            total_E = "INSERT INTO E (E_ID,MATRIC_NO,E_MARK) "
                      + " VALUES('e3','253070','13');";
            stmt.executeUpdate(total_E);
        
            total_E = "INSERT INTO E (E_ID,MATRIC_NO,E_MARK) "
                          + " VALUES('e4','254989','14');";
            stmt.executeUpdate(total_E);
        
            total_E = "INSERT INTO E (E_ID,MATRIC_NO,E_MARK) "
                      + " VALUES('e5','244892','15');";
            stmt.executeUpdate(total_E);
        
        stmt.close();
        c.commit();
        c.close();
    }
    catch (ClassNotFoundException | SQLException e) 
  {
       System.err.println(e.getClass().getName()+": "+e.getMessage());
       System.exit(0);
  }
        System.out.println("Records created successfully");
    }
    
}

```

## INSERT F

```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package insertf;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.sql.Statement;

/**
 *
 * @author HP
 */
public class InsertF {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        Connection c = null; 
        Statement stmt= null;
        try 
        {
            Class.forName("org.postgresql.Driver");
            c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/prak","postgres", "1Abcdefgh");
            System.out.println("Opened database successfully");
            c.setAutoCommit(false);
            stmt= c.createStatement();
            
            String total_F = "INSERT INTO F (F_ID,MATRIC_NO,F_MARK) "
                      + " VALUES('f1','239333','19');";
            stmt.executeUpdate(total_F);
        
            total_F = "INSERT INTO F (F_ID,MATRIC_NO,F_MARK) "
                      + " VALUES('f2','254357','20');";
            stmt.executeUpdate(total_F);
        
            total_F = "INSERT INTO F (F_ID,MATRIC_NO,F_MARK) "
                      + " VALUES('f3','253070','18');";
            stmt.executeUpdate(total_F);
        
            total_F = "INSERT INTO F (F_ID,MATRIC_NO,F_MARK) "
                          + " VALUES('f4','254989','17');";
            stmt.executeUpdate(total_F);
        
            total_F = "INSERT INTO F (F_ID,MATRIC_NO,F_MARK) "
                      + " VALUES('f5','244892','19');";
            stmt.executeUpdate(total_F);
        
        stmt.close();
        c.commit();
        c.close();
    }
    catch (ClassNotFoundException | SQLException e) 
  {
       System.err.println(e.getClass().getName()+": "+e.getMessage());
       System.exit(0);
  }
        System.out.println("Records created successfully");
    }
    
}

```

## INSERT STAFF INFO

```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package insertstaffinfo;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.sql.Statement;

/**
 *
 * @author HP
 */
public class InsertStaffInfo {

    public static void main(String[] args) {
     Connection c = null; 
   Statement stmt= null;
        try 
        {
            Class.forName("org.postgresql.Driver");
            c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/prak","postgres", "1Abcdefgh");
            System.out.println("Opened database successfully");
            c.setAutoCommit(false);
            stmt= c.createStatement();
            
            String Staff = "INSERT INTO STAFF (STAFF_ID,MATRIC_NO,STAFF_NAME) "
                      + " VALUES('789456(1)','239333','ABU');";
        stmt.executeUpdate(Staff);
       
        Staff = "INSERT INTO STAFF (STAFF_ID,MATRIC_NO,STAFF_NAME) "
                      + " VALUES('789456(2)','254357','ABU');";
        stmt.executeUpdate(Staff);
        
        Staff = "INSERT INTO STAFF (STAFF_ID,MATRIC_NO,STAFF_NAME) "
                      + " VALUES('789456(3)','253070','ABU');";
        stmt.executeUpdate(Staff);
        
        Staff = "INSERT INTO STAFF (STAFF_ID,MATRIC_NO,STAFF_NAME) "
                      + " VALUES('789456(4)','254989','ABU');";
        stmt.executeUpdate(Staff);
        
        Staff = "INSERT INTO STAFF (STAFF_ID,MATRIC_NO,STAFF_NAME) "
                      + " VALUES('789456(5)','244892','ABU');";
        stmt.executeUpdate(Staff);
        
        stmt.close();
        c.commit();
        c.close();
    }
    catch (ClassNotFoundException | SQLException e) 
  {
       System.err.println(e.getClass().getName()+": "+e.getMessage());
       System.exit(0);
  }
        System.out.println("Records created successfully");
}
    
}

```

## INSERT STUDENT INFO

```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package insertstudentinfo;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.sql.Statement;

/**
 *
 * @author HP
 */
public class InsertStudentInfo {

    public static void main(String[] args) {
   Connection c = null; 
   Statement stmt= null;
        try 
        {
            Class.forName("org.postgresql.Driver");
            c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/prak","postgres", "1Abcdefgh");
            System.out.println("Opened database successfully");
            c.setAutoCommit(false);
            stmt= c.createStatement();
            String Student = "INSERT INTO STUDENTS (MATRIC_NO,STUDENT_NAME,SEMESTER, SESSION,ORGANISATION) "
                      + " VALUES('239333','TAN SZE YUN','8','A181','MICROSOFT CORPORATION');";
            stmt.executeUpdate(Student);
        
            Student = "INSERT INTO STUDENTS (MATRIC_NO,STUDENT_NAME,SEMESTER, SESSION,ORGANISATION) "
                      + " VALUES('254357','YEW CHIAN LI','8','A181','GOOGLE');";
            stmt.executeUpdate(Student);
        
            Student = "INSERT INTO STUDENTS (MATRIC_NO,STUDENT_NAME,SEMESTER, SESSION,ORGANISATION) "
                      + " VALUES('253070','YAP WEI JIAN','7','A181','IBM');";
            stmt.executeUpdate(Student);
        
            Student = "INSERT INTO STUDENTS (MATRIC_NO,STUDENT_NAME,SEMESTER, SESSION,ORGANISATION) "
                      + " VALUES('254989','NA YONG TECK','8','A181','ORACLE CORPORATION');";
            stmt.executeUpdate(Student);
       
        
            Student = "INSERT INTO STUDENTS (MATRIC_NO,STUDENT_NAME,SEMESTER, SESSION,ORGANISATION) "
                      + " VALUES('244892','LEE KAI QI','8','A181','YOUTUBE');";
            stmt.executeUpdate(Student);
        
        stmt.close();
        c.commit();
        c.close();
    }
    catch (ClassNotFoundException | SQLException e) 
  {
       System.err.println(e.getClass().getName()+": "+e.getMessage());
       System.exit(0);
  }
        System.out.println("Records created successfully");
}
    
    }
    
```

## REMOVE

```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package remove;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.Statement;

/**
 *
 * @author HP
 */
public class Remove {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        Connection c = null;
      Statement stmt = null;
     
        try 
        {
            Class.forName("org.postgresql.Driver");
            c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/prak","postgres", "1Abcdefgh");
            System.out.println("Opened database successfully");
            c.setAutoCommit(false);
            stmt= c.createStatement();
            String sql = "DELETE FROM STUDENTS where STUDENT_NAME = 'NA YONG TECK';";
            stmt.executeUpdate(sql);
            c.commit();
            
            ResultSet rs = stmt.executeQuery( "SELECT * FROM STUDENTS;" );
            
            while ( rs.next() ) {
                String matric = rs.getString("MATRIC_NO");
                String name = rs.getString("STUDENT_NAME");
                String sem = rs.getString("SEMESTER");
                String sess = rs.getString("SESSION");
                String org = rs.getString("ORGANISATION");
                System.out.println( "Matric No. = " + matric );
            System.out.println( "Name = " + name );
            System.out.println( "Semester = " + sem );
            System.out.println( "Session = " + sess );
            System.out.println( "Organisation = " + org );
            System.out.println();
         }
         rs.close();
         stmt.close();
         c.close();
      } catch ( Exception e ) {
         System.err.println( e.getClass().getName()+": "+ e.getMessage() );
         System.exit(0);
      }
      System.out.println("Operation done successfully");
   }
    }
    
```

## UPDATE

```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package update;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.Statement;

/**
 *
 * @author HP
 */
public class Update {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
         
      Connection c = null;
      Statement stmt = null;
     
        try 
        {
            Class.forName("org.postgresql.Driver");
            c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/prak","postgres", "1Abcdefgh");
            System.out.println("Opened database successfully");
            c.setAutoCommit(false);
            stmt= c.createStatement();
            String sql = "UPDATE STUDENTS set ORGANISATION = 'DELL' where STUDENT_NAME = 'TAN SZE YUN';";
            stmt.executeUpdate(sql);
            c.commit();
            
            ResultSet rs = stmt.executeQuery( "SELECT * FROM STUDENTS;" );
            
            while ( rs.next() ) {
                String matric = rs.getString("MATRIC_NO");
                String name = rs.getString("STUDENT_NAME");
                String sem = rs.getString("SEMESTER");
                String sess = rs.getString("SESSION");
                String org = rs.getString("ORGANISATION");
                System.out.println( "Matric No. = " + matric );
            System.out.println( "Name = " + name );
            System.out.println( "Semester = " + sem );
            System.out.println( "Session = " + sess );
            System.out.println( "Organisation = " + org );
            System.out.println();
         }
         rs.close();
         stmt.close();
         c.close();
      } catch ( Exception e ) {
         System.err.println( e.getClass().getName()+": "+ e.getMessage() );
         System.exit(0);
      }
      System.out.println("Operation done successfully");
   }
    }
    
```

# Insert PgAdmin4 (PRAK01)
### Database:postgres
```
CREATE TABLE STUDENT_INFO(
		MATRIC_NO INT PRIMARY KEY,
		STUD_NAME VARCHAR(255),
		SEMESTER INT,
		SESSION VARCHAR(4),
		ORGANIZATION VARCHAR(255)
	);
INSERT INTO STUDENT_INFO(MATRIC_NO,STUD_NAME,SEMESTER,SESSION,ORGANIZATION)
	VALUES('239333','Tan Sze Yun','8','A181','Microsoft Corporation'),
	('254357','Yew Chian Li','8','A181','Google'),
	('253070','Yap Wei Jian','7','A181','IBM'),
	('254989','Na Yong Teck','7','A181','Oracle Corporation'),
	('244892','Lee Kai Qi','8','A181','YouTube');
	
	SELECT * FROM STUDENT_INFO;


CREATE TABLE STUDENT_INFO(
		MATRIC_NO INT PRIMARY KEY,
		STUD_NAME VARCHAR(255),
		SEMESTER INT,
		SESSION VARCHAR(4),
		ORGANIZATION VARCHAR(255)
	);
INSERT INTO STUDENT_INFO(MATRIC_NO,STUD_NAME,SEMESTER,SESSION,ORGANIZATION)
	VALUES('239333','Tan Sze Yun','8','A181','Microsoft Corporation'),
	('254357','Yew Chian Li','8','A181','Google'),
	('253070','Yap Wei Jian','7','A181','IBM'),
	('254989','Na Yong Teck','7','A181','Oracle Corporation'),
	('244892','Lee Kai Qi','8','A181','YouTube');
	
	SELECT * FROM STUDENT_INFO;

```
![image](https://user-images.githubusercontent.com/43137896/50398306-72509400-07b1-11e9-8053-d1848e73f6e8.png)

![image](https://user-images.githubusercontent.com/43137896/50398369-f7d44400-07b1-11e9-9fbc-e81a152e3ca4.png)

![image](https://user-images.githubusercontent.com/43137896/50398390-24885b80-07b2-11e9-84ee-9eeb4c892877.png)

```
CREATE TABLE STAFF_INFO(
		STAFF_ID INT PRIMARY KEY,
		STAFF_NAME VARCHAR(255)
	);
	
	INSERT INTO STAFF_INFO(STAFF_ID,STAFF_NAME)
	VALUES('789456','ABU');
	
	SELECT * FROM STAFF_INFO;

```
![image](https://user-images.githubusercontent.com/43137896/50398408-539ecd00-07b2-11e9-8274-c8e8bdf94001.png)

![image](https://user-images.githubusercontent.com/43137896/50398414-61ece900-07b2-11e9-8f8d-68f7835d3bd1.png)

![image](https://user-images.githubusercontent.com/43137896/50398419-6ca77e00-07b2-11e9-8f3d-d32e7eabf49c.png)

```
CREATE TABLE EVALUATION_INFO(
		EVALUATE_ID INT,
		MATRIC_NO INT,
		TOTAL_A INT,
		TOTAL_B INT,
		TOTAL_C INT,
		TOTAL_D INT,
		TOTAL_E INT,
		TOTAL_F INT,
		PRIMARY KEY (EVALUATE_ID),
		FOREIGN KEY (MATRIC_NO) REFERENCES STUDENT_INFO(MATRIC_NO)
	);
	
	INSERT INTO EVALUATION_INFO(EVALUATE_ID,MATRIC_NO,TOTAL_A,TOTAL_B,TOTAL_C,TOTAL_D,TOTAL_E,TOTAL_F)
	VALUES('1','239333','18','9','14','15','14','19'),
	('2','254357','17','7','15','14','15','20'),
	('3','253070','20','8','14','14','13','18'),
	('4','254989','18','9','13','15','14','17'),
	('5','244892','19','7','14','13','15','19');
	
	SELECT * FROM EVALUATION_INFO;

```
![image](https://user-images.githubusercontent.com/43137896/50398431-88128900-07b2-11e9-98fc-b753a01e0170.png)

![image](https://user-images.githubusercontent.com/43137896/50398435-919bf100-07b2-11e9-9c90-2acf8f068f37.png)

![image](https://user-images.githubusercontent.com/43137896/50398471-cad46100-07b2-11e9-9b9a-bbb8bae1bcfa.png)


```
CREATE TABLE FORM_INFO(
		FORM_ID INT,
		FORM_NAME VARCHAR(255),
		MATRIC_NO INT,
		STAFF_ID INT,
		SECTION_A INT,
		SECTION_B INT,
		TOTAL INT,
		PRIMARY KEY (FORM_ID),
		FOREIGN KEY (MATRIC_NO) REFERENCES STUDENT_INFO(MATRIC_NO),
		FOREIGN KEY (STAFF_ID) REFERENCES STAFF_INFO(STAFF_ID)
		);
		
		INSERT INTO FORM_INFO(FORM_ID,FORM_NAME,MATRIC_NO,STAFF_ID,SECTION_A,SECTION_B,TOTAL)
		VALUES('2001','Organization Evaluation Form','239333','789456','27','62','89'),
		('2002','Organization Evaluation Form','254357','789456','24','64','88'),
		('2003','Organization Evaluation Form','253070','789456','28','59','87'),
		('2004','Organization Evaluation Form','254989','789456','27','59','86'),
		('2005','Organization Evaluation Form','244892','789456','26','61','87');
		
		SELECT * FROM FORM_INFO;

```
![image](https://user-images.githubusercontent.com/43137896/50398482-e50e3f00-07b2-11e9-9780-f6e01eaa40af.png)

![image](https://user-images.githubusercontent.com/43137896/50398487-ea6b8980-07b2-11e9-821c-45ea1e92724d.png)

![image](https://user-images.githubusercontent.com/43137896/50398489-ef303d80-07b2-11e9-8a47-ed207e8f5ffb.png)

### Read NetBeans
```
package prak01;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.Statement;

public class PRAK01 {
   public static void main( String args[] ) {
      Connection c = null;
      Statement stmt = null;
      try {
         Class.forName("org.postgresql.Driver");
         c = DriverManager
        .getConnection("jdbc:postgresql://localhost:5432/PRAK01",
            "postgres", "death4444");

         c.setAutoCommit(false);
         System.out.println("Opened database successfully");

         stmt = c.createStatement();
         ResultSet rs = stmt.executeQuery( "SELECT * FROM student_info;" );
         while ( rs.next() ) {
            int MatricNo = rs.getInt("matric_no");
            String StudentName = rs.getString("stud_name");
            int  Semester  = rs.getInt("semester");
            String  Session = rs.getString("session");
            String Organization = rs.getString("organization");
            System.out.println( "MatricNo= " + MatricNo );
            System.out.println( "StudentName = " + StudentName );
            System.out.println( "Semester = " + Semester );
            System.out.println( "Session = " + Session );
            System.out.println( "Organization = " + Organization );
            System.out.println();
         }
         rs.close();
         stmt.close();
         c.close();
      } catch ( Exception e ) {
         System.err.println( e.getClass().getName()+": "+ e.getMessage() );
         System.exit(0);
      }
      System.out.println("Operation done successfully");
   }
}

```
![image](https://user-images.githubusercontent.com/43137896/50398513-26065380-07b3-11e9-8320-35928d8b985c.png)

### Update Netbeans 
```
package update;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.Statement;

public class Update {

   
   public static void main( String args[] ) {
      Connection c = null;
      Statement stmt = null;
      try {
         Class.forName("org.postgresql.Driver");
         c = DriverManager
            .getConnection("jdbc:postgresql://localhost:5432/PRAK01",
            "postgres", "death4444");
         c.setAutoCommit(false);
         System.out.println("Opened database successfully");

         stmt = c.createStatement();
         String sql = "UPDATE evaluation_info set total_a = 18 where evaluate_id=2;";
         stmt.executeUpdate(sql);
         c.commit();

         ResultSet rs = stmt.executeQuery( "SELECT * FROM evaluation_info;" );
         while ( rs.next() ) {
            int evaluate_id = rs.getInt("evaluate_id");
           int  matric_no = rs.getInt("matric_no");
            int total_a  = rs.getInt("total_a");
            int total_b =rs.getInt("total_b");
            int total_c =rs.getInt("total_c");
            int total_d =rs.getInt("total_d");
            int total_e =rs.getInt("total_e");
            int total_f =rs.getInt("total_f");
            
           
            System.out.println( "evaluate_id = " + evaluate_id );
            System.out.println( "MatricNo = " + matric_no );
            System.out.println( "total_a = " + total_a);
            System.out.println( "total_b = " + total_b);
            System.out.println( "total_c = " + total_c);
            System.out.println( "total_d = " + total_d);
            System.out.println( "total_e = " + total_e);
            System.out.println( "total_f = " + total_f);
            

            System.out.println();
         }
         rs.close();
         stmt.close();
         c.close();
      } catch ( Exception e ) {
         System.err.println( e.getClass().getName()+": "+ e.getMessage() );
         System.exit(0);
      }
      System.out.println("Operation done successfully");
   }
}
```
![image](https://user-images.githubusercontent.com/43137896/50398621-06bbf600-07b4-11e9-9024-4846bdd23d3c.png)

### Delete Netbeans

```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package remove;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.Statement;

/**
 *
 * @author HP
 */
public class Remove {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        Connection c = null;
      Statement stmt = null;
     
        try 
        {
            Class.forName("org.postgresql.Driver");
            c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/prak","postgres", "1Abcdefgh");
            System.out.println("Opened database successfully");
            c.setAutoCommit(false);
            stmt= c.createStatement();
            String sql = "DELETE FROM STUDENTS where STUDENT_NAME = 'NA YONG TECK';";
            stmt.executeUpdate(sql);
            c.commit();
            
            ResultSet rs = stmt.executeQuery( "SELECT * FROM STUDENTS;" );
            
            while ( rs.next() ) {
                String matric = rs.getString("MATRIC_NO");
                String name = rs.getString("STUDENT_NAME");
                String sem = rs.getString("SEMESTER");
                String sess = rs.getString("SESSION");
                String org = rs.getString("ORGANISATION");
                System.out.println( "Matric No. = " + matric );
            System.out.println( "Name = " + name );
            System.out.println( "Semester = " + sem );
            System.out.println( "Session = " + sess );
            System.out.println( "Organisation = " + org );
            System.out.println();
         }
         rs.close();
         stmt.close();
         c.close();
      } catch ( Exception e ) {
         System.err.println( e.getClass().getName()+": "+ e.getMessage() );
         System.exit(0);
      }
      System.out.println("Operation done successfully");
   }
    }
```
![image](https://user-images.githubusercontent.com/43137896/50398645-26ebb500-07b4-11e9-99b3-b1b97d3e0d46.png)

# PRAK02 
## CREATE TABLE
```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package create.table2;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.sql.Statement;


public class CreateTable2 {

    public static void main(String[] args) {
        Connection c = null; 
        Statement stmt= null;
        try 
        {
            Class.forName("org.postgresql.Driver");
            c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/prak2","postgres", "1Abcdefgh");
            System.out.println("Opened database successfully");
     
            stmt= c.createStatement();
     
        String Student= "CREATE TABLE STUDENT" +
                        "(MATRIC_NO      CHAR(1000)  PRIMARY KEY    NOT NULL," + 
                        "STUDENT_NAME    CHAR(1000)                 NOT NULL," +
                        "SEMESTER        CHAR(1000)                 NOT NULL," +
                        "SESSION         CHAR(1000)                 NOT NULL," +
                        "ORGANISATION    CHAR(1000)                 NOT NULL)";
   
         String LEC = "CREATE TABLE LEC" +
                        "(LEC_ID   CHAR(1000)      PRIMARY KEY    NOT NULL," +
                        "MATRIC_NO   CHAR(1000)                     NOT NULL," +
                        "LEC_NAME  CHAR(1000)                     NOT NULL)";
   
        String total_A ="CREATE TABLE A2" +
                        "(A_ID      CHAR(1000)       PRIMARY KEY    NOT NULL," +
                        "MATRIC_NO  CHAR(1000)                      NOT NULL," +
                        "a_MARK     INT                             NOT NULL)";
   
        String total_B ="CREATE TABLE B2" +
                        "(B_ID      CHAR(1000)       PRIMARY KEY    NOT NULL," +
                        "MATRIC_NO  CHAR(1000)                      NOT NULL," +
                        "B_MARK     INT                             NOT NULL)";
   
        String total_C ="CREATE TABLE C2" +
                        "(C_ID      CHAR(1000)       PRIMARY KEY    NOT NULL," +
                        "MATRIC_NO  CHAR(1000)                      NOT NULL," +
                        "C_MARK     INT                             NOT NULL)";
   
        String total_D="CREATE TABLE D2" +
                       "(D_ID       CHAR(1000)       PRIMARY KEY    NOT NULL," +
                       "MATRIC_NO   CHAR(1000)                      NOT NULL," +
                       "D_MARK      INT                             NOT NULL)";
   
        String total_E = "CREATE TABLE E2" +
                         "(E_ID         CHAR(1000)   PRIMARY KEY    NOT NULL," +
                         "MATRIC_NO     CHAR(1000)                  NOT NULL," +
                         "E_MARK        INT                         NOT NULL)";
   
        String total_F = "CREATE TABLE F2" +
                         "(F_ID         CHAR(1000)   PRIMARY KEY    NOT NULL," +
                         "MATRIC_NO     CHAR(1000)                  NOT NULL," +
                         "F_MARK        INT                         NOT NULL)";
       
       

    stmt.executeUpdate(Student);
    stmt.executeUpdate(LEC);
    stmt.executeUpdate(total_A );
    stmt.executeUpdate(total_B);
    stmt.executeUpdate(total_C);
    stmt.executeUpdate(total_D);
    stmt.executeUpdate(total_E);
    stmt.executeUpdate(total_F);
       
       stmt.close();
       c.close();
     
  } 
  
  catch (ClassNotFoundException | SQLException e) 
  {
       System.err.println(e.getClass().getName()+": "+e.getMessage());
       System.exit(0);
  }
  
  System.out.println("Table created successfully");
    }
    }
```
## INSERT 2A
```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package insert2a;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.sql.Statement;
/**
 *
 * @author HP
 */
public class Insert2a {

    
    public static void main(String[] args) {
        Connection c = null;
      Statement stmt = null;
      try {
         Class.forName("org.postgresql.Driver");
         c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/prak2",
            "postgres", "1Abcdefgh");
         System.out.println("Opened database successfully");
         c.setAutoCommit(false);
            stmt= c.createStatement();
        String total_A = "INSERT INTO A2 (A_ID,MATRIC_NO,a_MARK) "
                      + " VALUES('a1','239333','15');";
        stmt.executeUpdate(total_A);
        
        total_A = "INSERT INTO A2 (A_ID,MATRIC_NO,a_MARK) "
                      + " VALUES('a2','254357','14');";
        stmt.executeUpdate(total_A);
        
        total_A = "INSERT INTO A2 (A_ID,MATRIC_NO,a_MARK) "
                      + " VALUES('a3','253070','13');";
        stmt.executeUpdate(total_A);
        
        total_A = "INSERT INTO  A2 (A_ID,MATRIC_NO,a_MARK) "
                      + " VALUES('a4','254989','12');";
        stmt.executeUpdate(total_A);
        
        total_A = "INSERT INTO A2 (A_ID,MATRIC_NO,a_MARK) "
                      + " VALUES('a5','244892','15');";
        stmt.executeUpdate(total_A);
        
        stmt.close();
        c.commit();
        c.close();

   } catch (Exception e) {
         e.printStackTrace();
         System.err.println(e.getClass().getName()+": "+e.getMessage());
         System.exit(0);
      }
      System.out.println("Records created successfully");
   }
    }
   
```

## INSERT 2B
```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package insert2b;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.Statement;

/**
 *
 * @author HP
 */
public class Insert2b {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        Connection c = null;
        Statement stmt = null;
        try {
         Class.forName("org.postgresql.Driver");
         c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/prak2",
            "postgres", "1Abcdefgh");
         System.out.println("Opened database successfully");
         c.setAutoCommit(false);
            stmt= c.createStatement();
            
        String total_B = "INSERT INTO B2 (B_ID,MATRIC_NO,B_MARK) "
                      + " VALUES('b1','239333','10');";
        stmt.executeUpdate(total_B);
        
        total_B = "INSERT INTO B2 (B_ID,MATRIC_NO,B_MARK) "
                      + " VALUES('b2','254357','9');";
        stmt.executeUpdate(total_B);
        
        total_B = "INSERT INTO B2 (B_ID,MATRIC_NO,B_MARK) "
                      + " VALUES('b3','253070','7');";
        stmt.executeUpdate(total_B);
        
        total_B = "INSERT INTO B2 (B_ID,MATRIC_NO,B_MARK) "
                      + " VALUES('b4','254989','8');";
        stmt.executeUpdate(total_B);
        
        total_B = "INSERT INTO B2 (B_ID,MATRIC_NO,B_MARK) "
                      + " VALUES('b5','244892','9');";
        stmt.executeUpdate(total_B);
        
        stmt.close();
        c.commit();
        c.close();
         
   } catch (Exception e) {
         e.printStackTrace();
         System.err.println(e.getClass().getName()+": "+e.getMessage());
         System.exit(0);
      }
        System.out.println("Records created successfully");
    }
    
}
```

## INSERT 2C
```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package insert2c;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.sql.Statement;
public class Insert2c {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
      Connection c = null;
      Statement stmt = null;
      try {
         Class.forName("org.postgresql.Driver");
         c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/prak2",
            "postgres", "1Abcdefgh");
         System.out.println("Opened database successfully");
         c.setAutoCommit(false);
            stmt= c.createStatement();
            
            String total_C = "INSERT INTO C2 (C_ID,MATRIC_NO,C_MARK) "
                      + " VALUES('c1','239333','14');";
            stmt.executeUpdate(total_C);
        
            total_C = "INSERT INTO C2 (C_ID,MATRIC_NO,C_MARK) "
                      + " VALUES('c2','254357','13');";
            stmt.executeUpdate(total_C);
        
            total_C = "INSERT INTO C2 (C_ID,MATRIC_NO,C_MARK) "
                      + " VALUES('c3','253070','15');";
            stmt.executeUpdate(total_C);
        
            total_C = "INSERT INTO C2 (C_ID,MATRIC_NO,C_MARK) "
                          + " VALUES('c4','254989','12');";
            stmt.executeUpdate(total_C);
        
            total_C = "INSERT INTO C2(C_ID,MATRIC_NO,C_MARK) "
                      + " VALUES('c5','244892','13');";
            stmt.executeUpdate(total_C);
        
        stmt.close();
        c.commit();
        c.close();
         

} catch (Exception e) {
         e.printStackTrace();
         System.err.println(e.getClass().getName()+": "+e.getMessage());
         System.exit(0);
      }
      System.out.println("Records created successfully");
      
    }
    
}

```

## INSERT 2D
```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package insert2d;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.Statement;

/**
 *
 * @author HP
 */
public class Insert2d {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
      Connection c = null;
      Statement stmt = null;
      try {
         Class.forName("org.postgresql.Driver");
         c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/prak2",
            "postgres", "1Abcdefgh");
         System.out.println("Opened database successfully");
         c.setAutoCommit(false);
            stmt= c.createStatement();
            String total_D = "INSERT INTO D2 (D_ID,MATRIC_NO,D_MARK) "
                      + " VALUES('d1','239333','18');";
            stmt.executeUpdate(total_D);
        
            total_D = "INSERT INTO D2 (D_ID,MATRIC_NO,D_MARK) "
                      + " VALUES('d2','254357','19');";
            stmt.executeUpdate(total_D);
        
            total_D = "INSERT INTO D2 (D_ID,MATRIC_NO,D_MARK) "
                      + " VALUES('d3','253070','17');";
            stmt.executeUpdate(total_D);
        
            total_D = "INSERT INTO D2 (D_ID,MATRIC_NO,D_MARK) "
                          + " VALUES('d4','254989','15');";
            stmt.executeUpdate(total_D);
        
            total_D = "INSERT INTO D2(D_ID,MATRIC_NO,D_MARK) "
                      + " VALUES('d5','244892','16');";
            stmt.executeUpdate(total_D);
        stmt.close();
        c.commit();
        c.close();

   } 
      catch (Exception e) {
         e.printStackTrace();
         System.err.println(e.getClass().getName()+": "+e.getMessage());
         System.exit(0);
      }
      System.out.println("Records created successfully");
    }
    
}

```

## INSERT 2E
```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package insert2ee;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.Statement;

/**
 *
 * @author HP
 */
public class Insert2ee {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        Connection c = null;
      Statement stmt = null;
      try {
         Class.forName("org.postgresql.Driver");
         c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/prak2",
            "postgres", "1Abcdefgh");
         System.out.println("Opened database successfully");
         c.setAutoCommit(false);
            stmt= c.createStatement();
            
            String total_E = "INSERT INTO E2 (E_ID,MATRIC_NO,E_MARK) "
                      + " VALUES('e1','239333','9');";
            stmt.executeUpdate(total_E);
        
            total_E = "INSERT INTO E2 (E_ID,MATRIC_NO,E_MARK) "
                      + " VALUES('e2','254357','7');";
            stmt.executeUpdate(total_E);
        
            total_E = "INSERT INTO E2 (E_ID,MATRIC_NO,E_MARK) "
                      + " VALUES('e3','253070','8');";
            stmt.executeUpdate(total_E);
        
            total_E = "INSERT INTO E2 (E_ID,MATRIC_NO,E_MARK) "
                          + " VALUES('e4','254989','6');";
            stmt.executeUpdate(total_E);
        
            total_E = "INSERT INTO E2 (E_ID,MATRIC_NO,E_MARK) "
                      + " VALUES('e5','244892','5');";
            stmt.executeUpdate(total_E);
        
        stmt.close();
        c.commit();
        c.close();

   } catch (Exception e) {
         e.printStackTrace();
         System.err.println(e.getClass().getName()+": "+e.getMessage());
         System.exit(0);
      }
            System.out.println("Records created successfully");
    }
    }
    
```

## INSERT 2F
```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package insert2e;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.Statement;

/**
 *
 * @author HP
 */
public class Insert2f {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        Connection c = null;
      Statement stmt = null;
      try {
         Class.forName("org.postgresql.Driver");
         c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/prak2",
            "postgres", "1Abcdefgh");
         System.out.println("Opened database successfully");
         c.setAutoCommit(false);
            stmt= c.createStatement();
            String total_F = "INSERT INTO F2 (F_ID,MATRIC_NO,F_MARK) "
                      + " VALUES('f1','239333','5');";
            stmt.executeUpdate(total_F);
        
            total_F = "INSERT INTO F2 (F_ID,MATRIC_NO,F_MARK) "
                      + " VALUES('f2','254357','2');";
            stmt.executeUpdate(total_F);
        
            total_F = "INSERT INTO F2 (F_ID,MATRIC_NO,F_MARK) "
                      + " VALUES('f3','253070','3');";
            stmt.executeUpdate(total_F);
        
            total_F = "INSERT INTO F2 (F_ID,MATRIC_NO,F_MARK) "
                          + " VALUES('f4','254989','4');";
            stmt.executeUpdate(total_F);
        
            total_F = "INSERT INTO F2(F_ID,MATRIC_NO,F_MARK) "
                      + " VALUES('f5','244892','5');";
            stmt.executeUpdate(total_F);
        
        stmt.close();
        c.commit();
        c.close();

   } catch (Exception e) {
         e.printStackTrace();
         System.err.println(e.getClass().getName()+": "+e.getMessage());
         System.exit(0);
      }
            System.out.println("Records created successfully");
    }
    
}

```

## Insert Student Info PRAK02
```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package insert2studentinfo;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.sql.Statement;

/**
 *
 * @author HP
 */
public class Insert2StudentInfo {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
       Connection c = null; 
   Statement stmt= null;
        try 
        {
            Class.forName("org.postgresql.Driver");
            c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/prak2","postgres", "1Abcdefgh");
            System.out.println("Opened database successfully");
            c.setAutoCommit(false);
            stmt= c.createStatement();
            String Student = "INSERT INTO STUDENT (MATRIC_NO,STUDENT_NAME,SEMESTER, SESSION,ORGANISATION) "
                      + " VALUES('239333','TAN SZE YUN','8','A181','MICROSOFT CORPORATION');";
            stmt.executeUpdate(Student);
        
            Student = "INSERT INTO STUDENT (MATRIC_NO,STUDENT_NAME,SEMESTER, SESSION,ORGANISATION) "
                      + " VALUES('254357','YEW CHIAN LI','8','A181','GOOGLE');";
            stmt.executeUpdate(Student);
        
            Student = "INSERT INTO STUDENT (MATRIC_NO,STUDENT_NAME,SEMESTER, SESSION,ORGANISATION) "
                      + " VALUES('253070','YAP WEI JIAN','7','A181','IBM');";
            stmt.executeUpdate(Student);
        
            Student = "INSERT INTO STUDENT (MATRIC_NO,STUDENT_NAME,SEMESTER, SESSION,ORGANISATION) "
                      + " VALUES('254989','NA YONG TECK','8','A181','ORACLE CORPORATION');";
            stmt.executeUpdate(Student);
       
        
            Student = "INSERT INTO STUDENT (MATRIC_NO,STUDENT_NAME,SEMESTER, SESSION,ORGANISATION) "
                      + " VALUES('244892','LEE KAI QI','8','A181','YOUTUBE');";
            stmt.executeUpdate(Student);
        
        stmt.close();
        c.commit();
        c.close();
    }
    catch (ClassNotFoundException | SQLException e) 
  {
       System.err.println(e.getClass().getName()+": "+e.getMessage());
       System.exit(0);
  }
        System.out.println("Records created successfully");
}
    }
    
```

## Insert Lecturer Info
```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package insertlecinfo;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.sql.Statement;

/**
 *
 * @author HP
 */
public class InsertlecInfo {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        Connection c = null; 
   Statement stmt= null;
        try 
        {
            Class.forName("org.postgresql.Driver");
            c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/prak2","postgres", "1Abcdefgh");
            System.out.println("Opened database successfully");
            c.setAutoCommit(false);
            stmt= c.createStatement();
            
            String LEC = "INSERT INTO LEC (LEC_ID,MATRIC_NO,LEC_NAME) "
                      + " VALUES('572698(1)','239333','ALI');";
        stmt.executeUpdate(LEC);
       
        LEC = "INSERT INTO LEC (LEC_ID,MATRIC_NO,LEC_NAME) "
                      + " VALUES('572698(2)','254357','ALI');";
        stmt.executeUpdate(LEC);
        
        LEC = "INSERT INTO LEC (LEC_ID,MATRIC_NO,LEC_NAME) "
                      + " VALUES('572698(3)','253070','ALI');";
        stmt.executeUpdate(LEC);
        
        LEC = "INSERT INTO LEC (LEC_ID,MATRIC_NO,LEC_NAME) "
                      + " VALUES('572698(4)','254989','ALI');";
        stmt.executeUpdate(LEC);
        
        LEC = "INSERT INTO LEC (LEC_ID,MATRIC_NO,LEC_NAME) "
                      + " VALUES('572698(5)','244892','ALI');";
        stmt.executeUpdate(LEC);
        
        stmt.close();
        c.commit();
        c.close();

   } catch (ClassNotFoundException | SQLException e) {
         
         System.err.println(e.getClass().getName()+": "+e.getMessage());
         System.exit(0);
        System.out.println("Records created successfully");
    }
    System.out.println("Records created successfully");
    }
}
```

## REMOVE
```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package remove2;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.Statement;

/**
 *
 * @author HP
 */
public class Remove2 {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        Connection c = null;
      Statement stmt = null;
      try {
         Class.forName("org.postgresql.Driver");
         c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/prak2",
            "postgres", "1Abcdefgh");
         System.out.println("Opened database successfully");
         c.setAutoCommit(false);
            stmt= c.createStatement();
            
            String sql = "DELETE FROM STUDENTS where STUDENT_NAME = 'LEE KAI QI';";
            stmt.executeUpdate(sql);
            c.commit();
            
            ResultSet rs = stmt.executeQuery( "SELECT * FROM STUDENTS;" );
            
            while ( rs.next() ) {
                String matric = rs.getString("MATRIC_NO");
                String name = rs.getString("STUDENT_NAME");
                String sem = rs.getString("SEMESTER");
                String sess = rs.getString("SESSION");
                String org = rs.getString("ORGANISATION");
                System.out.println( "Matric No. = " + matric );
            System.out.println( "Name = " + name );
            System.out.println( "Semester = " + sem );
            System.out.println( "Session = " + sess );
            System.out.println( "Organisation = " + org );
            System.out.println();
         }
         rs.close();
         stmt.close();
         c.close();
        

   } catch (Exception e) {
         e.printStackTrace();
         System.err.println(e.getClass().getName()+": "+e.getMessage());
         System.exit(0);
      }
      System.out.println("Records created successfully");
    }
    
}

```

## Update
```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package update2;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.Statement;

/**
 *
 * @author HP
 */
public class Update2 {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
         Connection c = null;
      Statement stmt = null;
     
        try 
        {
            Class.forName("org.postgresql.Driver");
            c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/prak","postgres", "1Abcdefgh");
            System.out.println("Opened database successfully");
            c.setAutoCommit(false);
            stmt= c.createStatement();
            String sql = "UPDATE STUDENTS set ORGANISATION = 'DELL' where STUDENT_NAME = 'YEW CHIAN LI';";
            stmt.executeUpdate(sql);
            c.commit();
            
            ResultSet rs = stmt.executeQuery( "SELECT * FROM STUDENTS;" );
            
            while ( rs.next() ) {
                String matric = rs.getString("MATRIC_NO");
                String name = rs.getString("STUDENT_NAME");
                String sem = rs.getString("SEMESTER");
                String sess = rs.getString("SESSION");
                String org = rs.getString("ORGANISATION");
                System.out.println( "Matric No. = " + matric );
            System.out.println( "Name = " + name );
            System.out.println( "Semester = " + sem );
            System.out.println( "Session = " + sess );
            System.out.println( "Organisation = " + org );
            System.out.println();
         }
         rs.close();
         stmt.close();
         c.close();
      } catch ( Exception e ) {
         System.err.println( e.getClass().getName()+": "+ e.getMessage() );
         System.exit(0);
      }
      System.out.println("Operation done successfully");
   }
    }
    
```

# Insert PgAdmin4 (PRAK02)
### Database:postgres
```
CREATE TABLE STUDENT_INFO(
		MATRIC_NO INT PRIMARY KEY,
		STUD_NAME VARCHAR(255),
		SEMESTER INT,
		SESSION VARCHAR(4),
		ORGANIZATION VARCHAR(255)
	);
	
	INSERT INTO STUDENT_INFO(MATRIC_NO,STUD_NAME,SEMESTER,SESSION,ORGANIZATION)
	VALUES('239333','Tan Sze Yun','8','A181','Microsoft Corporation'),
	('254357','Yew Chian Li','8','A181','Google'),
	('253070','Yap Wei Jian','7','A181','IBM'),
	('254989','Na Yong Teck','7','A181','Oracle Corporation'),
	('244892','Lee Kai Qi','8','A181','YouTube');
	
	SELECT * FROM STUDENT_INFO;
```
![image](https://user-images.githubusercontent.com/43137896/50399152-53093500-07b8-11e9-95ff-324399d4a077.png)

## LECTURER INFO
```
CREATE TABLE LECT_INFO(
		LECT_ID INT PRIMARY KEY,
		LECT_NAME VARCHAR(255)
	);
INSERT INTO LECT_INFO(LECT_ID, LECT_NAME)
	VALUES('572698','ALI');
	
	SELECT * FROM LECT_INFO;
```
![image](https://user-images.githubusercontent.com/43137896/50399173-7c29c580-07b8-11e9-83a9-9e3ceb6eed79.png)

## EVALUATION INFO
```
CREATE TABLE L_EVALUATION_INFO(
		L_EVALUATE_ID INT,
		MATRIC_NO INT,
		TOTAL_A INT,
		TOTAL_B INT,
		TOTAL_C INT,
		TOTAL_D INT,
		TOTAL_E INT,
		TOTAL_F INT,
		PRIMARY KEY (L_EVALUATE_ID),
		FOREIGN KEY (MATRIC_NO) REFERENCES STUDENT_INFO(MATRIC_NO)
	);
INSERT INTO L_EVALUATION_INFO(L_EVALUATE_ID,MATRIC_NO,TOTAL_A,TOTAL_B,TOTAL_C,TOTAL_D,TOTAL_E,TOTAL_F)
	VALUES('1','239333','15','10','14','18','9','5'),
	('2','254357','14','9','13','19','7','2'),
	('3','253070','13','7','15','17','8','3'),
	('4','254989','12','8','12','15','6','4'),
	('5','244892','15','9','13','16','5','5');
	
	SELECT * FROM L_EVALUATION_INFO;
```
![image](https://user-images.githubusercontent.com/43137896/50399222-d3c83100-07b8-11e9-912c-9203804229f6.png)

## FORM INFO
```
CREATE TABLE FORM_INFO(
		FORM_ID INT,
		FORM_NAME VARCHAR(255),
		MATRIC_NO INT,
		LECT_ID INT,
		SECTION_A INT,
		SECTION_B INT,
		TOTAL INT,
		PRIMARY KEY (FORM_ID),
		FOREIGN KEY (MATRIC_NO) REFERENCES STUDENT_INFO(MATRIC_NO),
		FOREIGN KEY (LECT_ID) REFERENCES LECT_INFO(LECT_ID)
		);
		
		INSERT INTO FORM_INFO(FORM_ID,FORM_NAME,MATRIC_NO,LECT_ID,SECTION_A,SECTION_B,TOTAL)
		VALUES('1001','Lecturer Evaluation Form','239333','572698','25','46','71'),
		('1002','Lecturer Evaluation Form','254357','572698','23','41','64'),
		('1003','Lecturer Evaluation Form','253070','572698','20','43','63'),
		('1004','Lecturer Evaluation Form','254989','572698','20','37','57'),
		('1005','Lecturer Evaluation Form','244892','572698','24','39','63');
		
		SELECT * FROM FORM_INFO;
```
![image](https://user-images.githubusercontent.com/43137896/50399247-fb1efe00-07b8-11e9-8414-121af77b209e.png)

## Read NetBeans (PRAK02)
```
package prak02;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.Statement;

public class PRAK01 {
   public static void main( String args[] ) {
      Connection c = null;
      Statement stmt = null;
      try {
         Class.forName("org.postgresql.Driver");
         c = DriverManager
        .getConnection("jdbc:postgresql://localhost:5432/PRAK01",
            "postgres", "death4444");

         c.setAutoCommit(false);
         System.out.println("Opened database successfully");

         stmt = c.createStatement();
         ResultSet rs = stmt.executeQuery( "SELECT * FROM student_info;" );
         while ( rs.next() ) {
            int MatricNo = rs.getInt("matric_no");
            String StudentName = rs.getString("stud_name");
            int  Semester  = rs.getInt("semester");
            String  Session = rs.getString("session");
            String Organization = rs.getString("organization");
            System.out.println( "MatricNo= " + MatricNo );
            System.out.println( "StudentName = " + StudentName );
            System.out.println( "Semester = " + Semester );
            System.out.println( "Session = " + Session );
            System.out.println( "Organization = " + Organization );
            System.out.println();
         }
         rs.close();
         stmt.close();
         c.close();
      } catch ( Exception e ) {
         System.err.println( e.getClass().getName()+": "+ e.getMessage() );
         System.exit(0);
      }
      System.out.println("Operation done successfully");
   }
}

```
![image](https://user-images.githubusercontent.com/43137896/50399261-1e49ad80-07b9-11e9-8489-b2e36070bd0f.png)

## Update Netbeans
```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package update2;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.Statement;

/**
 *
 * @author HP
 */
public class Update2 {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
         Connection c = null;
      Statement stmt = null;
     
        try 
        {
            Class.forName("org.postgresql.Driver");
            c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/prak","postgres", "1Abcdefgh");
            System.out.println("Opened database successfully");
            c.setAutoCommit(false);
            stmt= c.createStatement();
            String sql = "UPDATE STUDENTS set ORGANISATION = 'DELL' where STUDENT_NAME = 'YEW CHIAN LI';";
            stmt.executeUpdate(sql);
            c.commit();
            
            ResultSet rs = stmt.executeQuery( "SELECT * FROM STUDENTS;" );
            
            while ( rs.next() ) {
                String matric = rs.getString("MATRIC_NO");
                String name = rs.getString("STUDENT_NAME");
                String sem = rs.getString("SEMESTER");
                String sess = rs.getString("SESSION");
                String org = rs.getString("ORGANISATION");
                System.out.println( "Matric No. = " + matric );
            System.out.println( "Name = " + name );
            System.out.println( "Semester = " + sem );
            System.out.println( "Session = " + sess );
            System.out.println( "Organisation = " + org );
            System.out.println();
         }
         rs.close();
         stmt.close();
         c.close();
      } catch ( Exception e ) {
         System.err.println( e.getClass().getName()+": "+ e.getMessage() );
         System.exit(0);
      }
      System.out.println("Operation done successfully");
   }

```

## Delete Netbeans
```
/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package remove2;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.Statement;

/**
 *
 * @author HP
 */
public class Remove2 {

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        Connection c = null;
      Statement stmt = null;
      try {
         Class.forName("org.postgresql.Driver");
         c = DriverManager.getConnection("jdbc:postgresql://localhost:5432/prak2",
            "postgres", "1Abcdefgh");
         System.out.println("Opened database successfully");
         c.setAutoCommit(false);
            stmt= c.createStatement();
            
            String sql = "DELETE FROM STUDENTS where STUDENT_NAME = 'LEE KAI QI';";
            stmt.executeUpdate(sql);
            c.commit();
            
            ResultSet rs = stmt.executeQuery( "SELECT * FROM STUDENTS;" );
            
            while ( rs.next() ) {
                String matric = rs.getString("MATRIC_NO");
                String name = rs.getString("STUDENT_NAME");
                String sem = rs.getString("SEMESTER");
                String sess = rs.getString("SESSION");
                String org = rs.getString("ORGANISATION");
                System.out.println( "Matric No. = " + matric );
            System.out.println( "Name = " + name );
            System.out.println( "Semester = " + sem );
            System.out.println( "Session = " + sess );
            System.out.println( "Organisation = " + org );
            System.out.println();
         }
         rs.close();
         stmt.close();
         c.close();
        

   } catch (Exception e) {
         e.printStackTrace();
         System.err.println(e.getClass().getName()+": "+e.getMessage());
         System.exit(0);
      }

```

[Youtube](https://youtu.be/nf0ZeALzYq0)

Reference

Database UNF, 1NF, 2NF, 3NF https://www.studytonight.com/dbms/database-normalization.php