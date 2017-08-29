package java.roseindia.web.struts.form;

import org.apache.struts.action.ActionForm;

public class SearchForm extends ActionForm {
	/**
	 * 
	 */
	private static final long serialVersionUID = 1L;
	/**
	 * Contain CustomerName,sex,birthDayStart,birthDayEnd set same name as
	 * login.jsp, and generate a get / set for it. Generates a constructor that
	 * accepts CustomerName,sex,birthDayStart,birthDayEnd parameters
	 */
	private String customer_Name;
	private String sex;
	private String birthDayStart;
	private String birthDayEnd;
	/**
	 * @return value Customer_Name
	 */
	public String getCustomer_Name() {
		return customer_Name;
	}
	/**
	 * Pass values 窶銀�to variables customer_Name.
	 */
	public void setCustomer_Name(String customer_Name) {
		this.customer_Name = customer_Name;
	}
	/**
	 * @return value sex
	 */
	public String getSex() {
		return sex;
	}
	/**
	 * Pass values 窶銀�to variables sex.
	 */
	public void setSex(String sex) {
		this.sex = sex;
	}
	/**
	 * @return value birthDayStart
	 */
	public String getBirthDayStart() {
		return birthDayStart;
	}
	/**
	 * Pass values 窶銀�to variables birthDayStart.
	 */
	public void setBirthDayStart(String birthDayStart) {
		this.birthDayStart = birthDayStart;
	}
	/**
	 * @return value birthDayEnd
	 */
	public String getBirthDayEnd() {
		return birthDayEnd;
	}
	/**
	 * Pass values 窶銀�to variables birthDayEnd.
	 */
	public void setBirthDayEnd(String birthDayEnd) {
		this.birthDayEnd = birthDayEnd;
	}
	@Override
	public String toString() {
		return "SearchForm [customer_Name=" + customer_Name + ", sex=" + sex
				+ ", birthDayStart=" + birthDayStart + ", birthDayEnd="
				+ birthDayEnd + "]";
	}
}