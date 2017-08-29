package java.roseindia.web.struts.action;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.apache.struts.action.Action;
import org.apache.struts.action.ActionForm;
import org.apache.struts.action.ActionForward;
import org.apache.struts.action.ActionMapping;

import roseindia.services.ServiceFinder;


public class CustomerAction extends Action {

	  public ActionForward execute(
	    ActionMapping mapping,
	    ActionForm form,
	    HttpServletRequest request,
	    HttpServletResponse response) throws Exception{

		  //Retrieve the DAO Reference
	  	  java.roseindia.dao.SpringHibernateDAO allcooljobsDAO = (java.roseindia.dao.SpringHibernateDAO) ServiceFinder.getContext(request)
	  		.getBean("SpringHibernateDao");
	  	  int index=0;
	  	  request.setAttribute("list",allcooljobsDAO.getAllcustomers(index));
	  	  request.setAttribute("all",allcooljobsDAO.countCustomers());
	  	  request.setAttribute("start",index);
	  	  return mapping.findForward("search");
	  }
	
}
