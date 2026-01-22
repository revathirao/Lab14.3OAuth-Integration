## Reflection

1. CSRF and the state Parameter: In your own words, explain how an attacker could perform a Cross-Site Request Forgery (CSRF) attack on an OAuth flow. How does using the state parameter, as recommended, prevent this specific attack?

A Cross-Site Request Forgery (CSRF) attack in an OAuth flow happens when an attacker tricks a user into performing an action they didn’t intend, such as logging in or authorizing access. For example, an attacker could send a user a malicious link that looks like a legitimate “Login with Google” request. If the user clicks it, the OAuth server sends the authorization code to the attacker instead of the user’s app, allowing the attacker to potentially access the user’s account or data.

The state parameter prevents this attack by acting as a secret token that your app generates and includes in the OAuth request. When the OAuth server redirects the user back to your app, it returns this state value. The app then verifies that the returned state matches the one it originally sent. If the values don’t match, the request is rejected. This ensures that only legitimate login requests initiated by the app itself are accepted, blocking attackers from tricking users with forged requests.

2. Redirect URI Attacks: The article mentions that validating a redirect_uri by simply checking the domain or allowing subdomains is a common mistake. Describe a hypothetical scenario where a “leaky” redirect_uri validation (e.g., one that allows any path on a valid domain) could be exploited to steal an authorization code.

A redirect URI attack can occur when an OAuth implementation validates only the domain of the redirect URI and allows any path on that domain. For example, suppose an application allows any redirect URI that starts with https://myapp.com/ without checking the full path. An attacker could take advantage of this by creating a malicious page such as https://myapp.com/evil or finding an existing page on the site that can capture URL parameters.

The attacker then initiates an OAuth login request and sets the redirect URI to this malicious path. When a user successfully logs in through the OAuth provider, the authorization server redirects the user to the attacker-controlled page along with the authorization code in the URL. Because the page is on a “trusted” domain, the application accepts it, but the attacker can now read and steal the authorization code. The attacker can then exchange this code for an access token and gain unauthorized access to the user’s account.

This scenario shows why redirect URIs must be validated exactly, including the full path, rather than allowing broad patterns or wildcard paths.

3. User Experience vs. Security: Adding a third-party login option like “Login with Google” is a significant user experience improvement. However, it also introduces complexity and new potential security risks. Based on the article and your own thoughts, describe one key trade-off a development team must consider when deciding to implement OAuth. (For example, think about the balance between convenience for the user and the responsibility of the application to protect user data).

Adding a third-party login option like “Login with Google” greatly improves user experience because it allows users to sign in quickly without creating a new password, reducing friction and making the app more attractive. However, this convenience comes with important security trade-offs. Implementing OAuth correctly requires careful handling of tokens, strict validation of redirect URIs, and protection against attacks like CSRF. If the development team makes even small mistakes, attackers could steal authorization codes or access sensitive user data.

The key trade-off is therefore between user convenience and application security responsibility. While OAuth simplifies login for users, it shifts a significant burden to the developers to ensure the integration is secure. The team must weigh the benefits of faster, easier login against the risks and complexity of securely managing OAuth flows, verifying redirect URIs, handling tokens safely, and protecting users from potential attacks.
