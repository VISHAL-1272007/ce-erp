# KSRCE ERP - Security Fixes Implementation Guide

This guide provides step-by-step instructions to implement all critical security fixes identified in the audit.

## Priority Order

Implement in this order:
1. ✅ Database Rules (CRITICAL) - Already applied
2. ✅ API Config Updates (CRITICAL) - Already applied
3. ✅ Auth Service (CRITICAL) - Already created
4. ✅ Firebase.json Headers (HIGH) - Already applied
5. ⚠️ Update main.dart with SecurityService initialization
6. ⚠️ Update login_page.dart to use AuthService
7. ⚠️ Add JWT headers to all API calls
8. ⚠️ Environment configuration setup
9. ⚠️ Privacy policy & consent
10. ⚠️ Testing & validation

---

## Step 1: Update main.dart

Replace the current `main()` function with:

```dart
import 'package:flutter_dotenv/flutter_dotenv.dart';
import 'src/core/auth_service.dart';
import 'src/core/security_service.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  
  // Load environment variables
  await dotenv.load(fileName: ".env");
  
  // Initialize security service with pepper from environment
  SecurityService.initialize(
    customPepper: dotenv.env['SECURITY_PEPPER'],
  );
  
  // Initialize brute force tracking
  await SecurityService.initBruteForceTracking();
  
  // Initialize authentication from stored session
  await AuthService.init();
  
  final dataService = DataService();
  dataService.loadAllData();
  
  runApp(KsrceErpApp(dataService: dataService));
}
```

Add to pubspec.yaml:
```yaml
dependencies:
  flutter_dotenv: ^5.1.0
```

---

## Step 2: Create .env File (DO NOT COMMIT)

Create `.env` in project root:
```env
SECURITY_PEPPER=your-super-secret-pepper-here-change-in-production
API_BASE_URL=https://api-dev.ksrce-erp.com/v1
IS_PROD=false
```

Add to `.gitignore`:
```
.env
.env.local
```

---

## Step 3: Update Login Page

Replace login logic in `lib/src/features/auth/presentation/pages/login_page.dart`:

```dart
Future<void> _login() async {
  if (!_formKey.currentState!.validate()) return;
  
  setState(() => _isLoading = true);

  try {
    final userId = _userIdController.text.trim();
    final password = _passwordController.text;

    // Check if user is locked out
    final lockedOutSeconds = await SecurityService.getLockedOutSeconds(userId);
    if (lockedOutSeconds > 0) {
      _showError('Account locked. Try again in ${lockedOutSeconds}s');
      return;
    }

    // Attempt login
    final success = await AuthService.login(userId, password);
    
    if (success) {
      if (!mounted) return;
      
      // Reset brute force attempts on success
      await SecurityService.resetAttempts(userId);
      
      final role = AuthService.currentRole;
      if (role == 'student') {
        context.go('/student/dashboard');
      } else if (role == 'admin') {
        context.go('/admin/dashboard');
      } else if (role == 'hod') {
        context.go('/hod/dashboard');
      } else {
        context.go('/faculty/dashboard');
      }
    } else {
      // Record failed attempt
      final isLockedOut = await SecurityService.recordFailedAttempt(userId);
      
      if (isLockedOut) {
        _showError('Too many failed attempts. Account locked for 5 minutes.');
      } else {
        _showError('Invalid User ID or password. Please try again.');
      }
    }
  } catch (e) {
    _showError('Login error: $e');
  } finally {
    if (mounted) setState(() => _isLoading = false);
  }
}

void _showError(String message) {
  ScaffoldMessenger.of(context).showSnackBar(
    SnackBar(
      content: Text(message),
      backgroundColor: AppColors.error,
      behavior: SnackBarBehavior.floating,
    ),
  );
}
```

---

## Step 4: Update API Calls with JWT Headers

Create `lib/src/core/http_client.dart`:

```dart
import 'package:http/http.dart' as http;
import 'auth_service.dart';

class SecureHttpClient extends http.BaseClient {
  @override
  Future<http.StreamedResponse> send(http.BaseRequest request) async {
    try {
      // Add JWT token to all requests
      final headers = await AuthService.getAuthHeaders();
      request.headers.addAll(headers);
      
      // Add security headers
      request.headers.addAll({
        'X-Client-Version': '1.0.0',
        'X-Client-Platform': 'flutter-web',
      });
      
      final streamedResponse = await super.send(request);
      
      // Handle 401 Unauthorized - token might be expired
      if (streamedResponse.statusCode == 401) {
        // Try to refresh token and retry once
        await AuthService.init();
        if (AuthService.isAuthenticated) {
          final newHeaders = await AuthService.getAuthHeaders();
          request.headers.clear();
          request.headers.addAll(newHeaders);
          return super.send(request);
        } else {
          // Force re-login
          throw AuthException('Session expired. Please login again.');
        }
      }
      
      return streamedResponse;
    } catch (e) {
      rethrow;
    }
  }
}

// Usage in DataService:
// static final _httpClient = SecureHttpClient();
```

Update API calls in `data_service.dart`:
```dart
// Before:
// final resp = await http.get(Uri.parse('$_rtdbUrl/erp_data.json'));

// After:
// final resp = await _httpClient.get(Uri.parse('$_rtdbUrl/erp_data.json'));
```

---

## Step 5: Add Input Validation

Create `lib/src/core/validators.dart`:

