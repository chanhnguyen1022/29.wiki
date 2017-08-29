<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE hibernate-mapping PUBLIC "-//Hibernate/Hibernate Mapping DTD//EN"
		"http://hibernate.sourceforge.net/hibernate-mapping-3.0.dtd">

<hibernate-mapping auto-import="true" default-lazy="false">

<class 
    name="java.roseindia.dao.hibernate.MSTCUSTOMER" 
    table="MSTCUSTOMER"
>

    <id
        name="CUSTOMER_ID"
        type="java.lang.Integer"
        column="CUSTOMER_ID"
    >
        <generator class="increment" />
    </id>

    <property
        name="CUSTOMER_NAME"
        type="java.lang.String"
        column="CUSTOMER_NAME"
        not-null="true"
        unique="false"
        length="50"
    />
    <property
        name="SEX"
        type="java.lang.String"
        column="SEX"
        not-null="true"
        length="1"
    />
    
     <property
        name="BIRTHDAY"
        type="java.lang.String"
        column="BIRTHDAY"
        not-null="true"
        length="15"
    />
     
     <property
        name="EMAIL"
        type="java.lang.String"
        column="EMAIL"
        not-null="true"
        length="40"
    />
     
     <property
        name="ADDRESS"
        type="java.lang.String"
        column="ADDRESS"
        not-null="true"
        length="256"
    />
    <property
        name="DELETE_YMD"
        type="java.sql.Timestamp"
        column="DELETE_YMD"
        not-null="false"
    />

  <property
        name="INSERT_YMD"
        type="java.sql.Date"
        column="INSERT_YMD"
        not-null="false"
    />
   <property
        name="INSERT_PSN_CD"
        type="int"
        column="INSERT_PSN_CD"
        not-null="true"
        length="5"
    />
     <property
        name="UPDATE_YMD"
        type="java.sql.Date"
        column="UPDATE_YMD"
        not-null="false"
      />
  <property
        name="UPDATE_PSN_CD"
        type="int"
        column="UPDATE_PSN_CD"
        not-null="false"
        length="5"
    />
</class>
</hibernate-mapping>
