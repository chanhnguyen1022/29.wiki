package java.roseindia.web.struts.action;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.apache.struts.action.Action;
import org.apache.struts.action.ActionForm;
import org.apache.struts.action.ActionForward;
import org.apache.struts.action.ActionMapping;

import roseindia.services.ServiceFinder;
public class PaginateAction extends Action {
	public ActionForward execute(ActionMapping mapping, ActionForm form,
			HttpServletRequest request, HttpServletResponse response)
			throws Exception {
		java.roseindia.dao.SpringHibernateDAO springHibernateDAO = (java.roseindia.dao.SpringHibernateDAO) ServiceFinder.getContext(request)
		  		.getBean("SpringHibernateDao");
		int start = Integer.parseInt(request.getParameter("start"));
		request.setAttribute("list", springHibernateDAO.getAllcustomers(start));
		request.setAttribute("start", start);
		request.setAttribute("all", springHibernateDAO.countCustomers());
		return mapping.findForward("page");
	}
}
