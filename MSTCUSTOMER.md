package java.roseindia.dao.hibernate;

import java.io.Serializable;
import java.sql.Timestamp;

import net.sourceforge.jtds.jdbc.DateTime;

public class MSTCUSTOMER implements Serializable {
	/**
	 * 
	 */
	private static final long serialVersionUID = 1L;
	private int CUSTOMER_ID;
	private String CUSTOMER_NAME;
	private String SEX;
	private String BIRTHDAY;
	private String EMAIL;
	private String ADDRESS;
	private Timestamp DELETE_YMD;
	private DateTime INSERT_YMD;
	private int INSERT_PSN_CD;
	private DateTime UPDATE_YMD;
	private int UPDATE_PSN_CD;
	public MSTCUSTOMER(int cUSTOMER_ID, String cUSTOMER_NAME, String sEX,
			String bIRTHDAY, String eMAIL, String aDDRESS,
			Timestamp dELETE_YMD, DateTime iNSERT_YMD, int iNSERT_PSN_CD,
			DateTime uPDATE_YMD, int uPDATE_PSN_CD) {
		super();
		CUSTOMER_ID = cUSTOMER_ID;
		CUSTOMER_NAME = cUSTOMER_NAME;
		SEX = sEX;
		BIRTHDAY = bIRTHDAY;
		EMAIL = eMAIL;
		ADDRESS = aDDRESS;
		DELETE_YMD = dELETE_YMD;
		INSERT_YMD = iNSERT_YMD;
		INSERT_PSN_CD = iNSERT_PSN_CD;
		UPDATE_YMD = uPDATE_YMD;
		UPDATE_PSN_CD = uPDATE_PSN_CD;
	}
	public int getCUSTOMER_ID() {
		return CUSTOMER_ID;
	}
	public void setCUSTOMER_ID(int cUSTOMER_ID) {
		this.CUSTOMER_ID = cUSTOMER_ID;
	}
	public String getCUSTOMER_NAME() {
		return CUSTOMER_NAME;
	}
	public void setCUSTOMER_NAME(String cUSTOMER_NAME) {
		this.CUSTOMER_NAME = cUSTOMER_NAME;
	}
	public String getSEX() {
		return SEX;
	}
	public void setSEX(String sEX) {
		this.SEX = sEX;
	}
	public String getBIRTHDAY() {
		return BIRTHDAY;
	}
	public void setBIRTHDAY(String bIRTHDAY) {
		this.BIRTHDAY = bIRTHDAY;
	}
	public String getEMAIL() {
		return EMAIL;
	}
	public void setEMAIL(String eMAIL) {
		this.EMAIL = eMAIL;
	}
	public String getADDRESS() {
		return ADDRESS;
	}
	public void setADDRESS(String aDDRESS) {
		this.ADDRESS = aDDRESS;
	}
	public Timestamp getDELETE_YMD() {
		return DELETE_YMD;
	}
	public void setDELETE_YMD(Timestamp dELETE_YMD) {
		this.DELETE_YMD = dELETE_YMD;
	}
	public DateTime getINSERT_YMD() {
		return INSERT_YMD;
	}
	public void setINSERT_YMD(DateTime iNSERT_YMD) {
		this.INSERT_YMD = iNSERT_YMD;
	}
	public int getINSERT_PSN_CD() {
		return INSERT_PSN_CD;
	}
	public void setINSERT_PSN_CD(int iNSERT_PSN_CD) {
		this.INSERT_PSN_CD = iNSERT_PSN_CD;
	}
	public DateTime getUPDATE_YMD() {
		return UPDATE_YMD;
	}
	public void setUPDATE_YMD(DateTime uPDATE_YMD) {
		this.UPDATE_YMD = uPDATE_YMD;
	}
	public int getUPDATE_PSN_CD() {
		return UPDATE_PSN_CD;
	}
	public void setUPDATE_PSN_CD(int uPDATE_PSN_CD) {
		this.UPDATE_PSN_CD = uPDATE_PSN_CD;
	}
	public static long getSerialversionuid() {
		return serialVersionUID;
	}
	
}
