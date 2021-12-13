# Retrieving and using attributes

The attributes in the SAML assertion are available within Spring:

[AttributeReportercontroller.java](https://github.com/jim-reespotter/SpringBootSAML/blob/BasicSAML/src/main/java/stuff/things/SprintBootSAML/AttributeReporterController.java):
```
@RestController
public class AttributeReporterController {
    
    @GetMapping("/attributes")
	public String getAttributes(@AuthenticationPrincipal Saml2AuthenticatedPrincipal principal) {
		String result = "<h3>Details<h3>\n";
        result += "Name: " + principal.getName() + "<br/>\n";
        result += "sp entityID: " + principal.getRelyingPartyRegistrationId() + "<br/>\n";

        result += "Attributes:<br/>\n";
        for (String attName : principal.getAttributes().keySet()) {
            result += attName+": " + principal.getAttributes().get(attName)+"<br/>\n";
        }
	return result;
    }
}

```
See [Saml2AuthenticatedPrincipal JavaDocs](https://javadoc.io/doc/org.springframework.security/spring-security-saml2-service-provider/latest/org/springframework/security/saml2/provider/service/authentication/DefaultSaml2AuthenticatedPrincipal.html)

Re-run the app, browse to http://localhost:8080, login, got to http://localhost:8080/attributes

You can the process these attributes into session attributes within the HttpSession.