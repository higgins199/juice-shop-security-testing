# Security & Performance Testing Report — OWASP Juice Shop

Manual security testing and a k6 load test performed against a locally-run instance of OWASP Juice Shop (v20.5.0), a deliberately vulnerable training application.

## Summary

| # | Finding | Severity |
|---|---|---|
| 1 | Directory listing exposes internal files at /ftp without login | High |
| 2 | SQL injection in login form allows login as admin without a password | Critical |
| 3 | Reflected XSS in search box runs attacker's code | Medium |
| 4 | Weak password policy allows trivially guessable passwords at registration | Low |
| 5 | IDOR vulnerability allows viewing other users' shopping baskets via basket ID | High |

---

## Finding 1: Directory listing exposes internal files at /ftp without login

**Severity:** High

**Where:** http://localhost:3000/ftp

**Steps to reproduce:**
1. Open a browser (no login).
2. Go to http://localhost:3000/ftp
3. Observe that the server lists files instead of showing an error or login page.

**Expected result:** Access should be refused or require login.

**Actual result:** A list of internal files is shown, including backups, a password-manager file, and internal documents.

**Impact:** Internal documents and backup files could be leaked, revealing business information or technical details that help an attacker.

**Fix:** Disable directory listing on the server. Remove backup, internal, and key files from any web-accessible folder. Require authentication and authorization for any files that must stay reachable.

---

## Finding 2: SQL injection in login form allows login as admin without a password

**Severity:** Critical (attacker gains full admin access with no valid credentials)

**Where:** http://localhost:3000/#/login

**Steps to reproduce:**
1. Go to http://localhost:3000/#/login
2. In the email field, type: `' OR 1=1--`
3. In the password field, type anything, e.g. "x"
4. Click Log in

**Expected result:** Login should fail, since no real password was given.

**Actual result:** Login succeeded, logged in as the administrator account.

**Impact:** An attacker could gain full admin access, exposing or changing all users' data, orders, and settings. In a real company this could mean a complete data breach.

**Fix:** The app should treat typed text as plain data, never as part of the instruction to the database (for example, using parameterized queries / prepared statements).

---

## Finding 3: Reflected XSS in search box runs attacker's code

**Severity:** Medium (only affects the user who enters the code directly, unless a crafted link is sent to someone else)

**Where:** http://localhost:3000, search box

**Steps to reproduce:**
1. Go to http://localhost:3000
2. Click the search icon (magnifying glass)
3. Type: `<iframe src="javascript:alert(`xss`)">`
4. Press Enter

**Expected result:** The typed text should be shown as plain text, with no code running.

**Actual result:** The browser ran the typed code, shown by a popup saying "xss".

**Impact:** On its own, this only affects the person who types the code. But if an attacker sends someone else a link containing this code, that person's browser would run it, which could redirect them to a fake page or steal information from their session.

**Fix:** The app should sanitize or encode user input before displaying it, so typed text is always treated as plain text, never as code.

---

## Finding 4: Weak password policy allows trivially guessable passwords at registration

**Severity:** Low (does not grant direct access on its own, but weakens account security over time)

**Where:** http://localhost:3000/#/register

**Steps to reproduce:**
1. Open the browser and go to http://localhost:3000/#/register
2. Enter email: test123@test.com
3. Enter password: 12345
4. Enter repeat password: 12345
5. Select a security question and answer (e.g., "eldest sibling's name" / Ibrahim)
6. Click Register

**Expected result:** Registration should reject the weak password and require a longer password with mixed character types.

**Actual result:** Registration succeeded with a 5-character, all-numeric password (12345), with no minimum length or complexity enforced.

**Impact:** Weak passwords are easy to guess through brute-force or credential-guessing attacks, making accounts easier to break into. This risk is worse for users who reuse the same weak password across multiple sites.

**Fix:** Enforce a minimum password length (e.g., 8+ characters) and require a mix of character types (letters, numbers, symbols), validated on the server, not just suggested in the UI.

---

## Finding 5: IDOR vulnerability allows viewing other users' shopping baskets via basket ID

**Severity:** High (exposes private user data without authorization; signals a systemic access-control gap)

**Where:** `GET /rest/basket/:id` (e.g., http://localhost:3000/rest/basket/2)

**Steps to reproduce:**
1. Register and log in as a normal user at http://localhost:3000
2. Open browser DevTools → Console
3. Run: `localStorage.getItem('token')` and copy the value
4. Run: `fetch("http://localhost:3000/rest/basket/2", { headers: { Authorization: "Bearer <token>" } }).then(r => r.json()).then(console.log)`
5. Observe the response

**Expected result:** The server should verify that basket ID 2 belongs to the logged-in user before returning it, and refuse if it doesn't.

**Actual result:** The server returned basket 2's contents without checking whether it belonged to the logged-in user.

**Impact:** This basket only exposed another user's shopping basket, but it shows the server isn't checking whether data belongs to the logged-in user. If the same pattern exists on the orders endpoint, it could expose other users' full order history and delivery addresses.

**Fix:** The server should verify that the ID being requested belongs to the currently logged-in user on every request, not just trust whatever ID is passed in the URL.

---

## Performance Test: Product Search Endpoint

**Tool:** k6

**Target:** `GET /rest/products/search?q=apple`

**Load:** 20 virtual users, 30 seconds, 1s pause between requests

**Threshold:** Response time < 3000ms (same NFR benchmark used in the DOPEWS-MY project)

**Results:**
- Total requests: 587
- Failed requests: 0 (0.00%)
- Checks passed: 1174 / 1174 (100%)
- Average response time: 38.31ms
- Median response time: 12.25ms
- 95th percentile: 142.34ms
- Max response time: 317.98ms

**Conclusion:** The endpoint comfortably met the 3-second response time requirement under a 20-concurrent-user load, with no failed requests and consistently fast responses (p95 under 150ms).

Script: [`performance-tests/load-test.js`](performance-tests/load-test.js)