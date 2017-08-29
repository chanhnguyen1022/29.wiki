package java.roseindia.dao.hibernate;

import java.io.Serializable;
import java.sql.Timestamp;

import net.sourceforge.jtds.jdbc.DateTime;

public class MSTUSER implements Serializable {
    /**
	 * 
	 */
	private static final long serialVersionUID = 1L;
	private int PSN_CD;
    private String USERID;
    private String PASSWORD;
    private String USERNAME;
    private Timestamp DELETE_YMD;
    private DateTime INSERT_YMD;
    private int INSERT_PSN_YMD;
    private DateTime UPDATE_YMD;
    private int UPDATE_PSN_CD;
	public MSTUSER(int pSN_CD, String uSERID, String pASSWORD, String uSERNAME,
			Timestamp dELETE_YMD, DateTime iNSERT_YMD, int iNSERT_PSN_YMD,
			DateTime uPDATE_YMD, int uPDATE_PSN_CD) {
		super();
		PSN_CD = pSN_CD;
		USERID = uSERID;
		PASSWORD = pASSWORD;
		USERNAME = uSERNAME;
		DELETE_YMD = dELETE_YMD;
		INSERT_YMD = iNSERT_YMD;
		INSERT_PSN_YMD = iNSERT_PSN_YMD;
		UPDATE_YMD = uPDATE_YMD;
		UPDATE_PSN_CD = uPDATE_PSN_CD;
	}
	public int getPSN_CD() {
		return PSN_CD;
	}
	public void setPSN_CD(int pSN_CD) {
		this.PSN_CD = pSN_CD;
	}
	public String getUSERID() {
		return USERID;
	}
	public void setUSERID(String uSERID) {
		this.USERID = uSERID;
	}
	public String getPASSWORD() {
		return PASSWORD;
	}
	public void setPASSWORD(String pASSWORD) {
		this.PASSWORD = pASSWORD;
	}
	public String getUSERNAME() {
		return USERNAME;
	}
	public void setUSERNAME(String uSERNAME) {
		this.USERNAME = uSERNAME;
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
	public int getINSERT_PSN_YMD() {
		return INSERT_PSN_YMD;
	}
	public void setINSERT_PSN_YMD(int iNSERT_PSN_YMD) {
		this.INSERT_PSN_YMD = iNSERT_PSN_YMD;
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
    
		

}
