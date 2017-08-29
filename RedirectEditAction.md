package java.roseindia.web.struts.action;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.apache.struts.action.Action;
import org.apache.struts.action.ActionForm;
import org.apache.struts.action.ActionForward;
import org.apache.struts.action.ActionMapping;

import roseindia.services.ServiceFinder;

import java.roseindia.web.struts.form.*;
public class RedirectEditAction extends Action {
	public ActionForward execute(ActionMapping mapping, ActionForm form,
			HttpServletRequest request, HttpServletResponse response)
			throws Exception {
		java.roseindia.dao.SpringHibernateDAO springHibernateDAO = (java.roseindia.dao.SpringHibernateDAO) ServiceFinder.getContext(request)
		  		.getBean("SpringHibernateDao");
		int id = Integer.parseInt(request.getParameter("id"));
		EditForm editForm = springHibernateDAO.getEditForm(id);
		request.setAttribute("editForm", editForm);
		/**
		 * The user action set is the editcustomer projected into the userid
		 * user option.
		 */
		request.setAttribute("action", "processEdit.do?id=" + id);
		/**
		 * Variables used for struts-congif page navigation. If the variable is
		 * edit then struts-config will navigate to the edit.jsp page
		 */
		return mapping.findForward("edit");

	}
}