package java.roseindia.web.struts.action;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.apache.struts.action.*;

import roseindia.services.ServiceFinder;

import java.roseindia.web.struts.form.*;
import java.util.List;
public class SearchAction extends Action {
	public ActionForward execute(ActionMapping mapping, ActionForm form, HttpServletRequest request,
			HttpServletResponse response) throws Exception {
		/**
		 * Here we have derived the fields from the client side by forcing the
		 * Action Form to the SearchForm and using it to retrieve the
		 * corresponding fields.
		 */
		SearchForm searchForm = (SearchForm) form;
		java.roseindia.dao.SpringHibernateDAO springHibernateDAO = (java.roseindia.dao.SpringHibernateDAO) ServiceFinder.getContext(request)
			  		.getBean("SpringHibernateDao");
		/**
		 * Returns the result of the customer list after the search. The search
		 * method was initialized in the SearchDAO class
		 */
		List<CustomerForm> list = springHibernateDAO.searchCustomers(searchForm);
		request.setAttribute("list", list);
		request.setAttribute("start", 0);
		request.setAttribute("all", 0);
		/**
		 * Variables used for struts-congif page navigation. If the variable is
		 * result then struts-config will navigate to the search.jsp page
		 */
		return mapping.findForward("result");
	}
}
