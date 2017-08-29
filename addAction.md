package java.roseindia.web.struts.action;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.HttpSession;

import org.apache.struts.action.Action;
import org.apache.struts.action.ActionForm;
import org.apache.struts.action.ActionForward;
import org.apache.struts.action.ActionMapping;

import roseindia.services.ServiceFinder;


import java.roseindia.web.struts.form.*;
public class addAction extends Action {
	public ActionForward execute(ActionMapping mapping, ActionForm form,
			HttpServletRequest request, HttpServletResponse response)
			throws Exception {
		/**
		 * Session is the method used to manage the session between the user and
		 * the system.
		 */
		HttpSession session = request.getSession();
		java.roseindia.dao.SpringHibernateDAO springHibernateDAO = (java.roseindia.dao.SpringHibernateDAO) ServiceFinder.getContext(request)
		  		.getBean("SpringHibernateDao");
		String name = (String) session.getAttribute("username");
		/**
		 * Here we have derived the fields from the client side by forcing the
		 * Action Form to the EditForm and using it to retrieve the
		 * corresponding fields.
		 */
		EditForm editForm = (EditForm) form;
		int PSN_CD = springHibernateDAO.getPSNCDbyUsername(name);
		editForm.setInsertPSN(PSN_CD);
		/**
		 * Taking the value, the return result of the addCustomer method has
		 * been initialized in the CustomerDAO class, the attribute values 窶銀�are
		 * set and get in the EditForm class.
		 */
		springHibernateDAO.addCustomer(editForm);
		/**
		 * Variables used for struts-congif page navigation. If the variable is
		 * result then struts-config will navigate to the search.jsp page
		 */
		return mapping.findForward("result");
	}
}