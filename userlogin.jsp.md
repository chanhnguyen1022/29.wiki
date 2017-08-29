<%@ taglib uri="/tags/struts-bean" prefix="bean" %>
<%@ taglib uri="/tags/struts-html" prefix="html" %>
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<html:html locale="true">
<head>
	<title><bean:message key="welcome.title"/></title>


	<html:base/>
<SCRIPT LANGUAGE=javascript>
function validateForm(formObj){
	if(formObj.userid.value.length==0){
		alert("ユーザーIDを入力してください。");
		formObj.userid.focus();
		return false;
		}
	if(formObj.password.value.length==0){
		alert("パスワードを入力してください。");
		formObj.password.focus();
		return false;
		}
}
//-->
</SCRIPT>
</head>
<body bgcolor="#2EFEF7">
<div>
	<table >
		<tr>
			<td ><h1 style="color: red;">Training</h1></td>
		</tr>
	</table>
	</div>
 <hr>
	<h2><p>Login</p></h2>
			 <td><html:form action="/userlogin" method="post" onsubmit="return validateForm(this);">
							  <table cellpadding="15" width="15%" class="signup" style="margin-left:30%;margin-top:5%;">
				<tr>
					<td align="center" colspan="2"><font size="5" color="#000080;"><h2>LOGIN</h2></font><br>
					<font color="red"><html:errors /></td>
				</tr>

				<tr align="center">
					<td><b>User Id:</b></td>
				<td width="10%"><html:text property="userid" size="30"
							maxlength="30"/></td>
				</tr>
				<tr align="center">
					<td><b>Password:</b></td>
					<td><html:password property="password" size="30"
							maxlength="30"/></td>
				</tr>

				<tr>
					<td align="center"><html:submit>Login</html:submit></td>
					<td align="center" id="reset"><html:reset>Clear</html:reset></td>
				</tr>

			</table>
			</table>
</div>
		<hr  style="margin-top: 15%;">
		<div id="footer">
			<label>Copy right@ 2000-2008 FUJINET, All Rights Reserved.</label>

		</div>
						</html:form>
					</td>
					
				<!--	
			</tr>
		</table>
     </td> -->
	 </tr>
</table>

</center>
<body>
</html:html>