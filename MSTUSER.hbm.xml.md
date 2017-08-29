<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE hibernate-mapping PUBLIC "-//Hibernate/Hibernate Mapping DTD//EN"
		"http://hibernate.sourceforge.net/hibernate-mapping-3.0.dtd">

<hibernate-mapping auto-import="true" default-lazy="false">

<class 
    name="java.roseindia.dao.hibernate.MSTUSER" 
    table="MSTUSER"
>

    <id
        name="PSN_CD"
        type="java.lang.Integer"
        column="PSN_CD"
    >
        <generator class="increment" />
    </id>

    <property
        name="USERID"
        type="java.lang.String"
        column="USERID"
        not-null="true"
        unique="true"
        length="8"
    />
    <property
        name="PASSWORD"
        type="java.lang.String"
        column="PASSWORD"
        not-null="true"
        length="8"
    />
    
     <property
        name="USERNAME"
        type="java.lang.String"
        column="USERNAME"
        not-null="true"
        length="40"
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
