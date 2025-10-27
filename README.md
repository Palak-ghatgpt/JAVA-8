CREATE DATABASE attendance_db;
USE attendance_db;

CREATE TABLE students (
    student_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE attendance (
    attendance_id INT AUTO_INCREMENT PRIMARY KEY,
    student_id INT NOT NULL,
    attendance_date DATE NOT NULL,
    status ENUM('Present','Absent') NOT NULL,
    FOREIGN KEY (student_id) REFERENCES students(student_id)
);
package com.example.dao;

import java.sql.*;
import java.util.*;

public class AttendanceDAO {
    private String jdbcURL = "jdbc:mysql://localhost:3306/attendance_db";
    private String jdbcUsername = "root";
    private String jdbcPassword = "password";

    private static final String INSERT_ATTENDANCE_SQL =
        "INSERT INTO attendance (student_id, attendance_date, status) VALUES (?, ?, ?);";

    public AttendanceDAO() {
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
        } catch (ClassNotFoundException e) {
            e.printStackTrace();
        }
    }

    protected Connection getConnection() throws SQLException {
        return DriverManager.getConnection(jdbcURL, jdbcUsername, jdbcPassword);
    }

    public void markAttendance(int studentId, Date date, String status) throws SQLException {
        try (Connection connection = getConnection();
             PreparedStatement statement = connection.prepareStatement(INSERT_ATTENDANCE_SQL)) {
            statement.setInt(1, studentId);
            statement.setDate(2, new java.sql.Date(date.getTime()));
            statement.setString(3, status);
            statement.executeUpdate();
        }
    }

    public List<AttendanceRecord> getAllAttendance() throws SQLException {
        String query = "SELECT a.attendance_id, s.name, a.attendance_date, a.status " +
                       "FROM attendance a JOIN students s ON a.student_id = s.student_id " +
                       "ORDER BY a.attendance_date DESC";
        List<AttendanceRecord> list = new ArrayList<>();
        try (Connection connection = getConnection();
             PreparedStatement statement = connection.prepareStatement(query);
             ResultSet rs = statement.executeQuery()) {
            while (rs.next()) {
                AttendanceRecord rec = new AttendanceRecord();
                rec.setAttendanceId(rs.getInt("attendance_id"));
                rec.setStudentName(rs.getString("name"));
                rec.setDate(rs.getDate("attendance_date"));
                rec.setStatus(rs.getString("status"));
                list.add(rec);
            }
        }
        return list;
    }
}
package com.example.dao;

import java.util.Date;

public class AttendanceRecord {
    private int attendanceId;
    private String studentName;
    private Date date;
    private String status;

    // getters and setters
    public int getAttendanceId() { return attendanceId; }
    public void setAttendanceId(int id) { this.attendanceId = id; }
    public String getStudentName() { return studentName; }
    public void setStudentName(String name) { this.studentName = name; }
    public Date getDate() { return date; }
    public void setDate(Date d) { this.date = d; }
    public String getStatus() { return status; }
    public void setStatus(String s) { this.status = s; }
}
package com.example.servlet;

import com.example.dao.AttendanceDAO;
import com.example.dao.AttendanceRecord;

import javax.servlet.*;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.*;
import java.io.IOException;
import java.sql.SQLException;
import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.List;

@WebServlet("/attendance")
public class AttendanceServlet extends HttpServlet {
    private AttendanceDAO attendanceDAO;

    @Override
    public void init() {
        attendanceDAO = new AttendanceDAO();
    }

    @Override
    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        String studentIdStr = request.getParameter("studentId");
        String status = request.getParameter("status");

        try {
            int studentId = Integer.parseInt(studentIdStr);
            Date date = new Date();  // today
            attendanceDAO.markAttendance(studentId, date, status);
        } catch (SQLException e) {
            throw new ServletException(e);
        }

        response.sendRedirect(request.getContextPath() + "/attendanceList");
    }

    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        // list attendance records
        try {
            List<AttendanceRecord> list = attendanceDAO.getAllAttendance();
            request.setAttribute("attendanceList", list);
            RequestDispatcher dispatcher = request.getRequestDispatcher("attendanceList.jsp");
            dispatcher.forward(request, response);
        } catch (SQLException e) {
            throw new ServletException(e);
        }
    }
}
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<html>
<head>
    <title>Mark Attendance</title>
</head>
<body>
<h2>Mark Attendance</h2>

<form action="attendance" method="post">
    <label>Student ID:</label>
    <input type="text" name="studentId" required /><br/><br/>
    <label>Status:</label>
    <select name="status">
        <option value="Present">Present</option>
        <option value="Absent">Absent</option>
    </select><br/><br/>
    <input type="submit" value="Submit" />
</form>

<p><a href="attendance">View Attendance List</a></p>

</body>
</html>
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<%@ page import="java.util.List" %>
<%@ page import="com.example.dao.AttendanceRecord" %>
<html>
<head>
    <title>Attendance List</title>
</head>
<body>
<h2>Attendance Records</h2>

<table border="1" cellpadding="5">
    <tr>
        <th>ID</th>
        <th>Student Name</th>
        <th>Date</th>
        <th>Status</th>
    </tr>

    <%
        List<AttendanceRecord> list = (List<AttendanceRecord>) request.getAttribute("attendanceList");
        if (list != null) {
            for (AttendanceRecord rec : list) {
    %>
    <tr>
        <td><%= rec.getAttendanceId() %></td>
        <td><%= rec.getStudentName() %></td>
        <td><%= rec.getDate() %></td>
        <td><%= rec.getStatus() %></td>
    </tr>
    <%
            }
        }
    %>
</table>

<p><a href="attendanceForm.jsp">Mark Another Attendance</a></p>

</body>
</html>
<web-app …>
    <servlet>
        <servlet-name>AttendanceServlet</servlet-name>
        <servlet-class>com.example.servlet.AttendanceServlet</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>AttendanceServlet</servlet-name>
        <url-pattern>/attendance</url-pattern>
    </servlet-mapping>
</web-app>
