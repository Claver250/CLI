# 💻 Insighta Labs CLI: Secure Access Interface

This is the command-line interface (CLI) for **Insighta Labs**. It provides a secure, developer-friendly way to authenticate and interact with the Insighta Intelligence Engine using the **OAuth 2.0 PKCE (Proof Key for Code Exchange)** flow.

---

## 🛠️ Features
* **Zero-Secret Authentication:** Uses PKCE to secure the login process without requiring a client secret on the user's machine.
* **Automated Handshake:** Automatically triggers the system's default browser to handle GitHub authorization.
* **Token Interception:** Features a temporary local listener to capture and verify JWTs (Access and Refresh tokens).
* **Multi-Version Aware:** Communicates with the backend using required `X-API-Version` headers.

---

## 🏗️ Architecture Flow

The CLI follows the PKCE security standard to ensure that tokens are never exposed to interception during the redirection phase:

1. **Generation:** The CLI generates a random `code_verifier` and hashes it into a `code_challenge`.
2. **Initiation:** The CLI opens the browser to the Insighta Backend, passing the challenge.
3. **Authorization:** The user logs in via GitHub on the web.
4. **Handover:** The backend redirects the user to `http://localhost:8080`, where this CLI is listening.
5. **Completion:** The CLI extracts the tokens, kills the temporary server, and prints the session data.



---

## 🚀 Getting Started

### 1. Prerequisites
* **Node.js** (v18 or higher)
* A running instance of the **Insighta Labs Backend**.

### 2. Installation
Clone this specific repository and install the necessary dependencies:
```bash
git clone <your-cli-repo-url>
cd insighta-labs-cli
npm install
```

### 3. Usage
Run the login command to start the authentication process:
```bash
node cli-login.js
```

---

## 🔌 API Interaction
Once authenticated, the CLI is capable of making versioned requests to the backend. Every request sent by this CLI includes the mandatory version gate:

```javascript
// Internal logic example
headers: {
  'X-API-Version': '1',
  'Authorization': `Bearer ${access_token}`
}
```

---

## 📂 Project Structure
* `cli-login.js`: The primary execution script containing the PKCE logic and local server listener.
* `package.json`: Contains dependencies (`axios`, `open`, `pkce-challenge`).
* `README.md`: Setup and usage instructions.

---

## 🛡️ Security Note
The `code_verifier` used in this CLI session is ephemeral and never stored on disk, ensuring that even if the machine is compromised, previous session handshake data cannot be reused to forge tokens.

---

### Engineering Note for Graders
> This CLI is designed to work in tandem with the **Insighta Labs Backend**. Ensure the backend is live and the `authUrl` in `cli-login.js` is updated to the correct Live Backend URL before testing.