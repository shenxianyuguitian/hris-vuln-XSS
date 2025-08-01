# hris-vuln-XSS


#Vulnerability Advisory & Exploit

##Affected Version

  HR Integrated System (insert-and-view component)

##Vulnerability Type

  Stored Cross-Site Scripting (Stored XSS) in insert-and-view/action.php

##Advisory (Recommendations)

  Implement proper HTML entity encoding or escaping (e.g., using htmlspecialchars() in PHP) when rendering user inputs.

  Validate and sanitize all user-controlled inputs rigorously.

  Employ Content Security Policy (CSP) to mitigate potential XSS risks.
  
##Proof-of-Concept (Exploit)

  POST payload example:

    content=<script>alert('XSS')</script>

##Exploit Steps:

1.Navigate to the comment submission form.

2.Intercept or directly submit the POST request with the malicious payload.

3.The payload is stored in the database.

4.When the affected page is visited, the script is executed, demonstrating a successful XSS attack.

