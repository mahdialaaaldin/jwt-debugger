# Professional JWT Debugger

A high-performance, privacy-focused client-side JWT debugger and decoder. This tool allows developers to inspect, split, and decode JSON Web Tokens directly in the browser without sending sensitive credentials or payload data over the network.

---

## 🚀 Live Demo

You can access the live tool here:

https://mahdialaaaldin.github.io/jwt-debugger

---

## ✨ Key Features

### Privacy-First Architecture
Zero external network requests or server-side communication. All operations are performed strictly in memory within your local browser sandbox.

### Instant Live Decoding
Decodes headers and payloads in real time as you paste or type.

### Smart Unix Timestamp Conversion
Automatically detects standard claim keys such as:

- `exp`
- `iat`
- `nbf`
- `auth_time`

and renders them in your local timezone format.

### Robust Base64Url Support
Built-in support for:

- URL-safe Base64 characters
- UTF-8 encoding
- Fault-tolerant decoding behavior

---

## 🔒 Security Policy

This tool does **not**:

- Collect user data
- Log token contents
- Send JWT payloads over the network
- Load analytics scripts
- Use tracking technologies

All decoding is performed locally in the browser, making it suitable for:

- Corporate environments
- Restricted networks
- Internal debugging workflows
- Sensitive token inspection

---

## 📄 License

This project is open-source and available under the MIT License.
