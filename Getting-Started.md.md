
# Getting Started

### Running the App Locally

Running the app locally requires secret keys and environment variables listed below. These are **not included in the repository** and will not be provided here.

To run the app locally, you need to include these environment variables:

---

#### **react-native-app**

```
GOOGLE_MAPS_API_KEY=
SERVER_URL=
EMAILJS_PUBLIC_KEY=
EMAILJS_PRIVATE_KEY=
EMAILJS_SERVICE_ID=
EMAILJS_VERIFICATION_TEMPLATE_ID=
EMAILJS_PASSWORD_RESET_TEMPLATE_ID=
```

---

#### **electron-desktop-app**

```
VITE_GOOGLE_MAPS_API_KEY=
VITE_SERVER_URL=
VITE_EMAILJS_PUBLIC_KEY=
VITE_EMAILJS_SERVICE_ID=
VITE_EMAILJS_CONFIRMATION_TEMPLATE_ID=
VITE_ADMIN_SECRET=
```

---

#### **backend**

```
MONGO_URI=
MONGO_USERNAME=
MONGO_PASSWORD=
JWT_SECRET=
RECAPTCHA_SITE_KEY=
RECAPTCHA_SECRET_KEY=
ADMIN_SECRET=
```

---

### Required Services

To fully run and deploy the app, the following services must be created and configured:

* **Google Maps API Key** – for location and maps functionalities.
* **MongoDB Database** – with proper URI, username, and password.
* **EmailJS Account** – including:

  * Public key
  * Private key (if applicable)
  * Service ID
  * Templates:

    * Verification template
    * Password reset template
    * Confirmation template
* **Google reCAPTCHA** – with site key and secret key for security verification.

Templates for the emails will be provided in the repository in the backend.

---

### Deployment Status

The app is now available online. You can visit the website here:

➡️ [[Accompanying Friend Website](https://accompanying-friend-final-project.onrender.com/)](https://accompanying-friend-final-project.onrender.com/)

On the website, you can download both the app and the desktop application.

---

### Desktop App Access

Access to the desktop version of the app is available via the Website
Please note that an admin password will be granted only upon request.

For more information, please contact the creators of the app.

---
