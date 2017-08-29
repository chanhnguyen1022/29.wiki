
package java.roseindia.dao;

import java.sql.SQLException;

import java.util.List;

import java.roseindia.web.struts.form.CustomerForm;
import java.roseindia.web.struts.form.EditForm;
import java.roseindia.web.struts.form.SearchForm;

import org.springframework.dao.DataAccessException;


/**
 * @author Deepak Kumar
 *
 */
public interface SpringHibernateDAO {
	
	/**
	 * Retrieve all <code>true</code>/<code>false</code> from the datastore.
	 * @return a <code>true</code> or  <code>fasel</code>.
	 */
	public boolean checkUserLogin(String strUserName, String strPassword) throws DataAccessException,java.sql.SQLException;
	public List<CustomerForm> getAllcustomers(int index) throws DataAccessException,java.sql.SQLException;
	public int countCustomers() throws DataAccessException,SQLException ;
	public void deleted(int i) throws DataAccessException,SQLException;
	public boolean EditCustomer(EditForm ef)throws DataAccessException,SQLException;
	public boolean addCustomer(EditForm ac)throws DataAccessException,SQLException;
	public EditForm getEditForm(int userid)throws DataAccessException,SQLException;
	public int getPSNCDbyUsername(String customername)throws DataAccessException,SQLException;
	public List<CustomerForm> searchCustomers(SearchForm searchForm)throws DataAccessException,SQLException;
}

