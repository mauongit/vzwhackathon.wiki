DataDao.java
============================
package com.dao;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.HashMap;
import java.util.List;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

public class DataDao {
        private static Connection connection;
        private static List<HashMap<String, List<String>>> resultAddressList;
        private static List<HashMap<String, List<String>>> resultCityList;
		ArrayList<String> list = new ArrayList<String>();
		Character charArrayForIndexing[] = {'0', '1', '2', '3', '4', '5', '6',
				'7', '8', '9', 'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i',
				'j', 'k', 'l', 'm', 'n', 'o', 'p', 'q', 'r', 's', 't', 'u',
				'v', 'w', 'x', 'y', 'z'  };

        public DataDao() throws Exception {
        }

        public List <String> getFrameWork(HttpServletRequest request, HttpServletResponse response, String searchWord) {
        	try{
        
        PreparedStatement ps = null;
		 connection = (Connection) request.getServletContext().getAttribute("DBConnection");
		 @SuppressWarnings("unchecked")
		 List<HashMap<String, List<String>>> addressList = ((List<HashMap<String, List<String>>>) request.getServletContext().getAttribute("IndexedAddressData"));
		 resultAddressList =  addressList;
		
		 @SuppressWarnings("unchecked")
		 List<HashMap<String, List<String>>>  cityList = ((List<HashMap<String, List<String>>>) request.getServletContext().getAttribute("IndexedCityData"));
		 resultCityList =  cityList;
        try {
        	//int test =2;
        	if(Character.isDigit(searchWord.charAt(0))){
        		list.addAll(resultAddressList.get(Integer.parseInt(searchWord)).get(searchWord));
        		
        	}else{        	
        		
        		list.addAll(resultCityList.get(Arrays.asList(charArrayForIndexing).indexOf(searchWord.charAt(0))).get(searchWord));
        	/*if(searchWord.equals("1") || searchWord.equals("0")){
        		/*list.addAll(resultAddressList.get(0).get("0"));
        		list.addAll(resultAddressList.get(1).get("1"));
        		System.out.println("IF BLOCK");
        	}else{
        		
        	System.out.println("ELSE BLOCK");
        	
        	 ps = connection.prepareStatement("select * from store_locator_main WHERE address1  LIKE ?");
                ps.setString(1, searchWord + "%");
                //System.out.println(frameWork);
                //System.out.println(ps.toString());
                ResultSet rs = ps.executeQuery();
                while (rs.next()) {
    				list.add(rs.getString("address1"));
    				
                }	
    				
    				
                }*/
        }
        	} catch (Exception e) {
                System.out.println("Exception Occured in DataDao Class::: "+e.getMessage());
        }
        	}catch(Exception e){
        		e.printStackTrace();
        	}
		 System.out.println("Result List SIZE:: "+list.size());
        return list;
}
}

=====================================================================

DBConnectionManager.java
===============================================

package com.dao;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class DBConnectionManager {
	 
    private static Connection connection;
    public DBConnectionManager(){}
     
    public DBConnectionManager(String dbURL, String user, String pwd) throws ClassNotFoundException, SQLException{
        Class.forName("oracle.jdbc.xa.client.OracleXADataSource");
        connection = DriverManager.getConnection(dbURL, user, pwd);
    }
     
    public Connection getConnection(){
        return connection;
    }
}


============================================================



AppContextListener.java
====================


package com.servlet;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import javax.servlet.ServletContext;
import javax.servlet.ServletContextEvent;
import javax.servlet.ServletContextListener;
import javax.servlet.annotation.WebListener;

import com.dao.DBConnectionManager;

@WebListener
public class AppContextListener implements ServletContextListener {

