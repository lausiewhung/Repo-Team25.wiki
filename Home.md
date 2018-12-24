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


```
```
```
```
```
```
```
```
```
```
```
```
```
```
```
```
```
```
```
```
```
```
```
```