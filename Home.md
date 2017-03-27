# Request context example
Following is a simple request context example (for illustration purposes only)

```java
/**
 * Simple context ... relying on the fact that a session id is present or not
 */
@RequestScoped
public class MyRequestContext extends BaseRequestContext {

	public static final String SESSION_HEADER = "X-Session-Id"; // some custom header ... 

	private final String session; // holds session id

	@Inject
	public TestRequestContext(HttpServletRequest servletRequest) {

		super(servletRequest);
  
		// fill up session from request header
		session = RequestUtils.getHeader(servletRequest, SESSION_HEADER);
	}

	/**
	 * @return user making the request or null if not known
	 */
	@Override
	public Principal getUserPrincipal() {

		return () -> session;
	}

	/**
	 * Checks if user is in role
	 *
	 * @param role
	 * @return true session is present, role parameter is ignored ... 
	 */
	@Override
	public boolean isUserInRole(String role) {

		return session != null;
	}

	/**
	 * @return true if session is present, false otherwise
	 */
	@Override
	public boolean isSecure() {

		return session != null;
	}

	@Override
	public String getAuthenticationScheme() {

		return null;
	}

	public String getSession() {

		return session;
	}
}
```