	public void contextInitialized(ServletContextEvent servletContextEvent) {
		long start = System.currentTimeMillis();
		ServletContext ctx = servletContextEvent.getServletContext();

		// initialize DB Connection
		String dbURL = ctx.getInitParameter("dbURL");
		String user = ctx.getInitParameter("dbUser");
		String pwd = ctx.getInitParameter("dbPassword");

		try {
			DBConnectionManager connectionManager = new DBConnectionManager(
					dbURL, user, pwd);
			ctx.setAttribute("DBConnection", connectionManager.getConnection());
			System.out.println("TEST DB Connection initialized successfully.");
		} catch (ClassNotFoundException e) {
			e.printStackTrace();
		} catch (SQLException e) {
			e.printStackTrace();
		}
		
		int size = 0;
		PreparedStatement ps;
		ResultSet rs;

		List<Character> possibleCharsListArray = new ArrayList<Character>();
		Character arrayOfCharsGroups[] = { '0', '1', '2', '3', '4', '5', '6',
				'7', '8', '9', 'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i',
				'j', 'k', 'l', 'm', 'n', 'o', 'p', 'q', 'r', 's', 't', 'u',
				'v', 'w', 'x', 'y', 'z' };
		List<HashMap<String, List<String>>> finalAddressMapsList = new ArrayList<HashMap<String, List<String>>>();
		List<HashMap<String, List<String>>> finalCityMapsList = new ArrayList<HashMap<String, List<String>>>();
		
		possibleCharsListArray = Arrays.asList(arrayOfCharsGroups);

		try {
			for (int arrayIndex = 0; arrayIndex < possibleCharsListArray.size(); arrayIndex++) {
				Map<String, List<String>> indexedDataResultsMap = new HashMap<String, List<String>>();
				List<String> groupingAddressesList = new ArrayList<String>();
				Map<String, List<String>> indexedCityDataResultsMap = new HashMap<String, List<String>>();
				List<String> groupingCityList = new ArrayList<String>();
				if (Character.isDigit(possibleCharsListArray.get(arrayIndex))) {
					ps = ((Connection) ctx.getAttribute("DBConnection"))
							.prepareStatement("select address1 || ',     ' || city as address_city from store_locator_main where address1 like '"
									+ possibleCharsListArray.get(arrayIndex)
									+ "%' order by address1 asc");
					//select address1 || ',     ' || city as address_city from store_locator_main where address1 like '0%' order by address1 asc
					System.out.println("Digit QUERY ***** " +  possibleCharsListArray.get(arrayIndex));
					rs = ps.executeQuery();
					while (rs.next()) {
						size++;
						groupingAddressesList.add(rs.getString("address_city"));
						indexedDataResultsMap.put(String.valueOf(arrayIndex),
								groupingAddressesList);
					}
				} else {
					
					 ps = ((Connection) ctx.getAttribute("DBConnection"))
							.prepareStatement("select city || ',      ' || address1 as city_address from store_locator_main where (upper(city) like "
									+ "upper('"+(possibleCharsListArray
											.get(arrayIndex)) + "') || '%') OR (upper(address1) like upper('"+(possibleCharsListArray
													.get(arrayIndex))+"') || '%')");
					//select city || ',      ' || address1 as city_address from store_locator_main where (upper(city) like upper('z') || '%') OR (upper(address1) like upper('z') || '%')
					System.out.println("Char QUERY ***** " + possibleCharsListArray
							.get(arrayIndex));
					rs = ps.executeQuery();
					while (rs.next()) {
						size++;
						groupingCityList.add(rs.getString("city_address"));
						indexedCityDataResultsMap.put(String.valueOf(possibleCharsListArray
								.get(arrayIndex)),
								groupingCityList);
					}
				}

				finalAddressMapsList
						.add((HashMap<String, List<String>>) indexedDataResultsMap);
				finalCityMapsList
						.add((HashMap<String, List<String>>) indexedCityDataResultsMap);
				System.out.println("Data Population Completed");
				ctx.setAttribute("IndexedAddressData", finalAddressMapsList);
				ctx.setAttribute("IndexedCityData", finalCityMapsList);
			}
		} catch (SQLException e) {
			System.out.println("Exception Occured in ApplicationContextListener Class === "+e.getMessage());
		}
		long time = System.currentTimeMillis() - start;
		for (int i = 0; i < finalAddressMapsList.size(); i++) {
			for (String eachkey : finalAddressMapsList.get(i).keySet()) {
				System.out.println("SIZE OF EACH DIGIT ADDRESSES LIST++++++"
						+ finalAddressMapsList.get(i).get(eachkey).size());
			}
		}
		for (int i = 0; i < finalCityMapsList.size(); i++) {
			for (String eachkey : finalCityMapsList.get(i).keySet()) {
				System.out.println("SIZE OF EACH CHAR CITY LIST++++++"
						+ finalCityMapsList.get(i).get(eachkey).size());
			}
		}
		System.out.println("Total time took to startup : " + time);
	}

	public void contextDestroyed(ServletContextEvent servletContextEvent) {
		Connection con = (Connection) servletContextEvent.getServletContext()
				.getAttribute("DBConnection");
		servletContextEvent.getServletContext().setAttribute(
				"IndexedAddressData", null);
		servletContextEvent.getServletContext().setAttribute("IndexedCityData",
				null);
		try {
			con.close();
		} catch (SQLException e) {
			e.printStackTrace();
		}
	}

}