```dart
class Validators {
  static String? validateEmail(String? value) {
    if (value == null || value.isEmpty) return 'Email required';
    if (!SecurityService.isValidEmail(value)) return 'Invalid email format';
    return null;
  }
  
  static String? validatePassword(String? value) {
    if (value == null || value.isEmpty) return 'Password required';
    return SecurityService.validatePasswordStrength(value);
  }
  
  static String? validateUserId(String? value) {
    if (value == null || value.isEmpty) return 'User ID required';
    if (!SecurityService.isValidUserId(value)) return 'Invalid user ID format';
    return null;
  }
  
  static String? validatePhone(String? value) {
    if (value == null || value.isEmpty) return 'Phone required';
    if (!SecurityService.isValidPhone(value)) return 'Invalid phone format';
    return null;
  }
}
```

Use in forms:
```dart
TextFormField(
  validator: Validators.validateEmail,
  // ...
)
```

---

## Step 6: Create Audit Logging Service

Create `lib/src/core/audit_log_service.dart`:

```dart
import 'package:http/http.dart' as http;
import 'dart:convert';
import 'api_config.dart';
import 'auth_service.dart';

class AuditLogService {
  static Future<void> log(
    String action,
    String resource, {
    String? details,
    bool success = true,
  }) async {
    try {
      final headers = await AuthService.getAuthHeaders();
      
      await http.post(
        Uri.parse('${ApiConfig.prodBaseUrl}/audit-logs'),
        headers: headers,
        body: jsonEncode({
          'timestamp': DateTime.now().toIso8601String(),
          'action': action,
          'userId': AuthService.currentUserId,
          'resource': resource,
          'details': details,
          'success': success,
        }),
      ).timeout(const Duration(seconds: 5));
    } catch (e) {
      debugPrint('Audit log error: $e');
      // Don't throw - logging failures shouldn't break functionality
    }
  }
}

// Usage:
// await AuditLogService.log('VIEW_STUDENT_PROFILE', 'STU001', details: 'Accessed via dashboard');
```

---

## Step 7: Environment-Specific Configuration

Create `.env.example` (commit this):
```env
SECURITY_PEPPER=change-this-to-a-random-string
API_BASE_URL=https://api.ksrce-erp.com/v1
IS_PROD=false
```

For each environment, create corresponding files:
- `.env.development`
- `.env.staging`
- `.env.production`

Add to github actions deployment:
```yaml
- name: Load environment
  run: cp .env.${{ github.event.inputs.environment }} .env
```

---

## Step 8: Testing the Fixes

### Test Brute Force Protection
```dart
// In test file
void main() {
  test('Brute force lockout after 5 attempts', () async {
    for (int i = 0; i < 5; i++) {
      await SecurityService.recordFailedAttempt('STU001');
    }
    
    final lockedOutSeconds = await SecurityService.getLockedOutSeconds('STU001');
    expect(lockedOutSeconds, greaterThan(0));
  });
}
```

### Test JWT Token Refresh
```dart
test('JWT token auto-refresh on 401', () async {
  // Mock 401 response and verify token refresh
});
```

### Test Session Timeout
```dart
test('Session expires after 30 minutes', () async {
  await AuthService.init();
  
  // Simulate time passing
  final prefs = await SharedPreferences.getInstance();
  await prefs.setInt('session_last_activity',
    DateTime.now().subtract(Duration(minutes: 31)).millisecondsSinceEpoch);
  
  expect(SecurityService.isSessionExpired(), true);
});
```

---

## Step 9: Deployment Checklist

### Before Deploying to Production:

- [ ] Environment variables configured
  ```bash
  echo "SECURITY_PEPPER=$(openssl rand -base64 32)" > .env.production
  ```

- [ ] Database rules deployed
  ```bash
  firebase deploy --only database
  ```

- [ ] Firebase hosting headers deployed
  ```bash
  firebase deploy --only hosting
  ```

- [ ] Backend API endpoints ready with:
  - JWT token generation/validation
  - HTTPS only
  - Rate limiting
  - Request logging
  - Input validation on all endpoints

- [ ] SSL certificates installed
  - Domain: ksrce-erp.com
  - Subdomain: api.ksrce-erp.com

- [ ] Privacy policy deployed
  - URL: https://ksrce-erp.com/privacy

- [ ] All tests passing
  ```bash
  flutter test
  ```

- [ ] Security testing completed
  - Penetration testing
  - OWASP Top 10 verification

- [ ] Monitoring setup
  - Sentry for error tracking
  - Firebase Analytics
  - CloudWatch or similar for logs

---

## Step 10: Monitoring & Maintenance

### Weekly Checks:
- [ ] Review authentication logs
- [ ] Check for failed login patterns
- [ ] Review error reports in Sentry

### Monthly Checks:
- [ ] Update dependencies
- [ ] Review security advisories
- [ ] Audit access patterns
- [ ] Database backup verification

### Quarterly Checks:
- [ ] Security penetration testing
- [ ] Performance audit
- [ ] User privacy review
- [ ] Compliance check (GDPR, data protection)

---

## Rollback Plan

If issues arise after deployment:

1. Revert database.rules.json to previous version
2. Revert firebase.json headers
3. Disable new auth service
4. Use previous version of app from CDN cache

Keep previous versions available for 30 days after deployment.

---

## Support & Documentation

- Backend API Documentation: `/api/docs`
- Security Policy: `SECURITY.md`
- Privacy Policy: `https://ksrce-erp.com/privacy`
- Incident Response: `INCIDENT_RESPONSE.md`

---

## Questions?

Contact: security@ksrce.edu.in
