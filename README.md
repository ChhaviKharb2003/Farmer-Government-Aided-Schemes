# Farmer Government Aided Schemes

## 🌾 Project Overview

The Farmer Government Aided Schemes system is a comprehensive web application designed to bridge the gap between farmers and government agricultural schemes. It provides farmers with easy access to crop information, government schemes, and a streamlined application process.

## 📋 Table of Contents

- [Features](#features)
- [Technologies Used](#technologies-used)
- [System Architecture](#system-architecture)
- [Installation](#installation)
- [Firebase Setup](#firebase-setup)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Security](#security)
- [Testing](#testing)
- [Deployment](#deployment)
- [Contributing](#contributing)

## ✨ Features

### Admin Features
- **Secure Admin Login**: Authentication with role-based access
- **Crop Management**: Add, view, and delete crop information with cultivation guidelines
- **Scheme Management**: Create and manage government schemes with eligibility criteria
- **Application Review**: Approve or reject farmer applications
- **User Management**: View registered farmers and their details
- **Comprehensive Logging**: All admin actions are logged for audit purposes

### Farmer Features
- **User Registration & Login**: Secure authentication for farmers
- **Crop Information**: Access detailed crop cultivation guidelines, pesticides, and insecticides
- **Scheme Discovery**: Browse available government schemes with filters
- **Application Submission**: Apply for schemes with tracking capabilities
- **Application Status**: Real-time tracking of application status
- **Profile Management**: View and manage personal information

## 🛠 Technologies Used

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Backend**: Firebase Realtime Database
- **Authentication**: Firebase Authentication
- **Hosting**: Firebase Hosting
- **Version Control**: Git

## 🏗 System Architecture

```
┌─────────────────────────────────────────────────┐
│              User Interface Layer               │
│  (HTML/CSS/JavaScript - Admin & Farmer Portals) │
└──────────────────┬──────────────────────────────┘
                   │
┌──────────────────▼──────────────────────────────┐
│           Application Logic Layer               │
│  - Authentication (auth.js)                     │
│  - Utilities (utils.js)                         │
│  - Logging (logger.js)                          │
│  - Dashboard Logic (admin/user-dashboard.js)    │
└──────────────────┬──────────────────────────────┘
                   │
┌──────────────────▼──────────────────────────────┐
│              Data Layer                         │
│  Firebase Realtime Database                     │
│  - users/                                       │
│  - crops/                                       │
│  - schemes/                                     │
│  - applications/                                │
│  - logs/                                        │
└─────────────────────────────────────────────────┘
```

## 📦 Installation

### Prerequisites
- Web browser (Chrome, Firefox, Safari, or Edge)
- Firebase account
- Git (for version control)

### Steps

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/farmerSchemes.git
cd farmerSchemes
```

2. **Open the project**
   - Simply open `index.html` in your web browser, or
   - Use a local server (recommended):
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js http-server
   npx http-server
   ```

3. **Access the application**
   - Open `http://localhost:8000` in your browser

## 🔥 Firebase Setup

### 1. Create Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Add Project"
3. Enter project name: `farmer-schemes`
4. Follow the setup wizard

### 2. Enable Authentication

1. In Firebase Console, go to **Authentication** → **Sign-in method**
2. Enable **Email/Password** authentication

### 3. Setup Realtime Database

1. Go to **Realtime Database** → **Create Database**
2. Choose location (closest to your users)
3. Start in **test mode** (we'll add security rules later)
4. Replace the rules with content from `database.rules.json`

### 4. Get Firebase Configuration

1. Go to **Project Settings** → **General**
2. Scroll to "Your apps" → Click web icon
3. Copy the configuration object
4. Replace the config in `js/firebase-config.js`:

```javascript
const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
    databaseURL: "https://YOUR_PROJECT_ID.firebaseio.com",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_PROJECT_ID.appspot.com",
    messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
    appId: "YOUR_APP_ID"
};
```

### 5. Create Admin User

After setting up, manually create an admin user in Firebase:

1. Go to **Authentication** → **Users** → **Add User**
2. Enter admin email and password
3. Go to **Realtime Database**
4. Add admin user data:
```json
{
  "users": {
    "ADMIN_UID": {
      "email": "admin@example.com",
      "name": "Admin User",
      "role": "admin",
      "createdAt": "2026-01-24T00:00:00.000Z"
    }
  }
}
```

## 🚀 Usage

### Admin Workflow

1. **Login**: Navigate to `/admin/login.html`
2. **Add Crops**: Go to "Crop Management" tab
   - Click "Add New Crop"
   - Fill in crop details (name, season, region, guidelines)
   - Save
3. **Add Schemes**: Go to "Scheme Management" tab
   - Click "Add New Scheme"
   - Enter scheme details (name, category, amount, eligibility)
   - Save
4. **Review Applications**: Go to "Applications" tab
   - Filter by status
   - Approve or reject applications

### Farmer Workflow

1. **Register**: Navigate to `/user/register.html`
   - Fill in personal details
   - Submit registration
2. **Login**: Navigate to `/user/login.html`
3. **Browse Crops**: View crop information and guidelines
4. **View Schemes**: Browse available schemes
5. **Apply**: Click "Apply Now" on desired scheme
   - Fill application form
   - Submit
6. **Track Status**: Go to "My Applications" to see status

## 📁 Project Structure

```
farmerSchemes/
├── index.html              # Landing page
├── firebase.json           # Firebase configuration
├── database.rules.json     # Database security rules
├── README.md               # This file
├── PROJECT_REPORT.md       # Detailed project report
├── admin/
│   ├── login.html          # Admin login page
│   └── dashboard.html      # Admin dashboard
├── user/
│   ├── register.html       # Farmer registration
│   ├── login.html          # Farmer login
│   └── dashboard.html      # Farmer dashboard
├── css/
│   └── style.css           # Global styles
├── js/
│   ├── firebase-config.js  # Firebase initialization
│   ├── logger.js           # Logging utility
│   ├── auth.js             # Authentication utilities
│   ├── utils.js            # Helper functions
│   ├── admin-login.js      # Admin login logic
│   ├── admin-dashboard.js  # Admin dashboard logic
│   ├── user-register.js    # User registration logic
│   ├── user-login.js       # User login logic
│   └── user-dashboard.js   # User dashboard logic
└── docs/
    ├── Architecture.md     # System architecture
    ├── LLD.md              # Low-level design
    ├── TEST_CASES.md       # Test cases
    └── FIREBASE_SETUP.md   # Detailed Firebase setup
```

## 🔒 Security Features

1. **Authentication**: Firebase Authentication with email/password
2. **Role-Based Access Control**: Separate admin and user roles
3. **Database Security Rules**: Strict read/write permissions
4. **Input Validation**: Client-side validation for all forms
5. **XSS Prevention**: Input sanitization
6. **Logging**: Comprehensive activity logging for audit trails

## 🧪 Testing

### Manual Testing Checklist

**Admin Module:**
- [ ] Admin can login with correct credentials
- [ ] Admin cannot login with incorrect credentials
- [ ] Admin can add new crops
- [ ] Admin can delete crops
- [ ] Admin can add new schemes
- [ ] Admin can delete schemes
- [ ] Admin can view all applications
- [ ] Admin can approve applications
- [ ] Admin can reject applications
- [ ] Admin can view all users
- [ ] Admin can logout

**User Module:**
- [ ] User can register with valid data
- [ ] User cannot register with invalid email
- [ ] User cannot register with weak password
- [ ] User can login with correct credentials
- [ ] User cannot login with incorrect credentials
- [ ] User can view crop information
- [ ] User can search crops
- [ ] User can view schemes
- [ ] User can filter schemes by category
- [ ] User can apply for schemes
- [ ] User cannot apply twice for same scheme
- [ ] User can view application status
- [ ] User can view profile
- [ ] User can logout

### Test Cases

See `docs/TEST_CASES.md` for detailed test cases and scenarios.

## 🌐 Deployment

### Firebase Hosting

1. **Install Firebase CLI**
```bash
npm install -g firebase-tools
```

2. **Login to Firebase**
```bash
firebase login
```

3. **Initialize Firebase**
```bash
firebase init
```
   - Select "Hosting"
   - Choose your project
   - Set public directory to `.` (current directory)
   - Configure as single-page app: No
   - Don't overwrite files

4. **Deploy**
```bash
firebase deploy
```

5. **Access your app**
   - Your app will be live at: `https://YOUR_PROJECT_ID.web.app`

### Alternative: Manual Hosting

You can host on any static web hosting service:
- GitHub Pages
- Netlify
- Vercel
- AWS S3

Simply upload all files and ensure Firebase configuration is correct.

## 📊 Optimization

1. **Code Level**:
   - Modular JavaScript functions
   - Efficient database queries
   - Debounced search inputs
   - Minimal DOM manipulations

2. **Architecture Level**:
   - Firebase indexes for query optimization
   - Client-side caching
   - Lazy loading of data
   - Role-based data access

3. **Performance**:
   - CSS minification (production)
   - Image optimization
   - Gzip compression
   - CDN for Firebase SDK

## 📝 Logging

All user actions and system events are logged:
- Authentication events (login, logout, registration)
- Database operations (create, read, update, delete)
- User actions (view, apply, approve, reject)
- Errors and warnings

Logs are stored in:
1. Browser console (development)
2. LocalStorage (client-side backup)
3. Firebase Realtime Database (persistent storage)

Access logs via:
- Admin dashboard (future feature)
- Firebase console → Realtime Database → logs/
- Logger utility: `logger.getLogs()` in browser console

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Commit changes: `git commit -m 'Add feature'`
4. Push to branch: `git push origin feature-name`
5. Submit a pull request

## 📄 License

This project is developed as a student project for educational purposes.

## 👥 Authors

- **Chhavi** - Student Project

## 🙏 Acknowledgments

- Firebase for backend infrastructure
- Government of India agricultural schemes for inspiration
- Open-source community for tools and libraries

## 📞 Support

For issues or questions:
- Open an issue in the GitHub repository
- Contact: your.email@example.com

---

**Made with ❤️ for Indian Farmers**
