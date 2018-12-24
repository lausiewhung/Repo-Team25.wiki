# # # CREATE TABLE
`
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
    

`