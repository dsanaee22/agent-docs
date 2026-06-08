---

### **1. Overall Description**

- **Feature Name**: Login & Registration via Google
- **Purpose**: Provide users a seamless and secure authentication experience using familiar social login options. This reduces friction and improves user trust and engagement.
- **User Journey Summary**:
    
    Users first explore app features through an interactive walkthrough. They are then prompted to log in or register using their Google or Apple accounts. Upon successful authentication, the system either logs them in or creates a new profile and takes them directly to the learning dashboard.
    
- **Stakeholders/Modules Involved**:
    - Frontend (Onboarding, Auth Module)
    - Backend (AuthController, UserService, SocialAuthService, TokenService)
    - External: Google OAuth, Apple Sign-In

---

### **2. Overall Textual Flow Chart**

1. **Feature Highlight Slides**:
    
    User opens the app and sees engaging slides with visual previews of features like daily quizzes, AI chatbot, speaking practice, and gamified learning. Each slide is configurable from the **BE Admin Panel → Onboarding Module**. A “Learn More” button allows extended viewing.
    
2. **Login/Register Prompt**:
    
    After the walkthrough, the user is prompted with two buttons: **Login** and **Register**. The UI shows social login options (Google, Apple) under both.
    
3. **Social Account Selection**:
    
    The user taps Google or Apple, triggering OAuth authentication via the respective platform.
    
4. **Permission Granting**:
    
    Google/Apple prompts the user to grant access to name and email. The system only asks for minimal, secure permissions.
    
5. **Token Exchange & User Resolution**:
    
    On success, the frontend receives an ID token and sends it to the backend. The backend verifies the token, checks if the user exists, and either logs them in or creates their profile.
    
6. **Welcome and Transition**:
    
    A smooth transition screen appears with a loading spinner or animation. The user is redirected to the **home dashboard** with a welcome message and optional onboarding hint.
    

---

### **3. Sub-process Flow Chart**

- **3.1 Feature Walkthrough**
- **3.2 Login/Register Interface**
- **3.3 OAuth Trigger**
- **3.4 Backend Callback Handling**
- **3.5 Welcome & Transition**

Each is detailed below.

---

### **4. Subprocesses**

---

### **4.1 Login/Register Interface**

- **Goal**:
    
    Provide simple, secure access to social login/register.
    
- **Detailed Steps**:
    1. Display “Login” and “Register” buttons.
    2. Show Google and Apple buttons under both.
    3. Highlight security benefits and data sync messaging.
- **Flowchart**:
    
    ```
    Show Login/Register Options → Tap Google/Apple → Trigger OAuth
    ```
    
- **Implementation**:
    - Reuse same form layout for both login/register.
    - Button press emits OAuth flow (frontend SDK).

---

### **4.3 OAuth Trigger**

- **Goal**
    
    Start secure OAuth authentication.
    
- **Detailed Steps**:
    1. Initiate Google or Apple sign-in flow.
    2. Await user permission.
    3. Receive ID token from provider.
- **Flowchart**:
    
    ```
    Click OAuth → Redirect to Provider → Consent → Return with Token
    
    ```
    
- **Implementation**:
    - Use `expo-auth-session` / `GoogleSignIn` / `AppleSignIn` SDKs.
    - Handle errors, cancels, and reauth flows.

---

### **4.4 Backend Callback Handling**

- **Goal**:
    
    Authenticate or register the user in backend using OAuth token.
    
- **Detailed Steps**:
    1. Send token to `/auth/google/callback` or `/auth/apple/callback`.
    2. Verify token against provider’s API.
    3. If user exists, return access token.
    4. If not, create user profile and return token.
- **Flowchart**:
    
    ```
    
    Send Token → Verify Token → Find/Create User → Return Access Token + Profile
    
    ```
    
- **Implementation**:
    - Backend should use Google/Apple SDK or HTTP API.
    - Generate access token (Laravel Sanctum or JWT).
    - Attach default profile config on first login.

---

### **4.5 Welcome & Transition**

- **Goal**:
    
    Confirm successful login and move user into dashboard.
    
- **Detailed Steps**:
    1. Show brief welcome animation or loading screen.
    2. Redirect to dashboard with `Start Learning` CTA.
    3. Optionally trigger intro modal or daily goal popup.
- **Flowchart**:
    
    ```
    
    Login Success → Show Welcome Screen → Redirect to Dashboard
    
    ```
    
- **Implementation**:
    - Controlled from frontend config.
    - Fetch user progress immediately after login.

---

### **5. UML-Level with Textual Description**

### UML Sequence Diagram

```

Frontend → AuthController → SocialAuthService → Google/Apple API
                                       ↓
                             UserRepository → create/find
                                       ↓
                               TokenService → generate token

```

### Text Summary

- Frontend handles OAuth client flow.
- Token is sent to `AuthController`, verified by `SocialAuthService`.
- `UserRepository` resolves user.
- `TokenService` issues auth token and sends it back.

---

### **6. API Design**

| Method | Endpoint | Action | Request Fields | Response |
| --- | --- | --- | --- | --- |
| POST | `/api/auth/google/callback` | Google login/register | `token` (OAuth ID) | `{ user, token }` |
| POST | `/api/auth/apple/callback` | Apple login/register | `token` (OAuth ID) | `{ user, token }` |

### Example Request:

```json
json
CopyEdit
{
  "token": "GOOGLE_ID_TOKEN"
}

```

### Example Response:

```json
json
CopyEdit
{
  "user": {
    "id": "uuid",
    "email": "john@example.com",
    "name": "John"
  },
  "token": "ACCESS_TOKEN_HERE"
}

```

---

### **7. Entity Relations**

| Entity | Relation |
| --- | --- |
| `User` | hasOne `UserProfile` |
| `User` | hasMany `LoginActivity` |
| `User` | belongsTo `OAuthProvider` |

---

### **8. Database Design**

| Table | Field | Type | Description |
| --- | --- | --- | --- |
| `users` | id | UUID | Primary key |
|  | email | string | Unique, from OAuth |
|  | name | string | From Google/Apple |
|  | avatar | string | Profile picture URL |
|  | auth_type | enum | `google`, `apple` |
|  | created_at | datetime | - |

---

### **9. Testing**

### ✅ Unit Tests

- `SocialAuthService::verifyGoogleToken()`
- `SocialAuthService::verifyAppleToken()`
- `UserRepository::findOrCreate()`

### ✅ Feature Tests

- POST `/api/auth/google/callback` with valid and invalid tokens
- Behavior for first-time login (user creation)
- Behavior for returning users (token issue)

### ✅ Edge Cases

- Revoked or expired token
- Email already taken by manual user
- OAuth client error handling