=============================================


Controller.java
==============================


package com.servlet;

import java.io.IOException;
import java.util.List;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.dao.DataDao;
import com.google.gson.Gson;

public class Controller extends HttpServlet {
	private static final long serialVersionUID = 1L;

	protected void doGet(HttpServletRequest request,
			HttpServletResponse response) throws ServletException, IOException {

		response.setContentType("application/json");
		try {
			String term = request.getParameter("term");
			DataDao dataDao = new DataDao();
			List<String> addressVOList = dataDao.getFrameWork(request,
					response, term);
			String searchList = new Gson().toJson(addressVOList);
			response.getWriter().write(searchList);
		} catch (Exception e) {
			System.err.println("Exception Occured in Controller === "+e.getMessage());
		}
	}
}

=======================================
index.jsp
=================================

<!DOCTYPE html>
<html>
<head>
<meta charset="ISO-8859-1">
<title>Autocomplete Application using Java and JQuery</title>
<script src="/AddressValidationProj/scripts/jquery.js"></script>
<script src="/AddressValidationProj/scripts/jquery-ui.js"></script>
<script src="/AddressValidationProj/scripts/autocompleter.js"></script>
<link rel="stylesheet" 
  href="/AddressValidationProj/css/jquery-ui.css">
<!-- User defied css -->
<link rel="stylesheet" href="/AddressValidationProj/css/style.css">

</head>
<body>
<img alt="verizon" src="/AddressValidationProj/images/vzw-logo-156-130-c.jpg">
<div class="header">
        <h2>Please type below to search and validate the address</h2>
</div>
<br />
<br />
<div class="search-container">
        <div class="ui-widget">
                <input type="text" id="search" name="search" class="text-field" />
        </div>
  		
</div>
</body>
</html>

=====================================
autocompleter.js
==============================
var cache = {};

$(document).ready(function() {
        $(function() {
                $("#search").autocomplete({     
                source : function(request, response) {
                	var term          = request.term.toLowerCase(),
                    element       = this.element,
                    cache         = this.element.data('autocompleteCache') || {},
                    foundInCache  = false;

                $.each(cache, function(key, data){
                	
                  if (term.indexOf(key) === 0 && data.length > 0) {
                	  /*var start = new Date().getTime();*/
                    var resultsArray =new Array();
                    $.each(data, function( index, value ) {
                   		if(value.toLowerCase().startsWith(term)){
                   			resultsArray.push(value);
                   		}
                   	});
                    response(resultsArray.slice(0,10));
                    foundInCache = true;
                    /*var end = new Date().getTime();
                    var time = end - start;
                    console.log('From Execution time: ' + time);*/
                    return;
                  }                  
                });
                  if (foundInCache) return;
                $.ajax({
                        url : "SearchController",
                        type : "GET",
                        data : {
                                term : request.term.charAt(0)
                        },
                        dataType : "json",
                        success : function(data) {
                        	cache[term.charAt(0)] = data;
                            element.data('autocompleteCache', cache);
                           /* var start = new Date().getTime();*/
                              var resultsArray =new Array();
                              $.each(data, function( index, value ) {
                             		if(value.toLowerCase().startsWith(term)){
                             			resultsArray.push(value);
                         			}

                             	});
                              response(resultsArray.slice(0,10));
                              foundInCache = true;
                              /*var end = new Date().getTime();
                              var time = end - start;
                              console.log('Initial Cache Execution time: ' + time);*/
                              return;     
                        }
                });
            }
        });
    });
});

========================
web.xml
======================

<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://java.sun.com/xml/ns/javaee" xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_3_0.xsd" id="WebApp_ID" version="3.0">
  <display-name>AddressValidationProj</display-name>
  <welcome-file-list>
   <welcome-file>index.jsp</welcome-file>
</welcome-file-list>
<context-param>
    <param-name>dbUser</param-name>
    <param-value>root</param-value>
  </context-param>
  <context-param>
    <param-name>dbPassword</param-name>
    <param-value>admin</param-value>
  </context-param>
  <context-param>
    <param-name>dbURL</param-name>
    <param-value>jdbc:mysql://localhost:3306/address_schema</param-value>
  </context-param>
<servlet>
  <servlet-name>SearchController</servlet-name>
<servlet-class>com.servlet.Controller</servlet-class>
</servlet>
<servlet-mapping>
  <servlet-name>SearchController</servlet-name>
  <url-pattern>/SearchController</url-pattern>
</servlet-mapping>
</web-app>



