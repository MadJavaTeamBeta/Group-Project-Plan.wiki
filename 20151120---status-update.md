### 2015/11/20
###  Dave - Hey team Beta,
###  just making some notes regarding what Eric and I had last discussed in class, and get Mitch caught up, get some input...

It seems a little confusing to me, as it is; should be just a Restful webservice, like the client piece, but we still have the original validation object (not Restful?)  I need to understand this better, then reFactor a bit. 

What next?  Here's some suggestions to divide and conquer...

* Refactor a Restful EmailValidationService, add JSON, XML produces types to the this weekend or Monday night ?
* get the service hosted on OpenShift next week ?
* document our newer version (method calls etc), the user README.md ?

***

...from here, if anybody has suggestions (or time), wants to make it handle multiple emails, etc... at least we'd have a working version, hosted on OpenShift.   

***
### Sample call to validate email in my PlayerAddServlet.java, Here I'm editing an entry form:

```
        } else if (email == null || email.equals("")) {
            AddMessage = "Please enter missing email.";
            emailErr = true;
        //Now validate using WebService call, since email has passed as Not NULL or blank, call method passing email string
        } else if ( !webServiceEmailValidation.isValidEmail(email) ) {
            AddMessage = "Please enter valid email.";
            emailErr = true;

```
### Here's the current "Beta" version of EmailValidationRestTest, locally hosted :
```
package com.TennisApp.java;

import javax.ws.rs.client.*;
import javax.ws.rs.core.MediaType;
import java.util.Objects;


/**
 * Created by Dave on 11/19/2015.
 */
public class WebServiceEmailValidation {

    private Client client;
    private String REST_SERVICE_URL = "http://localhost:9998/test";
//    private static final String SUCCESS_RESULT="<result>success</result>";
//    private static final String PASS = "true";
//    private static final String FAIL = "false";

    private void init(){
        this.client = ClientBuilder.newClient();
    }

    /**
     * @param emailToTest
     * @return
     */
    public Boolean isValidEmail(String emailToTest) {

        init();
        Boolean returnValue;

        String callResponse = client
                .target(REST_SERVICE_URL)
                .path("/isEmailValid/{emailtest}")
                .resolveTemplate("emailtest", emailToTest)
                .request(MediaType.TEXT_PLAIN)
                .get(String.class);

        if (Objects.equals(callResponse, "true")) {
            returnValue = true;
        } else {
            returnValue = false;
        };

        return returnValue;
    }

}
```