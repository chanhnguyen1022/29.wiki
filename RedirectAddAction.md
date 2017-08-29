package java.roseindia.web.struts.action;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.apache.struts.action.Action;
import org.apache.struts.action.ActionForm;
import org.apache.struts.action.ActionForward;
import org.apache.struts.action.ActionMapping;
import java.roseindia.web.struts.form.*;
public class RedirectAddAction extends Action {
	public ActionForward execute(ActionMapping mapping, ActionForm form,
			HttpServletRequest request, HttpServletResponse response)
			throws Exception {
		EditForm editForm = new EditForm();
		request.setAttribute("editForm", editForm);
		/**
		 * Set user action is to add new customer
		 */
		request.setAttribute("action", "processAdd.do");
		/**
		 * Variables used for struts-congif page navigation. If the variable is
		 * add then struts-config will navigate to the edit.jsp page
		 */
		return mapping.findForward("add");

	}
}