CELADON GAME CORNER — STATIC HTML VERSION

OPEN LOCALLY
1. Extract this ZIP.
2. Keep index.html and the assets folder together.
3. Double-click index.html to open it in a modern browser.

CONTENTS
- index.html: the complete website (login, home, prize counter, staff archives, and logs pages).
- assets/images/: the original Celadon artwork.
- assets/files/rocket_login_audit_log.txt: the fictional audit log download.

IMPORTANT LIMITATION
The original Python/Flask version used a server-side SQLite database and a deliberately vulnerable SQL query. A standalone HTML file cannot run Python or SQLite on a server. This version recreates the website in HTML/CSS/JavaScript and includes a simple client-side login simulation for a local classroom demonstration. The simulated login is not a real SQL injection vulnerability, and it is not secure authentication. The page data and login logic can be viewed in the browser source. Do not use this static version as a real login system or publish it as a secure application.

To run a genuine database-backed SQL injection lab, the site needs a backend such as the original Python/Flask application, hosted only in a controlled lab environment.
