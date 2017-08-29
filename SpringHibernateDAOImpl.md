/*
 * Created on Aug 5, 2005
 *
 * To change the template for this generated file go to
 * Window - Preferences - Java - Code Generation - Code and Comments
 */
package java.roseindia.dao;

import java.util.*;


import org.springframework.dao.DataAccessException;
import org.springframework.orm.hibernate3.support.HibernateDaoSupport;




//Java Imports
import java.roseindia.web.struts.form.CustomerForm;
import java.roseindia.web.struts.form.EditForm;
import java.roseindia.web.struts.form.SearchForm;
import java.sql.*;
import java.util.Date;


public class SpringHibernateDAOImpl extends HibernateDaoSupport implements
		SpringHibernateDAO {

	private final int LIMIT = 5;
	private boolean check = false;
//check admin login 

	public boolean checkUserLogin(String strUSERID, String strPASSWORD) throws DataAccessException,java.sql.SQLException{
		boolean valid = false;
		Connection conn = this.getSession().connection();
		//Write jdbc code to validate the user against database
		Statement smt = conn.createStatement();
		ResultSet rs;
		//write select query for checking password 
		
		String query="select id from MSTUSER where USERID='"+strUSERID+"' and PASSWORD='"+strPASSWORD+"'";
		rs=smt.executeQuery(query);
		
		if(rs.next()== true){
			valid=true;
			
		}else{
			valid=false;
		}
		
		smt.close();
		rs.close();
		conn.close();
		
		return valid;
}

public List<CustomerForm> getAllcustomers(int index) {
	List<CustomerForm> customers = new ArrayList<CustomerForm>();
	try {
		
		String query = "SELECT * FROM ( SELECT *, ROW_NUMBER() OVER (ORDER BY CUSTOMER_ID) as row FROM MSTCUSTOMER ) a WHERE row > ? and row <= ?";
		ResultSet rs;
		Connection conn = this.getSession().connection();
		PreparedStatement ps=conn.prepareStatement(query);

		int start = index * LIMIT;
		ps.setInt(1,start);
		int end = start + LIMIT;
		ps.setInt(2, end);
		rs=ps.executeQuery();
		while (rs.next()){
			CustomerForm customer=new CustomerForm();
			customer.setCustomer_Id(rs.getInt("CUSTOMER_ID"));
			customer.setCustomer_Name(rs.getString("CUSTOMER_NAME"));
			customer.setSex(rs.getString("SEX"));
			customer.setBirthDay(rs.getString("BIRTHDAY"));
			customer.setAddress(rs.getString("ADDRESS"));
			customers.add(customer);
		}
	}catch (Exception e) {
		// TODO: handle exception
		e.printStackTrace();
	}
	return customers;
}

public int countCustomers() throws SQLException {
	int count = 0;
	String sql="SELECT Count(CUSTOMER_ID) FROM MSTCUSTOMER";
	Connection conn = this.getSession().connection();
	Statement smt = conn.createStatement();
	ResultSet rs;
	rs=smt.executeQuery(sql);
	while (rs.next()) {
		count = rs.getInt(1);
	}
	return count;
}
public void deleted(int i) throws SQLException {
	Connection conn = this.getSession().connection();
	Statement smt = conn.createStatement();
	smt.executeUpdate("DELETE FROM MSTCUSTOMER WHERE CUSTOMER_ID=" + i);	
}
public boolean EditCustomer(EditForm ef) {
	String sql = "UPDATE MSTCUSTOMER SET" + " CUSTOMER_NAME=?, SEX=?, BIRTHDAY=?, "
			+ "ADDRESS=?, EMAIL=?, INSERT_YMD=?, INSERT_PSN_CD=?," + " UPDATE_PSN_CD=? WHERE CUSTOMER_ID=?";
	Connection conn = this.getSession().connection();
	PreparedStatement ps;
	try {
		ps = conn.prepareStatement(sql);
		ps.setString(1, ef.getCustomerName());
		ps.setString(2, ef.getSex());
		ps.setString(3, ef.getBirthDay());
		ps.setString(4, ef.getAddress());
		ps.setString(5, ef.getEmail());
		ps.setDate(6, new java.sql.Date(new Date().getTime()));
		ps.setInt(7, ef.getInsertPSN());
		ps.setInt(8, ef.getUpdatePSN());
		ps.setInt(9, ef.getUserid());
		int i = ps.executeUpdate();
		if (i > 0) {
			check = true;
		}
	} catch (Exception e) {
		e.printStackTrace();
	}

	return check;
}
public boolean addCustomer(EditForm ac) throws SQLException {
	String sql = "INSERT INTO MSTCUSTOMER (CUSTOMER_NAME,SEX,BIRTHDAY,ADDRESS,EMAIL,INSERT_YMD,INSERT_PSN_CD,UPDATE_PSN_CD) VALUES (?,?,?,?,?,?,?,?)";
	Connection conn = this.getSession().connection();
	PreparedStatement ud;
	try {
		ud = conn.prepareStatement(sql);
		ud.setString(1, ac.getCustomerName());
		ud.setString(2, ac.getSex());
		ud.setString(3, ac.getBirthDay());
		ud.setString(4, ac.getAddress());
		ud.setString(5, ac.getEmail());
		ud.setDate(6, new java.sql.Date(new Date().getTime()));
		ud.setInt(7, ac.getInsertPSN());
		ud.setInt(8, ac.getUpdatePSN());
		int executeUpdate = ud.executeUpdate();
		if (executeUpdate > 0) {
			check = true;
		}
	} catch (Exception e) {
		e.printStackTrace();
	}
	return check;
}
public EditForm getEditForm(int userid) throws SQLException {
	String get = "SELECT*FROM MSTCUSTOMER WHERE CUSTOMER_ID= '" + userid + "'";
	Connection conn = this.getSession().connection();
	Statement statement = conn.createStatement();
	ResultSet rs = statement.executeQuery(get);
	EditForm editForm = new EditForm();
	while (rs.next()) {
		editForm.setUserid(rs.getInt("CUSTOMER_ID"));
		editForm.setCustomerName(rs.getString("CUSTOMER_NAME"));
		editForm.setSex(rs.getString("SEX"));
		editForm.setBirthDay(rs.getString("BIRTHDAY"));
		editForm.setAddress(rs.getString("ADDRESS"));
		editForm.setEmail(rs.getString("EMAIL"));
	}
	return editForm;
}
public int getPSNCDbyUsername(String customername) throws SQLException {
	String get = "SELECT*FROM MSTUSER WHERE USERID = '" + customername + "'";	
	Connection conn = this.getSession().connection();
	Statement statement = conn.createStatement();
	ResultSet rs = statement.executeQuery(get);
	rs.next();
	return rs.getInt("PSN_CD");
}

public List<CustomerForm> searchCustomers(SearchForm searchForm) {
	List<CustomerForm> customers = new ArrayList<CustomerForm>();
	StringBuffer query = new StringBuffer();
	System.out.println(searchForm.getCustomer_Name());
	query.append("SELECT * FROM MSTCUSTOMER WHERE SEX = '"+searchForm.getSex()+"'");
	if(searchForm.getCustomer_Name() != null){
		query.append(" AND CUSTOMER_NAME LIKE '%"+searchForm.getCustomer_Name()+"%'");
	}
	if(searchForm.getBirthDayStart().length() != 0){
		query.append(" AND CONVERT(date, BIRTHDAY) BETWEEN '"+searchForm.getBirthDayStart()+"'");
	}
	if(searchForm.getBirthDayEnd().length() != 0){
		query.append(" AND '"+searchForm.getBirthDayEnd()+"'");
	}
	System.out.println(query.toString());
	try {
		Connection conn = this.getSession().connection();
		Statement statement = conn.createStatement();
		ResultSet rs = statement.executeQuery(query.toString());
		while (rs.next()) {
			CustomerForm customer = new CustomerForm();
			customer.setCustomer_Id(rs.getInt("CUSTOMER_ID"));
			customer.setCustomer_Name(rs.getString("CUSTOMER_NAME"));
			customer.setSex(rs.getString("SEX"));
			customer.setBirthDay(rs.getString("BIRTHDAY"));
			customer.setAddress(rs.getString("ADDRESS"));
			customers.add(customer);
		}
	} catch (Exception e) {
		e.printStackTrace();
	}
	return customers;
}
public int getUserId(String strUSERID) throws DataAccessException,java.sql.SQLException{
	
	Connection conn = this.getSession().connection();
	//Write jdbc code to validate the user against database
	Statement smt = conn.createStatement();
	ResultSet rs;
	//write select query for checking password 
	
	String query="select id from MSTUSER where USERID='"+strUSERID+"'";
	rs=smt.executeQuery(query);
	rs.next();
	
	int id=rs.getInt("id");
	
	
	smt.close();
	rs.close();
	conn.close();
	return id;
}
}
